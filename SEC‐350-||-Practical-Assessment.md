# SEC350 Lab Journal - charles.batista
 
---
 
## Edge01 Configuration (VyOS)
 
### Interfaces
Set hostname:
```
set system host-name edge01-charles
```
 
Configured three interfaces:
```
set interfaces ethernet eth0 address '10.0.17.112/24'
set interfaces ethernet eth0 description 'WAN'
set interfaces ethernet eth1 address '172.16.150.2/24'
set interfaces ethernet eth1 description 'LAN'
set interfaces ethernet eth2 address '172.16.50.2/24'
set interfaces ethernet eth2 description 'DMZ'
```
 
**Mistake:** eth2 did not exist at first because the DMZ network interface had not been added in Proxmox. Had to shut down edge01, add a third NIC with bridge SEC03008 (DMZ), then boot back up.
 
**Mistake:** Had duplicate addresses on eth0 (10.0.17.110/24 and 10.0.17.112/24) and eth1 (172.16.50.2/29 and 172.16.150.2/24) from previous configurations. Deleted wrong addresses:
```
delete interfaces ethernet eth0 address '10.0.17.110/24'
delete interfaces ethernet eth1 address '172.16.50.2/29'
```
 
### Default Gateway and DNS
```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
```
 
### NAT Source Rules
**Mistake:** Used `outbound-interface 'eth0'` which failed. Newer VyOS requires the `name` keyword:
```
set nat source rule 10 outbound-interface name 'eth0'
set nat source rule 10 source address '172.16.150.0/24'
set nat source rule 10 translation address masquerade
 
set nat source rule 20 outbound-interface name 'eth0'
set nat source rule 20 source address '172.16.50.0/24'
set nat source rule 20 translation address masquerade
 
set nat source rule 30 outbound-interface name 'eth0'
set nat source rule 30 source address '10.0.17.0/24'
set nat source rule 30 translation address masquerade
```
 
**Mistake:** NAT rule 20 had wrong source address (172.16.150.0/24 instead of 172.16.50.0/24). Fixed:
```
delete nat source rule 20 source address '172.16.150.0/24'
set nat source rule 20 source address '172.16.50.0/24'
```
 
### DNS Forwarding
**Mistake:** Had leftover/incorrect entries from old configurations including wrong subnets and listen addresses. Cleaned up:
```
delete service dns forwarding allow-from '172.16.200.0/28'
delete service dns forwarding allow-from '172.16.50.0/29'
delete service dns forwarding listen-address '172.16.15.2'
```
 
Final DNS forwarding configuration:
```
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding allow-from '172.16.50.0/24'
set service dns forwarding allow-from '10.0.17.0/24'
set service dns forwarding name-server '10.0.17.2'
```
 
### RIP
```
set protocols rip interface eth2
set protocols rip network '172.16.50.0/24'
```
 
### NAT Destination Rules (Port Forwarding)
Forwarded port 80 to nginx:
```
set nat destination rule 10 inbound-interface name 'eth0'
set nat destination rule 10 destination address '10.0.17.112'
set nat destination rule 10 destination port '80'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '172.16.50.3'
set nat destination rule 10 translation port '80'
```
 
Forwarded port 2222 to jump on port 22:
```
set nat destination rule 20 inbound-interface name 'eth0'
set nat destination rule 20 destination address '10.0.17.112'
set nat destination rule 20 destination port '2222'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '172.16.50.4'
set nat destination rule 20 translation port '22'
```
 
### Firewall Zones
**Mistake:** Used old `zone-policy` syntax which is not valid in newer VyOS. Had to use `firewall zone` instead:
```
set firewall zone WAN default-action drop
set firewall zone WAN enable-default-log
set firewall zone WAN interface eth0
 
set firewall zone DMZ default-action drop
set firewall zone DMZ enable-default-log
set firewall zone DMZ interface eth2
 
set firewall zone LAN default-action drop
set firewall zone LAN enable-default-log
set firewall zone LAN interface eth1
```
 
### Firewall Rules
**Mistake:** Used `firewall name` syntax which is not valid in newer VyOS. Had to use `firewall ipv4 name` instead.
 
#### WAN-TO-DMZ
```
set firewall ipv4 name WAN-TO-DMZ default-action drop
set firewall ipv4 name WAN-TO-DMZ enable-default-log
set firewall ipv4 name WAN-TO-DMZ rule 10 action accept
set firewall ipv4 name WAN-TO-DMZ rule 10 state established
set firewall ipv4 name WAN-TO-DMZ rule 10 state related
set firewall ipv4 name WAN-TO-DMZ rule 20 action accept
set firewall ipv4 name WAN-TO-DMZ rule 20 destination address 172.16.50.3
set firewall ipv4 name WAN-TO-DMZ rule 20 destination port 80
set firewall ipv4 name WAN-TO-DMZ rule 20 protocol tcp
set firewall ipv4 name WAN-TO-DMZ rule 30 action accept
set firewall ipv4 name WAN-TO-DMZ rule 30 destination address 172.16.50.4
set firewall ipv4 name WAN-TO-DMZ rule 30 destination port 22
set firewall ipv4 name WAN-TO-DMZ rule 30 protocol tcp
```
 
#### DMZ-TO-WAN
```
set firewall ipv4 name DMZ-TO-WAN default-action drop
set firewall ipv4 name DMZ-TO-WAN enable-default-log
set firewall ipv4 name DMZ-TO-WAN rule 10 action accept
set firewall ipv4 name DMZ-TO-WAN rule 10 state established
set firewall ipv4 name DMZ-TO-WAN rule 10 state related
set firewall ipv4 name DMZ-TO-WAN rule 20 action accept
set firewall ipv4 name DMZ-TO-WAN rule 20 protocol icmp
```
 
#### WAN-TO-LAN
```
set firewall ipv4 name WAN-TO-LAN default-action drop
set firewall ipv4 name WAN-TO-LAN enable-default-log
set firewall ipv4 name WAN-TO-LAN rule 10 action accept
set firewall ipv4 name WAN-TO-LAN rule 10 state established
set firewall ipv4 name WAN-TO-LAN rule 10 state related
```
 
#### LAN-TO-WAN
```
set firewall ipv4 name LAN-TO-WAN default-action accept
set firewall ipv4 name LAN-TO-WAN enable-default-log
```
 
#### DMZ-TO-LAN
```
set firewall ipv4 name DMZ-TO-LAN default-action drop
set firewall ipv4 name DMZ-TO-LAN enable-default-log
set firewall ipv4 name DMZ-TO-LAN rule 10 action accept
set firewall ipv4 name DMZ-TO-LAN rule 10 state established
set firewall ipv4 name DMZ-TO-LAN rule 10 state related
set firewall ipv4 name DMZ-TO-LAN rule 20 action accept
set firewall ipv4 name DMZ-TO-LAN rule 20 destination address 172.16.200.10
set firewall ipv4 name DMZ-TO-LAN rule 20 destination port 1514-1515
set firewall ipv4 name DMZ-TO-LAN rule 20 protocol tcp
```
 
#### LAN-TO-DMZ
```
set firewall ipv4 name LAN-TO-DMZ default-action drop
set firewall ipv4 name LAN-TO-DMZ enable-default-log
set firewall ipv4 name LAN-TO-DMZ rule 10 action accept
set firewall ipv4 name LAN-TO-DMZ rule 10 state established
set firewall ipv4 name LAN-TO-DMZ rule 10 state related
set firewall ipv4 name LAN-TO-DMZ rule 20 action accept
set firewall ipv4 name LAN-TO-DMZ rule 20 destination address 172.16.50.3
set firewall ipv4 name LAN-TO-DMZ rule 20 destination port 80
set firewall ipv4 name LAN-TO-DMZ rule 20 protocol tcp
set firewall ipv4 name LAN-TO-DMZ rule 30 action accept
set firewall ipv4 name LAN-TO-DMZ rule 30 source address 172.16.150.10
set firewall ipv4 name LAN-TO-DMZ rule 30 destination port 22
set firewall ipv4 name LAN-TO-DMZ rule 30 protocol tcp
```
 
### Linking Firewalls to Zones
```
set firewall zone DMZ from WAN firewall name WAN-TO-DMZ
set firewall zone WAN from DMZ firewall name DMZ-TO-WAN
set firewall zone LAN from WAN firewall name WAN-TO-LAN
set firewall zone WAN from LAN firewall name LAN-TO-WAN
set firewall zone LAN from DMZ firewall name DMZ-TO-LAN
set firewall zone DMZ from LAN firewall name LAN-TO-DMZ
```
 
**Mistake:** LAN-TO-DMZ zone link was missing after initial setup. Had to re-add:
```
set firewall zone DMZ from LAN firewall name LAN-TO-DMZ
commit
save
```
 
---
 
## Nginx Server (172.16.50.3)
 
### Network Configuration
**Mistake:** Initially used ens160 as interface name but actual interface was ens18. Found by running `ip a`.
 
**Mistake:** Had both `gateway4` and `routes` in netplan file causing conflict. Removed `gateway4` and used only `routes`.
 
**Mistake:** Cloud-init kept overwriting netplan file. Fixed by disabling cloud-init network management:
```
sudo bash -c 'echo "network: {config: disabled}" > /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg'
```
 
**Mistake:** DMZ subnet was /29 not /24. Had to correct the subnet mask.
 
Final netplan configuration `/etc/netplan/50-cloud-init.yaml`:
```yaml
network:
  version: 2
  ethernets:
    ens18:
      addresses:
        - 172.16.50.3/29
      nameservers:
        addresses: [172.16.50.2]
      routes:
        - to: default
          via: 172.16.50.2
```
 
### User Creation
```
sudo useradd -m -s /bin/bash charles.batista
sudo passwd charles.batista
sudo usermod -aG sudo charles.batista
```
 
**Mistake:** charles.batista was not in sudoers. Had to switch to champuser to add to sudo group:
```
su - champuser
sudo usermod -aG sudo charles.batista
```
 
### Hostname
```
sudo hostnamectl set-hostname nginx-charles.batista
```
 
### Nginx Installation
```
sudo apt update && sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
sudo rm /var/www/html/index.nginx-debian.html
echo "nginx-charles.batista" | sudo tee /var/www/html/index.html
```
 
### Wazuh Agent Installation
```
sudo mkdir -p /usr/share/keyrings
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import
sudo chmod 644 /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
sudo apt update
sudo WAZUH_MANAGER='172.16.200.10' apt install wazuh-agent -y
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```
 
**Mistake:** Typo in GPG key path (keyrigs instead of keyrings). Fixed by running mkdir first and re-running the command carefully.
 
**Mistake:** Missing leading `/` in signed-by path when adding repo. `usr/share` instead of `/usr/share`. Fixed by re-running the echo command with correct path.
 
---
 
## Traveler Configuration (Windows - 10.0.17.12)
 
- Set static IP: 10.0.17.12, subnet 255.255.255.0, gateway 10.0.17.2, DNS 10.0.17.2
- Set hostname to `traveler-charles-batista` (dots not allowed in Windows hostnames)
- Created local admin user charles.batista
 
---
 
## DHCP Server (172.16.150.20)
 
### Network Configuration
```yaml
network:
  version: 2
  ethernets:
    ens18:
      addresses:
        - 172.16.150.20/24
      nameservers:
        addresses: [172.16.150.2]
      routes:
        - to: default
          via: 172.16.150.2
```
 
### ISC DHCP Server Installation
```
sudo apt update && sudo apt install isc-dhcp-server -y
```
 
### DHCP Configuration `/etc/dhcp/dhcpd.conf`
Added at bottom of file:
```
subnet 172.16.150.0 netmask 255.255.255.0 {
  range 172.16.150.100 172.16.150.150;
  option routers 172.16.150.2;
  option domain-name-servers 172.16.150.2;
}
```
 
**Mistake:** option routers was set to 172.16.150.150 instead of 172.16.150.2. WKS01 received wrong gateway. Fixed the config and restarted the service.
 
### Set Interface `/etc/default/isc-dhcp-server`
```
INTERFACESv4="ens18"
```
 
### Start Service
```
sudo systemctl enable isc-dhcp-server
sudo systemctl restart isc-dhcp-server
```
 
### Wazuh Agent Installation
Same steps as nginx but pointed to 172.16.200.10 as Wazuh manager. Set hostname:
```
sudo hostnamectl set-hostname dhcp-charles.batista
```
 
---
 
## Jump Server (172.16.50.4)
 
### Network Configuration
```yaml
network:
  version: 2
  ethernets:
    ens18:
      addresses:
        - 172.16.50.4/29
      nameservers:
        addresses: [172.16.50.2]
      routes:
        - to: default
          via: 172.16.50.2
```
 
### Setup
```
sudo hostnamectl set-hostname jump-charles.batista
sudo useradd -m -s /bin/bash charles.batista
sudo passwd charles.batista
sudo usermod -aG sudo charles.batista
sudo systemctl enable ssh
sudo systemctl start ssh
```
 
---
 
## Key Lessons Learned
 
1. Always run `ip a` before configuring netplan to confirm the interface name
2. In newer VyOS (1.4+), use `firewall ipv4 name` instead of `firewall name`
3. In newer VyOS, use `firewall zone` instead of `zone-policy`
4. In newer VyOS, NAT requires `outbound-interface name 'eth0'` not just `outbound-interface 'eth0'`
5. Always `commit` before `save` in VyOS
6. Cloud-init overwrites netplan — disable it with 99-disable-network-config.cfg
7. DMZ subnet is /29 not /24 — only 6 usable hosts
8. NAT port forwarding requires matching firewall rules that use the translated port, not the original port
9. Private IPs (DMZ/LAN) are not reachable from WAN directly — must use port forwarding through edge01's WAN IP
10. Always verify gateway in DHCP config — a typo can send clients the wrong gateway
