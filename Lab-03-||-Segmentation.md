# Module 03 Lab - Command Reference

## WKS01 (Windows Client)

# Create user and add to administrators
net user charles Password123! /add
net localgroup Administrators charles /add

# Change hostname
Rename-Computer -NewName "wks01-charles" -Restart

# Network configuration (GUI)
IP: 172.16.150.50
Subnet: 255.255.255.0
Gateway: 172.16.150.2
DNS: 172.16.150.2

# Validation
whoami
hostname
ping champlain.edu

---

## fw01 (Main Firewall)

configure

# NAT Rules - Allow internet access from all networks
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

# Remove old syslog forwarding
configure
delete system syslog host 172.16.50.5
commit
save
exit

# Verify
show nat source rules
show ip route

---

## fw-mgmt (Management Firewall)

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

# Verify
show interfaces
show ip route
ping 172.16.150.2
ping 8.8.8.8

---

## mgmt02 (Windows Management Server)

# Create user
net user charles Password123! /add
net localgroup Administrators charles /add

# Change hostname
Rename-Computer -NewName "mgmt02-charles" -Restart

# Network configuration (GUI)
IP: 172.16.200.11
Subnet: 255.255.255.0
Gateway: 172.16.200.2
DNS: 172.16.200.2

# Validation
whoami
hostname
ping champlain.edu

---

## wazuh (Security Monitoring Server)

# Check interface name
ip a

# Configure network
sudo nano /etc/netplan/50-cloud-init.yaml

# Paste this configuration:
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

# Apply network config
sudo netplan apply

# Create user with sudo access
sudo adduser charles
sudo usermod -aG sudo charles

# Change hostname
sudo hostnamectl set-hostname wazuh-charles

# Verify
hostname
ping google.com
curl 172.16.50.3

---

## web01 (Clean up old logging)

# Remove old rsyslog config for log01
ls -la /etc/rsyslog.d/
sudo rm /etc/rsyslog.d/50-default.conf
sudo systemctl restart rsyslog

---

## Export Firewall Configs

# On fw01
show configuration commands

# On fw-mgmt
show configuration commands

---

## Key Concepts

- NAT Rules: Allow internal networks to access internet via masquerade
- RIP: Dynamic routing protocol - firewalls share network routes automatically
- DNS Forwarding: fw-mgmt forwards DNS requests from MGMT network to fw01
- Static Route: fw-mgmt uses fw01 as default gateway to reach internet

---

## Network Summary

WAN: 10.0.17.0/24
DMZ: 172.16.50.0/29
LAN: 172.16.150.0/24
MGMT: 172.16.200.0/24

fw01: 10.0.17.112 (WAN), 172.16.50.2 (DMZ), 172.16.150.2 (LAN)
fw-mgmt: 172.16.150.3 (LAN), 172.16.200.2 (MGMT)
wks01: 172.16.150.50 (LAN)
mgmt02: 172.16.200.11 (MGMT)
wazuh: 172.16.200.10 (MGMT)
web01: 172.16.50.3 (DMZ)