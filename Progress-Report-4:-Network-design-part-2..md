## Full VM design (15 VMs)
# 1) pfSense-GW

Role: Gateway / firewall / inter-VLAN router / NAT / syslog forwarder

OS: pfSense (FreeBSD)

VLANs / IPs: VLAN10 (Mgmt) 10.10.10.1; VLAN20 10.10.20.1; VLAN30 10.10.30.1; VLAN40 10.10.40.1; VLAN50 10.10.50.1

vCPU / RAM / Disk: 2 vCPU, 4 GB RAM, 16 GB disk

Key services: firewall rules, DHCP (optional per VLAN), NAT, port forwards for DMZ, remote syslog to Splunk if not using UF

Notes: attach to VLAN-aware bridge; enable packet capture when testing; use aliases to block attacker IPs

# 2) Proxmox-Admin

Role: Administrative workstation for managing Proxmox and central admin tasks

OS: Linux (Ubuntu Server or Desktop) or Windows (your preference)

VLAN / IP: VLAN10 (Mgmt) 10.10.10.10

vCPU / RAM / Disk: 2 vCPU, 4 GB RAM, 40 GB disk

Key services: RDP/SSH to VMs, backup storage mount, optional Splunk UF for admin logs

Notes: restrict access to this VM via pfSense rules

# 3) Win-DC (Domain Controller)

Role: Active Directory Domain Controller + DNS + DHCP (if chosen)

OS: Windows Server (2022 or 2019)

VLAN / IP: VLAN20 (Corp) 10.10.20.10

vCPU / RAM / Disk: 2 vCPU, 6–8 GB RAM, 60 GB disk

Key services: AD, DNS, (optional) DHCP, Group Policy management

Notes: snapshot before pen-tests; this is central to many attacks and remediation steps

# 4) Win-Admin (Administrator workstation)

Role: Admin workstation for domain admin tasks (simulate IT user)

OS: Windows 10/11

VLAN / IP: VLAN20 10.10.20.11

vCPU / RAM / Disk: 2 vCPU, 4 GB RAM, 50 GB disk

Key services: domain-joined, management tools, Splunk UF

Notes: install Splunk Universal Forwarder (UF) and Windows Sysmon for rich logging

# 5) Win-Client-1 (User workstation)

Role: Standard user workstation (target for phishing/social engineering)

OS: Windows 10/11

VLAN / IP: VLAN20 10.10.20.21

vCPU / RAM / Disk: 1–2 vCPU, 4 GB RAM, 40 GB disk

Key services: domain-joined user, Splunk UF

Notes: use for phishing click-through and lateral movement tests

# 6) Win-Client-2 (User workstation)

Role: Additional user workstation (diversify targets)

OS: Windows 10/11

VLAN / IP: VLAN20 10.10.20.22

vCPU / RAM / Disk: 1–2 vCPU, 4 GB RAM, 40 GB disk

Key services: Splunk UF; used for RDP brute-force simulations

# 7) Linux-Admin

Role: Linux admin host (management & Splunk forwarder for Linux logs)

OS: Ubuntu Server (LTS)

VLAN / IP: VLAN10 (Mgmt) 10.10.10.20 and optionally VLAN40 (SOC) 10.10.40.20 (dual-NIC or secondary IP)

vCPU / RAM / Disk: 2 vCPU, 4 GB RAM, 40 GB disk

Key services: SSH, admin tools, Splunk UF, ability to reach other VLANs for management

Notes: dual-homed if you want management and SOC reachability separated

# 8) Splunk-Indexer

Role: Splunk indexer + search head (single-instance lab)

OS: Ubuntu Server (LTS) or CentOS

VLAN / IP: VLAN40 (SOC/Logging) 10.10.40.10

vCPU / RAM / Disk: 4 vCPU, 8–12 GB RAM, 100+ GB disk (SSD if possible)

Key services: Splunk Enterprise (indexer + search), web UI, alerting

Notes: configure indexes (winevt, syslog, pfSense, ids, web); install heavy forwarder if needed for aggregation

# 9) Splunk-Forwarder-Linux (optional aggregator)

Role: Consolidated syslog receiver / heavy forwarder (optional)

OS: Ubuntu Server

VLAN / IP: VLAN40 10.10.40.11

vCPU / RAM / Disk: 2 vCPU, 4 GB RAM, 40 GB disk

Key services: syslog-ng/rsyslog -> Splunk UF -> Splunk Indexer

Notes: use if you want to forward pfSense logs or IDS logs centrally before indexing

# 10) DMZ-Web (Vulnerable web app)

Role: DMZ web server hosting intentionally vulnerable app (DVWA or custom)

OS: Linux (Ubuntu) or Windows (IIS) depending on app

VLAN / IP: VLAN30 (DMZ) 10.10.30.10

vCPU / RAM / Disk: 2 vCPU, 4 GB RAM, 40–60 GB disk

Key services: Apache/Nginx or IIS, web app (DVWA/DamnVulnerableWebApp), MySQL backend (or separate DB host)

Notes: enable web access logging to Splunk; snapshot before upload/exploit tests

# 11) DMZ-DB (Database server for web app)

Role: Database holding mock PII for exfil tests

OS: Linux (Ubuntu) with MySQL/MariaDB or PostgreSQL

VLAN / IP: VLAN30 10.10.30.11

vCPU / RAM / Disk: 2 vCPU, 4 GB RAM, 60 GB disk

Key services: MySQL/MariaDB, remote connection only from DMZ Web

Notes: create users table with synthetic PII; log DB queries into Splunk if possible

# 12) DMZ-Mail (Mail server for phishing exercises)

Role: SMTP server for internal phishing simulation / mail flow testing

OS: Linux (Ubuntu) with Postfix/Dovecot or a Windows Exchange test instance

VLAN / IP: VLAN30 10.10.30.12

vCPU / RAM / Disk: 1–2 vCPU, 2–4 GB RAM, 30 GB disk

Key services: SMTP/IMAP, webmail (optional), mail logs forwarded to Splunk

Notes: limit mail domain to lab; use for sending simulated phishing messages

# 13) Attacker-Kali

Role: Primary attacker VM with pentest tools (Kali Linux)

OS: Kali Linux

VLAN / IP: VLAN50 (Attacker) 10.10.50.10

vCPU / RAM / Disk: 2 vCPU, 4–6 GB RAM, 40 GB disk

Key services: nmap, Metasploit, Responder, sqlmap, Burp Suite, hashcat

Notes: strict egress controls via pfSense; snapshot before each major test

# 14) Attacker-Tools (specialized)

Role: Dedicated tool VM for specific attacks (e.g., Hashcat / Responder / Beacon staging)

OS: Kali or Ubuntu

VLAN / IP: VLAN50 10.10.50.11

vCPU / RAM / Disk: 2–4 vCPU (if using Hashcat), 4–8 GB RAM, 100+ GB disk if cracking

Key services: Responder, Hashcat (GPU optional if hardware allows), C2 staging (simulated), web listener for exfil

Notes: use for long-running or resource-heavy tasks so you can snapshot attacker state independently

# 15) IDS-Sensor (SecurityOnion or Suricata)

Role: Network IDS/PCAP collector; optional feed to Splunk

OS: SecurityOnion (or Ubuntu with Suricata + Bro/Zeek)

VLAN / IP: connected to a monitoring/span interface; give it VLAN40 address 10.10.40.20 (or a mirrored port)

vCPU / RAM / Disk: 2 vCPU, 4–8 GB RAM, 80+ GB disk (pcap storage)

Key services: Suricata/Zeek, ELK or forwarder to Splunk

Notes: set up SPAN or replicate pfSense traffic to this VM; forward alerts to Splunk index=ids

## Additional design notes & conventions

VLAN mapping reminder:

VLAN10 = Management (10.10.10.0/24)

VLAN20 = Corp/Internal (10.10.20.0/24)

VLAN30 = DMZ (10.10.30.0/24)

VLAN40 = SOC/Logging (10.10.40.0/24)

VLAN50 = Attacker (10.10.50.0/24)

Splunk Forwarder plan: Install Splunk Universal Forwarder on all Windows hosts (Win-DC, Win-Admin, Win-Client-*) and on Linux hosts (Linux-Admin, DMZ-Web, DMZ-DB) to forward event logs, syslog, and application logs to Splunk-Indexer (10.10.40.10).

Snapshots & backups: Snapshot every target VM (especially Win-DC, DMZ-Web, DMZ-DB, and attacker VMs) before each test run. Keep a immutable “golden image” copy for fast rebuild.

Logging sources to Splunk:

Windows Event logs (Security, System, Application, PowerShell) → index=winevt

pfSense logs (firewall, DHCP) → index=pfSense or syslog via UF

Web access logs → index=web_access

DB logs (query/audit) → index=database

IDS alerts → index=ids

Resource sizing caveat: adjust CPU/RAM/disk according to your physical Proxmox host capacity. If resources are limited, combine Splunk indexer + forwarder on a single VM but increase disk and RAM.



Implementation Checklist:
1.Create VLAN-aware bridge vmbr0 on Proxmox (or create eth0.X subinterfaces).

2.Deploy pfSense-GW and assign VLAN interfaces; confirm web GUI reachable on 10.10.10.1.

3.Create and snapshot Win-DC, join domain, set DNS.

4.Deploy Splunk-Indexer and configure admin account; create indexes.

5.Deploy DMZ-Web + DMZ-DB and ensure web <-> DB connectivity. Seed DB with synthetic PII.

6.Deploy Attacker-Kali and Attacker-Tools; restrict internet egress.

7.Install Splunk UF on Windows/Linux hosts and verify data in Splunk.

8.Deploy IDS-Sensor and configure it to receive mirrored traffic; verify alerts show up in Splunk.

9.Snapshot all targets before first test.