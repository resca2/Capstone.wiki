e





'''# 1. pfSense-GW

Purpose:
Core gateway, firewall, NAT, VLAN routing, and traffic segmentation.

VLAN/IPs:

VLAN10 – 10.10.10.1

VLAN20 – 10.10.20.1

VLAN30 – 10.10.30.1

VLAN40 – 10.10.40.1

VLAN50 – 10.10.50.1

Specs:

2 vCPU | 4 GB RAM | 16 GB disk

# 2. Admin-Linux (Proxmox Admin + Linux Admin)

Purpose:

Manages Proxmox

General Linux admin tasks

Scripting, troubleshooting

Optional Splunk Forwarder

VLAN/IP:

VLAN10 – 10.10.10.20

Specs:

2 vCPU | 4 GB RAM | 40 GB disk

# 3. Win-DC (Domain Controller)

Purpose:

Active Directory Domain Services

DNS

Optional DHCP

Critical target for escalation and detection

VLAN/IP:

VLAN20 – 10.10.20.10

Specs:

2 vCPU | 8 GB RAM | 60 GB disk

# 4. Win-Admin

Purpose:

Domain admin workstation

GPO management

Sysmon + Splunk UF

Privileged workstation for detection mapping

VLAN/IP:

VLAN20 – 10.10.20.11

Specs:

2 vCPU | 4 GB RAM | 50 GB disk

# 5. Win-Client-1

Purpose:

First corporate user endpoint

Phishing target

Malware delivery + lateral movement source

VLAN/IP:

VLAN20 – 10.10.20.21

Specs:

2 vCPU | 4 GB RAM | 40 GB disk

# 6. Win-Client-2

Purpose:

Second corporate user endpoint

RDP brute-force testing

Lateral movement variation

Especially useful for multi-host persistence and detection

VLAN/IP:

VLAN20 – 10.10.20.22

Specs:

2 vCPU | 4 GB RAM | 40 GB disk

# 7. Splunk+IDS (Combined Splunk Indexer + Suricata/Zeek Sensor)

Purpose:

Splunk Indexer + Search Head

Network IDS (Suricata/Zeek)

Collects logs: Windows, Linux, pfSense, DMZ

Hosts packet captures + alert generation

VLAN/IP:

VLAN40 – 10.10.40.10

Specs:

6 vCPU | 16 GB RAM | 200 GB disk (SSD recommended)
(This is your heavyweight VM — IDS + SPLUNK = resource intensive)

# 8. DMZ-App (Web + DB + Mail All-in-One)

Purpose:
Consolidated DMZ server running:

Vulnerable Web App (DVWA/Mutillidae/Custom)

MySQL/MariaDB/PG database backend

Internal mail server (Postfix/Dovecot) — for phishing workflows

Sends logs to Splunk

VLAN/IP:

VLAN30 – 10.10.30.10

Specs:

3 vCPU | 6 GB RAM | 100 GB disk

# 9. Attacker (Kali + Tooling)

Purpose:

Primary attacker system

Includes Hashcat (CPU), Responder, BloodHound, Burp, C2 staging, etc.

Used for exploitation, enumeration, and privilege escalation

VLAN/IP:

VLAN50 – 10.10.50.10

Specs:

3 vCPU | 6 GB RAM | 100 GB disk