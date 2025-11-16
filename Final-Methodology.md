# PART 1: NETWORK SETUP
------
## VLANS
------
1) High-level topology (goal)

* Create an isolated virtual lab with functional separation:

* Management network — Proxmox/web GUI & administration (only accessible to me)

* Internal/CORP network — Windows domain clients & admin VM (simulates organization)

* DMZ — public-facing services (web server, simulated mail)

* Test/Attacker network — pen-test tools and attacker VMs (isolated but able to reach targets as allowed)

* Logging/SOC network — Splunk indexer/search head and forwarder endpoints

* Firewall (pfSense) sits at the edge routing/VLAN/Internet-simulated access and enforcing inter-VLAN rules.

ASCII topology (simplified):

            [Internet simulated]
                    |
                pfSense WAN (vmbr-int)
                    |
                pfSense LAN (vmbr0)   <--- Proxmox host mgmt connected
                 /    |     \
        VLAN 10 /  VLAN20 \ VLAN30 ...
      mgmt (vmbr-mgmt)  corp (vmbr-corp)  dmz (vmbr-dmz)
           |               |               |
    Proxmox GUI &        Win Server &     Web VM
    Admin VMs            Workstations
                         Splunk (on separate VLAN)
    Attacker VLAN (vmbr-attacker) isolated w/ controlled rules

2) VLAN & IP plan

Use RFC1918 subnets; keep small ranges for the lab.

* VLAN 10 — Management (Proxmox host + admin VMs)

* VLAN ID: 10

* Net: 10.10.10.0/24

* Gateway (pfSense): 10.10.10.1

VLAN 20 — Corp / Internal (Windows domain)

* VLAN ID: 20

* Net: 10.10.20.0/24

* Gateway: 10.10.20.1

VLAN 30 — DMZ (public services)

* VLAN ID: 30

* Net: 10.10.30.0/24

* Gateway: 10.10.30.1

VLAN 40 — SOC / Logging (Splunk)

* VLAN ID: 40

* Net: 10.10.40.0/24

* Gateway: 10.10.40.1

VLAN 50 — Attacker / Test network

* VLAN ID: 50

* Net: 10.10.50.0/24

* Gateway: 10.10.50.1 (pfSense may be present or I can create direct routing rules)

DNS: Use the internal Windows Server (AD) in VLAN20 (e.g., 10.10.20.10) for corp clients. Public Internet resolution can be forwarded by pfSense.

## VIRTUAL MACHINES (10 Proxmox Vms)
------
### 1. pfSense-GW

Purpose:
* Core gateway, firewall, NAT, VLAN routing, and traffic segmentation.

VLAN/IPs:

* VLAN10 – 10.10.10.1

* VLAN20 – 10.10.20.1

* VLAN30 – 10.10.30.1

* VLAN40 – 10.10.40.1

* VLAN50 – 10.10.50.1

Specs:

* 2 vCPU | 4 GB RAM | 16 GB disk

### 2. Admin-Linux (Proxmox Admin + Linux Admin)

Purpose:

* Manages Proxmox

* General Linux admin tasks

* Scripting, troubleshooting

* Optional Splunk Forwarder

VLAN/IP:

* VLAN10 – 10.10.10.20

Specs:

* 2 vCPU | 4 GB RAM | 40 GB disk

### 3. Win-DC (Domain Controller)

Purpose:

* Active Directory Domain Services

* DNS

* Optional DHCP

* Critical target for escalation and detection

VLAN/IP:

* VLAN20 – 10.10.20.10

Specs:

* 2 vCPU | 8 GB RAM | 60 GB disk

### 4. Win-Admin

Purpose:

* Domain admin workstation

* GPO management

* Sysmon + Splunk UF

* Privileged workstation for detection mapping

VLAN/IP:

* VLAN20 – 10.10.20.11

Specs:

* 2 vCPU | 4 GB RAM | 50 GB disk

### 5. Win-Client-1

Purpose:

* First corporate user endpoint

* Phishing target

* Malware delivery + lateral movement source

VLAN/IP:

* VLAN20 – 10.10.20.21

Specs:

* 2 vCPU | 4 GB RAM | 40 GB disk

### 6. Win-Client-2

Purpose:

* Second corporate user endpoint

* RDP brute-force testing

* Lateral movement variation

* Especially useful for multi-host persistence and detection

VLAN/IP:

* VLAN20 – 10.10.20.22

Specs:

* 2 vCPU | 4 GB RAM | 40 GB disk

### 7. Splunk+IDS (Combined Splunk Indexer + Suricata/Zeek Sensor)

Purpose:

* Splunk Indexer + Search Head

* Network IDS (Suricata/Zeek)

* Collects logs: Windows, Linux, pfSense, DMZ

* Hosts packet captures + alert generation

VLAN/IP:

* VLAN40 – 10.10.40.10

Specs:

* 6 vCPU | 16 GB RAM | 200 GB disk (SSD recommended)
(This is my heavyweight VM — IDS + SPLUNK = resource intensive)

### 8. DMZ-App (Web + DB + Mail All-in-One)

Purpose:
* Consolidated DMZ server running:

* Vulnerable Web App (DVWA/Mutillidae/Custom)

* MySQL/MariaDB/PG database backend

* Internal mail server (Postfix/Dovecot) — for phishing workflows

* Sends logs to Splunk

VLAN/IP:

* VLAN30 – 10.10.30.10

Specs:

* 3 vCPU | 6 GB RAM | 100 GB disk

### 9. Attacker (Kali + Tooling)

Purpose:

* Primary attacker system

* Includes Hashcat (CPU), Responder, BloodHound, Burp, C2 staging, etc.

* Used for exploitation, enumeration, and privilege escalation

VLAN/IP:

* VLAN50 – 10.10.50.10

Specs:

* 3 vCPU | 6 GB RAM | 100 GB disk

## VIRTUAL NETWORK BUILD DOCUMENTATION
------

### 1. Proxmox & VLAN Configuration

* Create VLAN-aware Linux bridge vmbr0 in Proxmox.

* Add VLANs: 10 (Mgmt), 20 (Corp), 30 (DMZ), 40 (SOC), 50 (Attacker).

* Ensure the physical NIC trunk port is VLAN-tagged for all VLANs.

* Verify that VMs can be assigned VLAN tags through hardware → network settings.

### 2. Deploy pfSense Gateway

* Create new VM → attach WAN (vmbr0) and LAN trunk (vmbr0, VLAN aware).

* Install pfSense with default settings.

* Create VLAN interfaces: 10, 20, 30, 40, 50.

* Assign interfaces to subnets (e.g., 10.10.10.1, 10.10.20.1).

* Set DHCP optionally per VLAN (Corp only is recommended).

* Configure NAT → automatic outbound.

* Allow internal VLAN-to-VLAN rules as needed.

* Confirm I can reach pfSense from VLAN10.

### 3. Build Admin-Linux (Management VM)

* Install Ubuntu Server.

* Assign static IP: 10.10.10.20 (VLAN10).

* Install SSH and basic tools (curl, net-tools).

* Use this VM to manage Proxmox, pfSense, and Splunk if needed.

### 4. Build Windows Domain Controller (Win-DC)

* Create Windows Server VM in VLAN20.

* Assign static IP: 10.10.20.10, DNS points to self.

* Install AD DS + DNS roles.

* Promote to Domain Controller and create domain.

* Snapshot after installation.

### 5. Build Win-Admin Workstation

* Create Windows 10/11 VM in VLAN20.

* Assign static IP or DHCP reservation (10.10.20.11).

* Join domain.

* Install management tools (RSAT).

* Install Sysmon + Splunk UF.

### 6. Build Windows Client 1 & 2

* Create two Windows 10/11 VMs in VLAN20.

* Assign 10.10.20.21 and 10.10.20.22.

* Join domain.

* Install Sysmon + Splunk UF.

* Create unique test user accounts for each.

### 7. Build Splunk + IDS Server

* Install Ubuntu Server using VLAN40 → IP 10.10.40.10.

* Install Splunk Enterprise and start service.

* Create indexes: winevt, linux, pfSense, web_access, ids.

* Install Suricata or Zeek and configure NIC for monitoring.

* Enable Splunk data receiver on port 9997.

* Snapshot after successful configuration.

### 8. Build DMZ-App Server (Web + DB + Mail)

* Install Ubuntu Server in VLAN30 → IP 10.10.30.10.

* Install Apache/Nginx and deploy DVWA or other vulnerable web app.

* Install MySQL/MariaDB and create database + user table.

* Install Postfix/Dovecot for internal mail testing.

* Configure app to log to /var/log/ and forward logs via UF to Splunk.

* Snapshot final DMZ configuration.

### 9. Build Attacker VM (Kali Linux)

* Install Kali Linux in VLAN50 → IP 10.10.50.10.

* Update tools: nmap, metasploit, responder, bloodhound, burp.

* Add SecLists and exploitation utilities.

* Configure pfSense rules to strictly limit attacker egress.

* Take attack-ready snapshot.

### 10. Optional Helper VM

* Install tiny Ubuntu instance (VLAN40).

* Use for scripting, testing, or lightweight syslog relay.

* Keep minimal resources; snapshot if used.

### 11. Configure Splunk Forwarders

* Install Splunk UF on all Windows/Linux machines.

* Point forwarder to indexer: 10.10.40.10:9997.

* Enable Windows event collection (Security, Sysmon, PowerShell).

* Enable syslog + app logs on Linux and DMZ servers.

* Verify data ingestion in Splunk.

### 12. Final Testing

* Ping between VLANs (where allowed).

* Test domain join and login from both Windows clients.

* Load DVWA in browser from Corp network to DMZ.

* Ensure IDS logs and pfSense logs appear in Splunk.

* Validate attacker reachability from VLAN50.



## SPLUNK SETUP
------

### 1. Deploy Splunk+IDS VM

Install Ubuntu Server.

Assign the IP 10.10.40.10 on VLAN40 (SOC network).

Install required updates.

### 2. Install Splunk Enterprise
wget -O splunk.deb https://download.splunk.com/products/splunk/releases/latest/linux/splunk.deb
sudo dpkg -i splunk.deb


Start Splunk:

sudo /opt/splunk/bin/splunk start --accept-license


Create admin credentials.

### 3. Create Required Indexes

Inside Splunk → Settings → Indexes → New Index

Create at minimum:

winevt

linux

pfSense

web_access

ids

This keeps my logs organized.

### 4. Open Splunk Listening Ports

Enable Splunk to receive Universal Forwarder logs:

/opt/splunk/bin/splunk enable listen 9997


Enable HTTP Event Collector (HEC) if needed:

Settings → Data Inputs → HTTP Event Collector → Enable.

### 5. Install Splunk UF on All Hosts

Install Universal Forwarder on:

Windows DC

Windows Admin host

Windows Client 1 & 2

Linux Admin

DMZ-App server

Windows UF:
Download MSI → Install → enter Splunk server address: 10.10.40.10:9997

Linux UF:

wget -O splunkforwarder.deb https://download.splunk.com/products/universalforwarder/releases/latest/linux/splunkforwarder.deb
sudo dpkg -i splunkforwarder.deb


Configure forwarding:

/opt/splunkforwarder/bin/splunk add forward-server 10.10.40.10:9997 -auth admin:password

### 6. Configure Inputs on Each Host

Windows clients and servers:
Enable:

Security

System

Application

PowerShell

Sysmon (if installed)

Linux hosts:
Send:

/var/log/syslog

Auth logs

Apache/Nginx logs (for DMZ-Web)

pfSense:
Send syslog to Splunk via port 514 → index=pfSense.

### 7. Verify Data in Splunk

Go to Search & Reporting and try:

index=* | stats count by host


Check that all hosts are reporting events.

### 8. Configure Alerts

Examples:

Excessive failed logins

New admin account creation

Web attacks (SQLi, XSS)

IDS alerts (Suricata)

Create alerts under:
Settings → Searches, Reports, Alerts → New Alert

## Summary

Deploy Splunk → Create indexes → Install UF → Forward logs → Verify data → Configure alerts.

# PART 2: PEN-TESTING AND PLAYBOOKS
------

## PEN-TESTING
----

### Stage 1 — Information-gathering (stealthy recon)

Goal: collect useful intel for the next stage while minimizing noisy signatures. will run these against only my isolated lab networks.

* Passive DNS / WHOIS / banner collection

* ARP / LLMNR / NetBIOS discovery

* Service/version fingerprinting (low-and-slow)

* Credential-harvesting probes (quiet SMB/LDAP queries)

* Web reconnaissance and spidering (throttled)

* Low-volume SQL injection probing

* Email reconnaissance (phish crafting research)


### Stage 2 — Full-scale attack list (≈10 attacks)

Each entry: goal, high-level approach (lab-safe), what success looks like, what Splunk/pfSense/host indicators to watch, and remediation ideas.

* SQL injection → exfiltrate database (PII)

* RDP brute-force → domain account compromise

* SMB / NTLM relay & LLMNR poisoning → credential capture

* Phishing email → credential harvest / link click

* Web shell upload → remote code execution & persistence

* Linux privilege escalation (SUID / misconfig)

* Kerberos attack (Pass-the-Hash / Pass-the-Ticket simulation)

* Malware drop + beacon (simulated callback)

* Data exfiltration via DNS or HTTP tunneling

* Web-app authorization flaw → admin takeover (IDOR / broken auth)

### Stage 3 — “Chess with myself” — play both attacker and defender (3 scenarios)

These are controlled end-to-end exercises where I will act as attacker and defender. For each: steps for attacker role, steps for defender role, Splunk detection, evidence to collect, and what the playbook should test.

**Scenario A — Phishing → credential capture → lateral movement**

Attacker steps:

* Craft believable internal email (sender spoofed as HR) with a link to lab web page requesting credentials.

* Host mock login page on DMZ web VM that logs submitted credentials.

* Send to one lab user account.

Defender steps (switch over to user):

* Receive email, click link and enter credentials (intentionally).

* SOC should detect web POST to /login, and host endpoint should show process creation.

Splunk to use:

* Email logs: identify message delivery (index=mail).

* Web: index=web_access uri="/phish_login" | table _time, src_ip, user_agent.

* Windows: index=winevt EventCode=4624 Account_Name="user" | table _time, ComputerName.

Evidence to capture: webserver access logs, captured credential file, host process logs, packet capture.

Playbook actions to test: credential reset, user notification from HR, forensic snapshot of host, blocking phishing domain at pfSense, update awareness training.

**Scenario B — SMB LLMNR poisoning → captured creds → admin access**

Attacker steps:

* Run Responder on attacker VM and announce names to capture NTLMv2.

* Attempt relay/authentication to a test share.

Defender steps:

* Observe LLMNR/NBNS anomalies in Splunk.

Contain: isolate attacker host, disable SMB on compromised host or change machine account credentials.

Splunk to use:

* index=syslog sourcetype=suricata | search "SMB" OR "NTLM".

* Windows event logs for authentication success after failure bursts.

Evidence: collected NTLM hashes, SMB logs, timeline of events.

Playbook: immediate network isolation, credential resets, GPO change to disable LLMNR/NetBIOS.

**Scenario C — Web shell + data exfil → simulate attacker stealing DB**

Attacker steps:

* Exploit web upload (lab vulnerable app) to place a shell script that can run queries.

* Use shell to run SELECT on a mock DB and exfiltrate small CSV via HTTP POST to attacker VM.

Defender steps:

Detect unusual POST endpoints and DB query spikes.

Contain: take webserver offline (snapshots), block attacker IP, run forensic capture.

Splunk to use:

* index=web_access uri="*upload*" OR uri="*shell*", and DB query logs indexed.

* Outbound traffic: index=syslog dest_ip=10.10.50.*.

Evidence: webroot file modification times, DB query logs, pcap of exfil traffic.

Playbook: remove shell, restore from snapshot, update web app validation, check for lateral movement.


## PLAYBOOKS
----

### Attack report template (short, repeatable)

Will use this template for each executed attack. Keep consistent format to compare runs.

* Title & ID (e.g., 2025-10-26_PHISH_01)

* Objective — what the attack aimed to accomplish.

* Scope — VMs, VLANs, IPs involved.

* Tools used — list versions (Kali tools, Responder, DVWA, etc.).

* Timeline — time-stamped actions (start, key events, end).

* Attack narrative — concise step-by-step of what attacker did.

* Outcome / Success criteria — succeeded/failed + what was gained (e.g., credentials of userX, web shell etc.).

* Detectability — which Splunk alerts triggered, which logs showed activity. Include specific searches that found the activity.

* Impact assessment — what data was accessed, hypothetical real-world impact.

* Containment & remediation performed — steps taken during test and after.

* Artifacts collected — logs, pcaps, screenshots, snapshots (file names & locations).

* Lessons learned & recommendations — technical fixes and policy/training needs.

* Playbook mapping — which playbook(s) apply and which team roles were exercised.

* Appendix — raw logs (if small), Splunk search used, screenshots.

### Playbook template (operational, who does what)

Short, actionable — map responsibilities and checklists. Use for each attack type (customize details). Will likely create a design for the organization using the network in order to determine which roles may act in each playbook.

Playbook header

* Playbook name

* Trigger condition (Splunk alert name + threshold)

* Severity level (low/med/high/critical)

Team roles

* Incident Commander (IC) — overall decisions, communicates with leadership

* SOC Analyst — triage alert, initial containment actions, start timeline

* Incident Responder / Forensics — image systems, gather artifacts, determine scope

* Network Admin — apply firewall blocks, isolate VLAN/host, collect pcap

* System Admin / App Owner — patch/rollback services, restore from snapshot

* HR — if user creds / phishing, coordinate user notifications and training

* Legal / Privacy — assess data breach obligations (if PII hypothetically exposed)

* PR / Management — external communications if required



Step-by-step checklist with potential organization roles

Triage (SOC Analyst)

* Validate alert, gather context (src/dest IPs, times).

* Search Splunk runs (include 2–3 searches predefined searches).

Contain (Network Admin + IC)

* Block attacker IP in pfSense alias.

* Isolate affected VM (detach VLAN or shutdown).

* Take forensic snapshot.

Eradicate (IR + SysAdmin)

* Remove malware/web shell, patch vulnerabilities, re-image if needed.

* Reset compromised credentials.

Recover (SysAdmin)

* Rebuild from clean snapshot, test service functionality, rejoin domain.

Notify (IC + HR + Legal)

* Internal notification list, decide if external required.

Lessons & Hardening (IC + All)

* Update IDS signatures, adjust Splunk searches and alert thresholds, apply GPOs (e.g., disable LLMNR).

Closure (IC)

* Final report, update playbook, schedule post-mortem.

### Data to capture during incident

* **Full host snapshots (disk + memory if possible)**

* **PCAP of relevant network segments (pfSense or tap)**

* **Splunk saved searches results and time windows exported**

* **Hashes and list of changed files**
