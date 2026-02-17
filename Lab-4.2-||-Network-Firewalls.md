<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lab 4.2: Zone-Based Firewalls</h1>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#overview">Overview</a></li>
<li><a href="https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#network-topology">Network Topology</a></li>
<li><a href="https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#firewall-fundamentals">Firewall Fundamentals</a></li>
<li><a href="https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#fw01-configuration">fw01 Configuration</a>
<ul>
<li><a href="https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#zone-setup">Zone Setup</a></li>
<li><a href="https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#wan--dmz-policy">WAN ↔ DMZ Policy</a></li>
<li><a href="https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#dmz--lan-policy">DMZ ↔ LAN Policy</a></li>
<li><a href="https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#lan--wan-policy">LAN ↔ WAN Policy</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#fw-mgmt-configuration">fw-mgmt Configuration</a>
<ul>
<li><a href="https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#zone-setup-1">Zone Setup</a></li>
<li><a href="https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#lan-to-mgmt-policy">LAN-to-MGMT Policy</a></li>
<li><a href="https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#mgmt-to-lan-policy">MGMT-to-LAN Policy</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#debugging-techniques">Debugging Techniques</a></li>
<li><a href="https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#firewall-rule-design-principles">Firewall Rule Design Principles</a></li>
<li><a href="https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#wazuh-integration">Wazuh Integration</a></li>
<li><a href="https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#configuration-export">Configuration Export</a></li>
</ul>
<hr>
<h2>Overview</h2>
<p>This lab implements a <strong>zone-based firewall</strong> architecture across two VyOS firewalls (<code>fw01</code> and <code>fw-mgmt</code>). Unlike traditional per-interface packet filtering, zone-based firewalls group interfaces into named security zones and enforce directional policies between them.</p>
<p><strong>Key design goals:</strong></p>
<ul>
<li>Apply a <strong>default-deny</strong> posture — all traffic is blocked unless explicitly permitted</li>
<li>Enforce the <strong>principle of least privilege</strong> — allow only what is necessary</li>
<li>Provide <strong>full logging</strong> of dropped traffic for security monitoring</li>
<li>Integrate with <strong>Wazuh</strong> for centralized log analysis</li>
</ul>
<hr>
<h2>Network Topology</h2>
<h3>Security Zones</h3>

Zone | Subnet | Description
-- | -- | --
WAN | 10.0.17.0/24 | Untrusted external network
DMZ | 172.16.50.0/29 | Public-facing servers (web01, log01)
LAN | 172.16.150.0/24 | Internal users and workstations
MGMT | 172.16.200.0/24 | Management and monitoring tools


<hr>
<h2>Wazuh Integration</h2>
<p>Wazuh collects and analyzes firewall logs from VyOS, providing:</p>
<ul>
<li><strong>Port scan detection</strong> — multiple blocked connection attempts from one source</li>
<li><strong>Compromised host identification</strong> — unusual or unexpected outbound connections</li>
<li><strong>Compliance auditing</strong> — who accessed what, and when</li>
<li><strong>Capacity planning</strong> — traffic volume and pattern analysis</li>
</ul>
<h3>Lab Verification</h3>
<ul>
<li>SSH authentication failures from <code>mgmt01</code> to <code>web01</code> were tagged with <code>fw-mgmt-test</code></li>
<li>Events were successfully captured in Wazuh Security Events</li>
<li>Confirmed end-to-end visibility: firewall permits traffic → Wazuh logs and analyzes activity</li>
</ul>
<hr>
<h2>Configuration Export</h2>
<pre><code class="language-bash"># Export full running config (fw01)
show configuration commands &gt; /home/champuser/fw01-week4-config.txt

# Export full running config (fw-mgmt)
show configuration commands &gt; /home/champuser/fw-mgmt-week4-config.txt

# Export firewall rules only
show firewall ipv4 name | save /tmp/firewall-rules.txt

# Export zone assignments
show firewall zone | save /tmp/zones.txt
</code></pre>
<p><strong>Version control best practices:</strong></p>
<ul>
<li>Export after every major change</li>
<li>Include the date in the filename (e.g., <code>fw01-2024-11-01.txt</code>)</li>
<li>Store configs in Git with commit messages explaining <em>why</em> the change was made</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Lab 4.2: Zone-Based Firewalls

## Table of Contents
- [[Overview](https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#overview)](#overview)
- [[Network Topology](https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#network-topology)](#network-topology)
- [[Firewall Fundamentals](https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#firewall-fundamentals)](#firewall-fundamentals)
- [[fw01 Configuration](https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#fw01-configuration)](#fw01-configuration)
  - [[Zone Setup](https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#zone-setup)](#zone-setup)
  - [[WAN ↔ DMZ Policy](https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#wan--dmz-policy)](#wan--dmz-policy)
  - [[DMZ ↔ LAN Policy](https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#dmz--lan-policy)](#dmz--lan-policy)
  - [[LAN ↔ WAN Policy](https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#lan--wan-policy)](#lan--wan-policy)
- [[fw-mgmt Configuration](https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#fw-mgmt-configuration)](#fw-mgmt-configuration)
  - [[Zone Setup](https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#zone-setup-1)](#zone-setup-1)
  - [[LAN-to-MGMT Policy](https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#lan-to-mgmt-policy)](#lan-to-mgmt-policy)
  - [[MGMT-to-LAN Policy](https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#mgmt-to-lan-policy)](#mgmt-to-lan-policy)
- [[Debugging Techniques](https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#debugging-techniques)](#debugging-techniques)
- [[Firewall Rule Design Principles](https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#firewall-rule-design-principles)](#firewall-rule-design-principles)
- [[Wazuh Integration](https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#wazuh-integration)](#wazuh-integration)
- [[Configuration Export](https://claude.ai/chat/7d1f66a5-90fd-40af-a8fb-0a7405046e34#configuration-export)](#configuration-export)

---

## Overview

This lab implements a **zone-based firewall** architecture across two VyOS firewalls (`fw01` and `fw-mgmt`). Unlike traditional per-interface packet filtering, zone-based firewalls group interfaces into named security zones and enforce directional policies between them.

**Key design goals:**
- Apply a **default-deny** posture — all traffic is blocked unless explicitly permitted
- Enforce the **principle of least privilege** — allow only what is necessary
- Provide **full logging** of dropped traffic for security monitoring
- Integrate with **Wazuh** for centralized log analysis

---

## Network Topology

### Security Zones

| Zone | Subnet | Description |
|------|--------|-------------|
| **WAN** | `10.0.17.0/24` | Untrusted external network |
| **DMZ** | `172.16.50.0/29` | Public-facing servers (`web01`, `log01`) |
| **LAN** | `172.16.150.0/24` | Internal users and workstations |
| **MGMT** | `172.16.200.0/24` | Management and monitoring tools |

### Firewalls

#### fw01 — Main Gateway
| Interface | Zone | IP Address |
|-----------|------|------------|
| `eth0` | WAN | `10.0.17.112` |
| `eth1` | DMZ | `172.16.50.2` |
| `eth2` | LAN | `172.16.150.2` |

#### fw-mgmt — Management Gateway
| Interface | Zone | IP Address |
|-----------|------|------------|
| `eth0` | LAN | `172.16.150.3` |
| `eth1` | MGMT | `172.16.200.2` |

### Traffic Flow Diagram

```
Internet
    │
  [WAN]
    │
  fw01 ── [DMZ] ── web01, log01
    │
  [LAN] ── wks01, mgmt01
    │
 fw-mgmt
    │
  [MGMT] ── wazuh, mgmt02
```

---

## Firewall Fundamentals

### Zone-Based vs. Interface-Based Firewalls

Traditional packet filtering applies rules to individual interfaces. Zone-based firewalls group interfaces into **security zones** and define policies for traffic flowing **between zones**. This provides:

- Cleaner, more readable policy definitions
- Scalability as the network grows
- Explicit, auditable traffic flows between security domains

### Default-Deny Philosophy

All traffic is blocked by default unless **explicitly allowed**. This "whitelist" approach is required by many compliance frameworks and means that:

- New or unknown attack vectors are blocked automatically
- Every allowed flow requires a deliberate security decision
- The overall attack surface is minimized

### Stateful Inspection

VyOS tracks connection state in memory. This allows return traffic to flow without requiring explicit rules in both directions:

| State | Meaning |
|-------|---------|
| `established` | Return packets for an already-initiated connection |
| `related` | Associated connections (e.g., FTP data channel, ICMP errors) |

**Best practice:** Add an `established/related` accept rule to every "return" firewall to allow responses back through.

---

## fw01 Configuration

### Zone Setup

```bash
configure

# Create zones
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN

# Assign interfaces
set firewall zone WAN member interface eth0
set firewall zone DMZ member interface eth1
set firewall zone LAN member interface eth2

commit
save
```

Verify:
```bash
show firewall zone
```

---

### WAN ↔ DMZ Policy

#### Step 1 — Create firewalls with default-deny

```bash
configure

set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name WAN-to-DMZ default-log

set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name DMZ-to-WAN default-log

set firewall zone DMZ from WAN firewall name WAN-to-DMZ
set firewall zone WAN from DMZ firewall name DMZ-to-WAN

commit
save
```

> **Test:** From `rw01` (WAN), `ping -c 4 172.16.50.3` should return 100% packet loss. ✅

#### Step 2 — Allow HTTP inbound to web01

```bash
configure

set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name WAN-to-DMZ rule 10 description "Allow HTTP to web01"

commit
save
```

> ⚠️ **Problem:** Requests reach `web01`, but responses are blocked because `DMZ-to-WAN` has no return rule.

#### Step 3 — Allow established/related responses

```bash
configure

set firewall ipv4 name DMZ-to-WAN rule 10 action accept
set firewall ipv4 name DMZ-to-WAN rule 10 state established
set firewall ipv4 name DMZ-to-WAN rule 10 state related
set firewall ipv4 name DMZ-to-WAN rule 10 description "Allow established/related"

commit
save
```

> **Test:** `curl http://172.16.50.3` from `rw01` should return `200 OK`. ✅

---

### DMZ ↔ LAN Policy

#### Step 1 — Create firewalls with default-deny

```bash
configure

set firewall ipv4 name LAN-to-DMZ default-action drop
set firewall ipv4 name LAN-to-DMZ default-log

set firewall ipv4 name DMZ-to-LAN default-action drop
set firewall ipv4 name DMZ-to-LAN default-log

set firewall zone DMZ from LAN firewall name LAN-to-DMZ
set firewall zone LAN from DMZ firewall name DMZ-to-LAN

commit
save
```

#### Step 2 — Fix Wazuh agent connectivity

After enabling the `DMZ-to-LAN` firewall, the Wazuh agent on `web01` loses connectivity. Firewall logs reveal the cause:

```bash
# Check logs for Wazuh ports
cat /var/log/messages.1 | grep 1515 | head -5
```

**Log output:**
```
[ipv4-WAN-DMZ-to-LAN-default-D] IN=eth1 OUT=eth2 SRC=172.16.50.3 DST=172.16.200.10 PROTO=TCP DPT=1515
```

**Analysis:**
- `web01` (`172.16.50.3`) is trying to reach Wazuh (`172.16.200.10`) on port `1515`
- The MGMT network is accessed via the LAN zone on `fw01`, then routed through `fw-mgmt`
- The `DMZ-to-LAN` default-drop is blocking Wazuh enrollment traffic

**Fix:**
```bash
configure

# Allow Wazuh agent ports from DMZ to Wazuh server
set firewall ipv4 name DMZ-to-LAN rule 1 action accept
set firewall ipv4 name DMZ-to-LAN rule 1 protocol tcp
set firewall ipv4 name DMZ-to-LAN rule 1 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 1 destination port 1514,1515
set firewall ipv4 name DMZ-to-LAN rule 1 description "Allow Wazuh agent traffic"

# Allow return traffic
set firewall ipv4 name LAN-to-DMZ rule 1 action accept
set firewall ipv4 name LAN-to-DMZ rule 1 state established
set firewall ipv4 name LAN-to-DMZ rule 1 state related
set firewall ipv4 name LAN-to-DMZ rule 1 description "Allow established/related"

commit
save
```

#### Step 3 — Allow LAN access to DMZ

```bash
configure

# Rule 10: Allow HTTP from LAN to web01
set firewall ipv4 name LAN-to-DMZ rule 10 action accept
set firewall ipv4 name LAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name LAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name LAN-to-DMZ rule 10 description "Allow HTTP from LAN to web01"

# Rule 20: Allow SSH from mgmt01 to DMZ hosts
set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 20 description "Allow SSH from mgmt01 to DMZ"

commit
save
```

---

### LAN ↔ WAN Policy

> ⚠️ **Security Trade-off:** LAN users need internet access for day-to-day work. This requires a broadly permissive outbound rule, which introduces risk if a workstation is compromised (data exfiltration, C2 callbacks). Future mitigations include web proxy/URL filtering, DLP, and egress monitoring.

```bash
configure

# LAN outbound: allow all
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name LAN-to-WAN default-log
set firewall ipv4 name LAN-to-WAN rule 1 action accept
set firewall ipv4 name LAN-to-WAN rule 1 protocol all
set firewall ipv4 name LAN-to-WAN rule 1 description "Allow LAN clients to WAN"

# WAN inbound: established/related only
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name WAN-to-LAN default-log
set firewall ipv4 name WAN-to-LAN rule 1 action accept
set firewall ipv4 name WAN-to-LAN rule 1 state established
set firewall ipv4 name WAN-to-LAN rule 1 state related
set firewall ipv4 name WAN-to-LAN rule 1 description "Allow established/related"

set firewall zone WAN from LAN firewall name LAN-to-WAN
set firewall zone LAN from WAN firewall name WAN-to-LAN

commit
save
```

**Verification from `wks01`:**
```bash
curl http://www.champlain.edu   # Expected: Success ✅
ping -c 4 8.8.8.8              # Expected: Success ✅
```

---

## fw-mgmt Configuration

The management firewall isolates the MGMT zone, enforcing that:
- MGMT systems can reach LAN and DMZ for administration
- Only `mgmt01` can access the Wazuh dashboard from LAN
- DMZ systems can only reach Wazuh for agent communication
- MGMT has **no internet access** (air-gapped)

### Zone Setup

```bash
configure

set firewall zone LAN member interface eth0
set firewall zone MGMT member interface eth1

commit
save
```

---

### LAN-to-MGMT Policy

```bash
configure

set firewall ipv4 name LAN-to-MGMT default-action drop
set firewall ipv4 name LAN-to-MGMT default-log

# Rule 1: Allow established/related
set firewall ipv4 name LAN-to-MGMT rule 1 action accept
set firewall ipv4 name LAN-to-MGMT rule 1 state established
set firewall ipv4 name LAN-to-MGMT rule 1 state related
set firewall ipv4 name LAN-to-MGMT rule 1 description "Allow established/related"

# Rule 10: Wazuh agent ports (all LAN hosts)
set firewall ipv4 name LAN-to-MGMT rule 10 action accept
set firewall ipv4 name LAN-to-MGMT rule 10 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 10 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 10 destination port 1514,1515
set firewall ipv4 name LAN-to-MGMT rule 10 description "Allow Wazuh agent traffic"

# Rule 20: HTTPS to Wazuh dashboard (mgmt01 only)
set firewall ipv4 name LAN-to-MGMT rule 20 action accept
set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443
set firewall ipv4 name LAN-to-MGMT rule 20 description "Allow mgmt01 HTTPS to Wazuh"

# Rule 30: SSH to Wazuh (mgmt01 only)
set firewall ipv4 name LAN-to-MGMT rule 30 action accept
set firewall ipv4 name LAN-to-MGMT rule 30 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 30 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 30 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 30 destination port 22
set firewall ipv4 name LAN-to-MGMT rule 30 description "Allow mgmt01 SSH to Wazuh"

set firewall zone MGMT from LAN firewall name LAN-to-MGMT

commit
save
```

---

### MGMT-to-LAN Policy

```bash
configure

set firewall ipv4 name MGMT-to-LAN default-action drop
set firewall ipv4 name MGMT-to-LAN default-log

# Rule 1: Allow established/related
set firewall ipv4 name MGMT-to-LAN rule 1 action accept
set firewall ipv4 name MGMT-to-LAN rule 1 state established
set firewall ipv4 name MGMT-to-LAN rule 1 state related
set firewall ipv4 name MGMT-to-LAN rule 1 description "Allow established/related"

# Rule 10: MGMT can initiate connections to LAN
set firewall ipv4 name MGMT-to-LAN rule 10 action accept
set firewall ipv4 name MGMT-to-LAN rule 10 destination address 172.16.150.0/24
set firewall ipv4 name MGMT-to-LAN rule 10 description "Allow MGMT to LAN"

# Rule 20: MGMT can initiate connections to DMZ
set firewall ipv4 name MGMT-to-LAN rule 20 action accept
set firewall ipv4 name MGMT-to-LAN rule 20 destination address 172.16.50.0/29
set firewall ipv4 name MGMT-to-LAN rule 20 description "Allow MGMT to DMZ"

set firewall zone LAN from MGMT firewall name MGMT-to-LAN

commit
save
```

**Verification from `mgmt02`:**
```bash
wget http://172.16.50.3    # DMZ web01 — Expected: Success ✅
ping -c 4 172.16.150.10    # LAN mgmt01 — Expected: Success ✅
ping -c 4 8.8.8.8          # Internet  — Expected: 100% packet loss ✅
```

---

## Debugging Techniques

### Log Analysis

```bash
# Real-time monitoring
tail -f /var/log/messages.1 | grep FIREWALL_NAME

# Filter by port
cat /var/log/messages.1 | grep "DPT=1514"

# Filter by IP
cat /var/log/messages.1 | grep "172.16.50.3"

# Count all default-drops
cat /var/log/messages.1 | grep "default-D" | wc -l
```

**Example log entry:**
```
[ipv4-WAN-DMZ-to-WAN-default-D] IN=eth1 OUT=eth0 SRC=172.16.50.3 DST=199.232.x.x PROTO=TCP SPT=51012 DPT=443
```

### Rule Order

Rules are evaluated **top to bottom — first match wins.** Use increments of 10 when numbering rules so you can insert rules later without renumbering.

```bash
show firewall ipv4 name FIREWALL-NAME
```

### Common Issues

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Traffic blocked after adding rule | Rule hits default-drop before your rule | Check rule numbers and order |
| One-way connectivity | Missing `established/related` rule on return path | Add return rule to opposite firewall |
| Logs not showing drops | `default-log` not configured, or log rotation | Verify config; check `messages` vs `messages.1` |
| Can't connect after changes | Service not running, or routing issue | `ping` → `telnet <ip> <port>` → `traceroute` |

### Testing Methodology

1. Configure the rule with `configure` + `commit` (**don't `save` yet**)
2. Test functionality
3. If broken → `rollback 1`
4. If working → `save`

> ⚠️ **Always remove temporary "allow-all" test rules after debugging!**

---

## Firewall Rule Design Principles

| Principle | Description |
|-----------|-------------|
| **Default Deny** | Start with everything blocked; explicitly allow what's needed |
| **Least Privilege** | Use specific IPs, ports, and protocols — avoid broad "allow all" rules where possible |
| **Document Everything** | Use `description` fields; reference ticket numbers |
| **Log Drops** | Always enable `default-log`; review logs regularly |
| **Use Rule Increments** | Number rules `10, 20, 30...` to allow future insertions |
| **Test Before Saving** | `commit` first, test, then `save` — use `rollback 1` if needed |

---

## Wazuh Integration

Wazuh collects and analyzes firewall logs from VyOS, providing:

- **Port scan detection** — multiple blocked connection attempts from one source
- **Compromised host identification** — unusual or unexpected outbound connections
- **Compliance auditing** — who accessed what, and when
- **Capacity planning** — traffic volume and pattern analysis

### Lab Verification

- SSH authentication failures from `mgmt01` to `web01` were tagged with `fw-mgmt-test`
- Events were successfully captured in Wazuh Security Events
- Confirmed end-to-end visibility: firewall permits traffic → Wazuh logs and analyzes activity

---

## Configuration Export

```bash
# Export full running config (fw01)
show configuration commands > /home/champuser/fw01-week4-config.txt

# Export full running config (fw-mgmt)
show configuration commands > /home/champuser/fw-mgmt-week4-config.txt

# Export firewall rules only
show firewall ipv4 name | save /tmp/firewall-rules.txt

# Export zone assignments
show firewall zone | save /tmp/zones.txt
```

**Version control best practices:**
- Export after every major change
- Include the date in the filename (e.g., `fw01-2024-11-01.txt`)
- Store configs in Git with commit messages explaining *why* the change was made