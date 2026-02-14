# Wazuh SIEM Implementation - Lab 4.1

## Overview

Wazuh is a free, open-source security monitoring platform that provides threat detection, integrity monitoring, incident response, and compliance monitoring. Unlike traditional syslog servers, Wazuh uses an agent-based architecture that allows for more sophisticated data collection, filtering, and real-time security analysis.

**Lab Environment:**
- **Wazuh Server:** 172.16.200.10 (MGMT network)
- **Monitored Agent:** web01 - 172.16.50.3 (DMZ network)
- **Management Station:** mgmt01 - 172.16.150.10 (LAN network)

---

## Part 1: Wazuh Server Installation

### Network Configuration

The Wazuh server was deployed on the **MGMT network** (172.16.200.0/24) for security isolation. This placement ensures:
- Separation from production traffic
- Protection from direct internet exposure
- Centralized management alongside other administrative tools

**Initial network troubleshooting:**

Verified network connectivity before installation:
```bash
# Check IP configuration
ip addr show
# Output: ens18: 172.16.200.10/24

# Verify routing
ip route show
# Output: default via 172.16.200.2 dev ens18 proto static

# Test connectivity path
ping -c 4 172.16.200.2    # Gateway (fw-mgmt)
ping -c 4 172.16.150.2    # fw01
ping -c 4 10.0.17.2       # WAN gateway
ping -c 4 8.8.8.8         # Internet connectivity
```

### Installation Process

**System Requirements:**
- Minimum: 2 CPU cores, 4 GB RAM
- Operating System: Ubuntu 22.04 LTS
- Network: Internet connectivity required for package downloads

**Installation command:**
```bash
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
```

**Installation breakdown:**
- `curl -sO` - Downloads the installer script silently
- `-a` flag - All-in-one installation (Indexer, Manager, Dashboard)
- `-i` flag - Ignores health checks (useful for lab environments)

**Installation components:**
1. **Wazuh Indexer** - Stores and indexes security events (based on OpenSearch)
2. **Wazuh Manager** - Central analysis engine and rule processor
3. **Wazuh Dashboard** - Web-based visualization and management interface

The installation takes approximately 5-10 minutes and generates random admin credentials:
```
User: admin
Password: <random_password>
```

** Important:** Save these credentials immediately - they're only displayed once during installation.

### Accessing the Dashboard

**Access URL:** `https://172.16.200.10`

**From mgmt01:**
1. Open web browser (Firefox/Chrome)
2. Navigate to `https://172.16.200.10`
3. Accept the self-signed certificate warning (expected in lab environments)
4. Login with admin credentials


## Part 2: Agent Deployment on web01

### Creating Agent Groups

Agent groups allow for organized management and targeted rule deployment.

**Steps to create "linux" group:**
1. Navigate to **☰ Menu → Management → Groups**
2. Click **"Add new group"**
3. Name: `linux`
4. Save configuration

### Agent Installation

**Target System:** web01 (172.16.50.3) - Rocky Linux web server in DMZ

**Generate deployment commands:**
1. Navigate to **☰ Menu → Agents → Deploy new agent**
2. Configure deployment parameters:
   - **Operating System:** Red Hat/CentOS
   - **Version:** CentOS 6 or higher
   - **Architecture:** x86_64
   - **Server address:** 172.16.200.10
   - **Agent group:** linux
   - **Agent name:** web01

**Installation on web01:**
```bash
# SSH to web01
ssh champuser@172.16.50.3

# Install required dependency
sudo yum install chkconfig -y

# Install Wazuh agent with group assignment
sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm

# Start and enable the agent service
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent

# Verify agent status
sudo systemctl status wazuh-agent
```

**Verification in Dashboard:**
1. Return to Wazuh Dashboard on mgmt01
2. Navigate to **Agents** section
3. Confirm web01 appears with:
   - **Status:** Active
   - **IP:** 172.16.50.3
   - **Group:** linux
   - **OS:** Rocky Linux / CentOS

---

## Part 3: Wazuh Agent Directory Structure


**Example usage:**
```bash
# Check agent status
sudo /var/ossec/bin/wazuh-control status

# Restart agent
sudo /var/ossec/bin/wazuh-control restart
```

---

## Part 4: Security Event Detection

### Generating Test Events

**Objective:** Trigger and detect failed SSH authentication attempts

**Test:**

# From mgmt01 or wazuh server, attempt SSH with invalid usernames
ssh fakeuser@172.16.50.3
ssh invaliduser@172.16.50.3
ssh hacker@172.16.50.3
```
