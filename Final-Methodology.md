# Capstone Methodology

## Part 1: Network Setup

<details>
<summary><b>VLAN Architecture</b></summary>

### Topology Overview
Isolated virtual lab with functional separation via VLANs, routed through pfSense firewall with inter-VLAN access controls.

### VLAN Configuration

| VLAN | Purpose | Network | Gateway |
|------|---------|---------|---------|
| 10 | DMZ (Web Server) | 10.10.10.0/24 | 10.10.10.1 |
| 20 | Security Monitoring (Splunk) | 10.10.20.0/24 | 10.10.20.1 |
| 30 | Attacker Network (Kali) | 10.10.30.0/24 | 10.10.30.1 |

</details>

<details>
<summary><b>Virtual Machines (4 Core VMs)</b></summary>

### 1. pfSense Gateway
**Purpose:** Core gateway, firewall, NAT, VLAN routing, traffic segmentation  
**Interfaces:** VLAN 10, 20, 30  
**Specs:** 2 vCPU | 4 GB RAM | 16 GB disk

### 2. Splunk + IDS Server
**Purpose:** SIEM (Splunk Enterprise), Network IDS (Suricata/Zeek), log aggregation  
**IP:** 10.10.20.10 (VLAN 20)  
**Specs:** 6 vCPU | 16 GB RAM | 200 GB disk (SSD recommended)  
**Note:** Resource-intensive due to combined IDS + SIEM workload

### 3. DMZ Application Server
**Purpose:** Vulnerable web app (DVWA), MySQL/MariaDB, Postfix/Dovecot mail server  
**IP:** 10.10.10.10 (VLAN 10)  
**Specs:** 3 vCPU | 6 GB RAM | 100 GB disk

### 4. Kali Attack Platform
**Purpose:** Primary attacker system with pen-test tools (nmap, Metasploit, Responder, BloodHound, Burp Suite)  
**IP:** 10.10.30.10 (VLAN 30)  
**Specs:** 3 vCPU | 6 GB RAM | 100 GB disk

</details>

<details>
<summary><b>Network Build Steps</b></summary>

### Proxmox VLAN Configuration
1. Create VLAN-aware Linux bridge `vmbr0`
2. Add VLANs: 10, 20, 30
3. Configure physical NIC trunk port with VLAN tags
4. Verify VM VLAN assignment capability

### pfSense Deployment
1. Create VM with WAN (vmbr0) and LAN trunk (vmbr0, VLAN-aware)
2. Install pfSense, create VLAN interfaces (10, 20, 30)
3. Assign subnets to interfaces
4. Configure automatic outbound NAT
5. Create inter-VLAN firewall rules (default deny, explicit allow)
6. Test connectivity from VLAN 10

### Splunk + IDS Server Build
1. Install Ubuntu Server → assign IP 10.10.20.10 (VLAN 20)
2. Install Splunk Enterprise, create indexes: `winevt`, `linux`, `pfSense`, `web_access`, `ids`
3. Enable data receiver port 9997
4. Install and configure Suricata/Zeek for network monitoring
5. Snapshot after configuration

### DMZ Application Server Build
1. Install Ubuntu Server → assign IP 10.10.10.10 (VLAN 10)
2. Install Apache/Nginx, deploy DVWA
3. Install MySQL/MariaDB, create database schema
4. Install Postfix/Dovecot for mail testing
5. Configure log forwarding to Splunk via Universal Forwarder
6. Snapshot final configuration

### Kali Attacker VM Build
1. Install Kali Linux → assign IP 10.10.30.10 (VLAN 30)
2. Update tools: nmap, Metasploit, Responder, BloodHound, Burp Suite
3. Add SecLists and additional exploitation utilities
4. Configure pfSense egress restrictions
5. Create attack-ready snapshot

</details>

<details>
<summary><b>Splunk Configuration</b></summary>

### Installation
```bash
wget -O splunk.deb https://download.splunk.com/products/splunk/releases/latest/linux/splunk.deb
sudo dpkg -i splunk.deb
sudo /opt/splunk/bin/splunk start --accept-license
```

### Index Creation
Create indexes: `winevt`, `linux`, `pfSense`, `web_access`, `ids`

### Enable Data Receivers
```bash
/opt/splunk/bin/splunk enable listen 9997
```
Optional: Enable HTTP Event Collector (HEC) via Settings → Data Inputs

### Universal Forwarder Deployment

**Linux hosts:**
```bash
wget -O splunkforwarder.deb https://download.splunk.com/products/universalforwarder/releases/latest/linux/splunkforwarder.deb
sudo dpkg -i splunkforwarder.deb
/opt/splunkforwarder/bin/splunk add forward-server 10.10.20.10:9997 -auth admin:password
```

**Windows hosts (if added):**  
Download MSI → Install → Configure forwarding to 10.10.20.10:9997

### Data Sources

| Source | Logs Collected |
|--------|----------------|
| Linux (DMZ) | /var/log/syslog, auth logs, Apache/Nginx logs |
| pfSense | Firewall logs via syslog (port 514) |
| Suricata/Zeek | IDS alerts and network traffic analysis |

### Verification
```spl
index=* | stats count by host
```

### Alert Examples
- Excessive failed logins
- New admin account creation
- Web attacks (SQLi, XSS)
- IDS alerts (Suricata signatures)

</details>

---

## Part 2: Penetration Testing & Playbooks

<details>
<summary><b>Stage 1: Information Gathering (Stealthy Recon)</b></summary>

**Goal:** Collect intelligence while minimizing noisy signatures

- Passive DNS / WHOIS / banner collection
- ARP / LLMNR / NetBIOS discovery
- Service/version fingerprinting (low-and-slow)
- Credential-harvesting probes (quiet SMB/LDAP queries)
- Web reconnaissance and spidering (throttled)
- Low-volume SQL injection probing
- Email reconnaissance (phishing research)

</details>

<details>
<summary><b>Stage 2: Attack Scenarios (≈10 Attacks)</b></summary>

Each attack will document: objective, approach, success criteria, detection indicators, and remediation steps.

1. **SQL Injection** → Database exfiltration (PII)
2. **RDP Brute-Force** → Domain account compromise
3. **SMB/NTLM Relay & LLMNR Poisoning** → Credential capture
4. **Phishing Email** → Credential harvest / link click
5. **Web Shell Upload** → Remote code execution & persistence
6. **Linux Privilege Escalation** → SUID / misconfiguration exploitation
7. **Kerberos Attack** → Pass-the-Hash / Pass-the-Ticket simulation
8. **Malware Drop + Beacon** → Simulated C2 callback
9. **Data Exfiltration** → DNS or HTTP tunneling
10. **Web App Authorization Flaw** → Admin takeover (IDOR / broken auth)

</details>

<details>
<summary><b>Stage 3: End-to-End Scenarios (Attacker vs. Defender)</b></summary>

### Scenario A: Phishing → Credential Capture → Lateral Movement

**Attacker Steps:**
1. Craft spoofed HR email with link to mock login page
2. Host credential-logging page on DMZ web VM (10.10.10.10)
3. Send to simulated user account

**Defender Steps:**
1. Intentionally click link and submit credentials
2. Detect web POST to `/login` endpoint
3. Identify suspicious authentication patterns

**Splunk Detection:**
```spl
index=mail | search recipient="user@lab.local"
index=web_access uri="/phish_login" | table _time, src_ip, user_agent
index=linux sourcetype=apache_access | search POST /login
```

**Evidence to Collect:**
- Webserver access logs
- Captured credential file
- Packet capture (PCAP)

**Playbook Actions:**
- Credential reset
- User notification
- Block phishing domain at pfSense
- Update security awareness training

---

### Scenario B: SMB LLMNR Poisoning → Credential Capture → Admin Access

**Attacker Steps:**
1. Run Responder on Kali VM (10.10.30.10)
2. Capture NTLMv2 hashes via name resolution poisoning
3. Attempt authentication relay to test share

**Defender Steps:**
1. Detect LLMNR/NBNS anomalies in Suricata logs
2. Identify authentication failures followed by success
3. Isolate attacker host

**Splunk Detection:**
```spl
index=syslog sourcetype=suricata | search "SMB" OR "NTLM"
index=linux | search LLMNR OR NetBIOS
```

**Evidence to Collect:**
- Captured NTLM hashes
- SMB logs
- Timeline of authentication events

**Playbook Actions:**
- Immediate network isolation
- Credential resets for affected accounts
- GPO change to disable LLMNR/NetBIOS

---

### Scenario C: Web Shell Upload → Database Exfiltration

**Attacker Steps:**
1. Exploit file upload vulnerability in DVWA
2. Upload PHP/Python web shell
3. Execute database queries and exfiltrate via HTTP POST to Kali VM

**Defender Steps:**
1. Detect unusual POST endpoints in web logs
2. Identify database query spikes
3. Detect outbound traffic to attacker IP (10.10.30.10)

**Splunk Detection:**
```spl
index=web_access uri="*upload*" OR uri="*shell*"
index=linux source="/var/log/mysql/*" | stats count by query
index=syslog dest_ip="10.10.30.*" | table _time, src_ip, dest_ip, bytes
```

**Evidence to Collect:**
- Webroot file modification times
- Database query logs
- PCAP of exfiltration traffic
- Web shell file hash

**Playbook Actions:**
- Take webserver offline
- Remove web shell
- Restore from clean snapshot
- Update input validation
- Check for lateral movement

</details>

<details>
<summary><b>Attack Report Template</b></summary>

Standardized format for documenting each attack execution:

- **Title & ID** (e.g., 2025-10-26_PHISH_01)
- **Objective** — Attack goal
- **Scope** — VMs, VLANs, IPs involved
- **Tools Used** — Versions and configurations
- **Timeline** — Timestamped actions (start, key events, end)
- **Attack Narrative** — Step-by-step execution
- **Outcome** — Success/failure + data obtained
- **Detectability** — Splunk alerts triggered, logs showing activity
- **Impact Assessment** — Data accessed, hypothetical real-world impact
- **Containment & Remediation** — Steps performed
- **Artifacts Collected** — Logs, PCAPs, screenshots, snapshots
- **Lessons Learned** — Technical fixes and policy recommendations
- **Playbook Mapping** — Applicable playbooks and team roles

</details>

<details>
<summary><b>Incident Response Playbook Template</b></summary>

### Playbook Header
- **Playbook Name**
- **Trigger Condition** (Splunk alert name + threshold)
- **Severity Level** (Low/Medium/High/Critical)

### Team Roles
| Role | Responsibilities |
|------|------------------|
| **Incident Commander (IC)** | Overall decisions, leadership communication |
| **SOC Analyst** | Triage alert, initial containment, timeline creation |
| **Incident Responder** | Image systems, gather artifacts, determine scope |
| **Network Admin** | Apply firewall blocks, isolate VLAN/host, collect PCAP |
| **System Admin** | Patch/rollback services, restore from snapshot |
| **HR** | User notifications and training coordination |
| **Legal/Privacy** | Assess data breach obligations |

### Response Checklist

**1. Triage (SOC Analyst)**
- Validate alert and gather context (src/dest IPs, timestamps)
- Execute predefined Splunk searches (2-3 queries)
- Escalate to IC if confirmed incident

**2. Contain (Network Admin + IC)**
- Block attacker IP in pfSense alias
- Isolate affected VM (detach VLAN or shutdown)
- Take forensic snapshot (disk + memory if possible)

**3. Eradicate (IR + SysAdmin)**
- Remove malware/web shell
- Patch vulnerabilities or re-image if necessary
- Reset compromised credentials

**4. Recover (SysAdmin)**
- Rebuild from clean snapshot
- Test service functionality
- Restore network connectivity after validation

**5. Notify (IC + HR + Legal)**
- Internal stakeholder notification
- Determine if external notification required

**6. Lessons & Hardening (IC + All)**
- Update IDS signatures
- Adjust Splunk alert thresholds
- Apply GPOs (e.g., disable LLMNR)
- Document lessons learned

**7. Closure (IC)**
- Complete final incident report
- Update playbook based on findings
- Schedule post-mortem meeting

### Data to Capture
- Full host snapshots (disk + memory if possible)
- PCAP of relevant network segments
- Splunk saved searches and exported results
- File hashes and list of changed files
- Timeline of events
- Screenshots and command outputs

</details>

---

## Summary

**Network Infrastructure:** 4 VMs across 3 VLANs with pfSense routing/firewalling, Splunk SIEM + Suricata IDS, vulnerable DVWA web application, and Kali attack platform.

**Attack Execution:** 10 planned attack scenarios simulating common threat vectors with comprehensive documentation.

**Incident Response:** 3 end-to-end scenarios exercising detection, containment, eradication, and recovery procedures with defined team roles and standardized playbooks.
