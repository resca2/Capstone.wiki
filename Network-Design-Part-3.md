After advice from my professor, I realized my initial network goal is too ambitious for me if I am working solo. I will instead begin with 4 VMs as listed below, and may add more during the implementation of the project.

# 1. pfSense-GW

Purpose:
Core gateway, firewall, NAT, VLAN routing, and traffic segmentation.

VLAN/IPs:

VLAN10 – 10.10.10.1

VLAN20 – 10.10.20.1

VLAN30 – 10.10.30.1

Specs:

2 vCPU | 4 GB RAM | 16 GB disk


# 2. Splunk+IDS (Combined Splunk Indexer + Suricata/Zeek Sensor)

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

# 3. DMZ-App (Web + DB + Mail All-in-One)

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

# 4. Attacker (Kali + Tooling)

Purpose:

Primary attacker system

Includes Hashcat (CPU), Responder, BloodHound, Burp, C2 staging, etc.

Used for exploitation, enumeration, and privilege escalation

VLAN/IP:

VLAN50 – 10.10.50.10

Specs:

3 vCPU | 6 GB RAM | 100 GB disk