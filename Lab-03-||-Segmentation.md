# Module 03 Lab — Command Reference

## Network Summary

| Device | Interface | IP Address |
|--------|-----------|------------|
| fw01 | WAN (eth0) | 10.0.17.112 |
| fw01 | DMZ (eth1) | 172.16.50.2 |
| fw01 | LAN (eth2) | 172.16.150.2 |
| fw-mgmt | LAN (eth0) | 172.16.150.3 |
| fw-mgmt | MGMT (eth1) | 172.16.200.2 |
| wks01 | LAN | 172.16.150.50 |
| mgmt02 | MGMT | 172.16.200.11 |
| wazuh | MGMT | 172.16.200.10 |
| web01 | DMZ | 172.16.50.3 |

| Network | Subnet |
|---------|--------|
| WAN | 10.0.17.0/24 |
| DMZ | 172.16.50.0/29 |
| LAN | 172.16.150.0/24 |
| MGMT | 172.16.200.0/24 |

---

## WKS01 — Windows Client

### Create User & Add to Administrators
```cmd
net user charles Password123! /add
net localgroup Administrators charles /add
```

### Change Hostname
```powershell
Rename-Computer -NewName "wks01-charles" -Restart
```

### Network Configuration (GUI)
| Setting | Value |
|---------|-------|
| IP | 172.16.150.50 |
| Subnet | 255.255.255.0 |
| Gateway | 172.16.150.2 |
| DNS | 172.16.150.2 |

### Validation
```cmd
whoami
hostname
ping champlain.edu
```

---

## fw01 — Main Firewall

### NAT Rules — Allow Internet Access from All Networks
```bash
configure

set nat source rule 10 description 'NAT FROM DMZ to WAN'
set nat source rule 10 outbound-interface name 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'

set nat source rule 20 description 'NAT FROM LAN to WAN'
set nat source rule 20 outbound-interface name 'eth0'
set nat source rule 20 source address '172.16.150.0/24'
set nat source rule 20 translation address 'masquerade'

set nat source rule 30 description 'NAT FROM MGMT to WAN'
set nat source rule 30 outbound-interface name 'eth0'
set nat source rule 30 source address '172.16.200.0/24'
set nat source rule 30 translation address 'masquerade'

# RIP - Share routes with fw-mgmt
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29

commit
save
exit
```

### Remove Old Syslog Forwarding
```bash
configure
delete system syslog host 172.16.50.5
commit
save
exit
```

### Verify
```bash
show nat source rules
show ip route
```

### Export Config
```bash
show configuration commands
```

---

## fw-mgmt — Management Firewall

### Initial Configuration
```bash
configure

# Hostname
set system host-name 'fw-mgmt-charles'

# Password
set system login user vyos authentication plaintext-password 'YourPassword'

# Remove DHCP
delete interfaces ethernet eth0 address dhcp

# Configure interfaces
set interfaces ethernet eth0 address '172.16.150.3/24'
set interfaces ethernet eth0 description 'SEC350-LAN'
set interfaces ethernet eth1 address '172.16.200.2/24'
set interfaces ethernet eth1 description 'SEC350-MGMT'

# Default route - points to fw01
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2

# DNS
set system name-server 172.16.150.2

# DNS forwarding - allows MGMT hosts to resolve DNS
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/24
set service dns forwarding name-server 172.16.150.2

# RIP - Share routes with fw01
set protocols rip interface eth0
set protocols rip network '172.16.200.0/24'

commit
save
exit
```

### Verify
```bash
show interfaces
show ip route
ping 172.16.150.2
ping 8.8.8.8
```

### Export Config
```bash
show configuration commands
```

---

## mgmt02 — Windows Management Server

### Create User & Add to Administrators
```cmd
net user charles Password123! /add
net localgroup Administrators charles /add
```

### Change Hostname
```powershell
Rename-Computer -NewName "mgmt02-charles" -Restart
```

### Network Configuration (GUI)
| Setting | Value |
|---------|-------|
| IP | 172.16.200.11 |
| Subnet | 255.255.255.0 |
| Gateway | 172.16.200.2 |
| DNS | 172.16.200.2 |

### Validation
```cmd
whoami
hostname
ping champlain.edu
```

---

## wazuh — Security Monitoring Server

### Check Interface Name
```bash
ip a
```

### Configure Network
```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

Paste the following configuration:
```yaml
network:
  version: 2
  ethernets:
    ens18:
      addresses:
        - 172.16.200.10/24
      routes:
        - to: default
          via: 172.16.200.2
      nameservers:
        addresses:
          - 172.16.200.2
          - 8.8.8.8
```

### Apply Network Config
```bash
sudo netplan apply
```

### Create User with Sudo Access
```bash
sudo adduser charles
sudo usermod -aG sudo charles
```

### Change Hostname
```bash
sudo hostnamectl set-hostname wazuh-charles
```

### Verify
```bash
hostname
ping google.com
curl 172.16.50.3
```

---

## web01 — Clean Up Old Logging
```bash
ls -la /etc/rsyslog.d/
sudo rm /etc/rsyslog.d/50-default.conf
sudo systemctl restart rsyslog
```

---

## Key Concepts

| Concept | Description |
|---------|-------------|
| **NAT Rules** | Allow internal networks to access internet via masquerade |
| **RIP** | Dynamic routing protocol — firewalls share network routes automatically |
| **DNS Forwarding** | fw-mgmt forwards DNS requests from MGMT network to fw01 |
| **Static Route** | fw-mgmt uses fw01 as default gateway to reach the internet |