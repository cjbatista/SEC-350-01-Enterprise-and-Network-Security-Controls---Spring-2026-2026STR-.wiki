# SEC-350 Enterprise and Network Security Controls - Spring 2026

## Overview
This wiki documents the configuration and setup of enterprise security controls for SEC350.

---

## Network Topology

### IP Address Assignments - charles.batista

| System | Role | Networks |
|--------|------|----------|
| fw01/edge01 | Firewall/Router | 10.0.17.112 (WAN)<br>172.16.50.2 (DMZ)<br>172.16.150.2 (LAN) |
| web01 | Web Server | 172.16.50.3 (DMZ) |
| log01 | Syslog Server | 172.16.50.5 (DMZ) |
| jump | Jump Server | 172.16.50.4 (DMZ) |
| rw01 | Road Warrior | 10.0.17.12 (WAN) |
| wks01 | Workstation | 172.16.150.50 (LAN) |
| fw-mgmt | Firewall Management | 172.16.150.3 (LAN)<br>172.16.200.2 (MGMT) |
| mgmt01 | Linux Management | 172.16.150.10 (LAN) |
| wazuh | Security Monitoring | 172.16.200.10 (MGMT) |
| mgmt02 | Windows Management | 172.16.200.11 (MGMT) |
| ca | Certificate Authority | 172.16.200.12 (MGMT) |

### Network Segments

| Network | CIDR | Purpose |
|---------|------|---------|
| SEC350-WAN | 10.0.17.0/24 | External network |
| DMZ | 172.16.50.0/29 | Public-facing services |
| LAN | 172.16.150.0/24 | Internal network |
| MGMT | 172.16.200.0/24 | Management network |

**Gateway:** 10.0.17.2 (SEC350-Gateway)

---

## Lab 1: Network Setup and Routing

### Objectives
- Configure road warrior laptop (rw01)
- Set up VyOS firewall/router (fw01)
- Deploy web server (web01)
- Configure syslog server (log01)
- Establish NAT and DNS forwarding

### Systems Configured
✅ rw01 - Road Warrior (10.0.17.12)
✅ fw01 - VyOS Router/Firewall
✅ web01 - Rocky Linux Web Server (172.16.50.3)
✅ log01 - Rocky Linux Syslog Server (172.16.50.5)

---

## VyOS Configuration (fw01)

### Hostname
```bash
configure
set system host-name fw01-charles
commit
save
exit
```

### Interface Configuration
```bash
configure
# WAN Interface
set interfaces ethernet eth0 description 'SEC350-WAN'
set interfaces ethernet eth0 address 10.0.17.112/24

# DMZ Interface
set interfaces ethernet eth1 description 'DMZ'
set interfaces ethernet eth1 address 172.16.50.2/24

# LAN Interface
set interfaces ethernet eth2 description 'LAN'
set interfaces ethernet eth2 address 172.16.150.2/24

commit
save
```

### Gateway and DNS
```bash
configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
```

### NAT Configuration
```bash
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```

### DNS Forwarding
```bash
configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding name-server 10.0.17.2
set service dns forwarding allow-from 172.16.50.0/29
commit
save
```

### Verification Commands
```bash
show interfaces
show nat source rules
show service dns forwarding
show ip route
```

---

## Syslog Configuration

### Syslog Server (log01 - 172.16.50.5)

**Install and enable rsyslog:**
```bash
sudo dnf install rsyslog -y
sudo systemctl enable rsyslog
sudo systemctl start rsyslog
```

**Configure rsyslog to receive logs:**

Edit `/etc/rsyslog.conf` and uncomment:
```
module(load="imudp")
input(type="imudp" port="514")

module(load="imtcp")
input(type="imtcp" port="514")
```

**Configure firewall:**
```bash
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --reload
```

**Restart and verify:**
```bash
sudo systemctl restart rsyslog
sudo ss -tuln | grep 514
```

### Syslog Client (web01 - 172.16.50.3)

**Install rsyslog:**
```bash
sudo dnf install rsyslog -y
sudo systemctl enable rsyslog
sudo systemctl start rsyslog
```

**Create `/etc/rsyslog.d/sec350.conf`:**
```
*.notice @172.16.50.5
```

**Restart rsyslog:**
```bash
sudo systemctl restart rsyslog
```

**Test logging:**
```bash
# Send test message
logger -p user.notice "SEC350 Test message from web01"

# Monitor on log01
sudo tail -f /var/log/messages
```

---

## Static Routing

### rw01 Route to DMZ
```bash
# Add route to DMZ via fw01
sudo nmcli connection modify "Wired connection 1" +ipv4.routes "172.16.50.0/29 10.0.17.112"
sudo nmcli connection down "Wired connection 1"
sudo nmcli connection up "Wired connection 1"

# Verify
ip route show
```

---

## SSH Access Chain

**Layered SSH connection:**
```
rw01 → web01 → log01
```
```bash
# From rw01
ssh charles@172.16.50.3

# From web01
ssh charles@172.16.50.5
```

---

## Web Server Configuration (web01)

**Install and configure httpd:**
```bash
sudo dnf install httpd -y
sudo systemctl enable httpd
sudo systemctl start httpd
```

**Configure firewall:**
```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

**Test:** http://172.16.50.3

---

## Network Diagram

[Insert your network diagram here]

---

## Troubleshooting Notes

### Common Issues
- **VM not pingable:** Check Proxmox network adapter is on correct bridge (SEC350-DMZ, SEC350-WAN, etc.)
- **DNS not working:** Verify DNS forwarding on fw01 and `/etc/resolv.conf` on clients
- **NAT not working:** Verify outbound-interface uses `name eth0` in VyOS
- **Firewalld blocking:** Use `firewall-cmd --list-all` to verify rules

### Key Verification Commands
```bash
# Network
ip addr show
ip route show
ping -c 3 <target>

# Services
sudo systemctl status <service>
sudo ss -tuln | grep <port>

# Firewall
sudo firewall-cmd --list-all
```

---

## Lab Deliverables Status

- [x] Deliverable 1: rw01 browsing champlain.edu
- [x] Deliverable 2: fw01 pinging google.com
- [x] Deliverable 3: web01 pinging 8.8.8.8 (NAT working)
- [x] Deliverable 4: web01 pinging google.com (DNS working)
- [x] Deliverable 5: log01 ifconfig + ping google.com
- [x] Deliverable 6: rw01 browsing web01 http server
- [x] Deliverable 7: Syslog test message
- [x] Deliverable 8: SSH chain rw01→web01→log01
- [x] Deliverable 9: VyOS tech journal entry
- [x] Deliverable 10: Syslog tech journal entry
- [x] Deliverable 11: Network diagram