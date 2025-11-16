# NETWORK SETUP
------
## VLANS
------
1) High-level topology (goal)

Create an isolated virtual lab with functional separation:

Management network — Proxmox/web GUI & administration (only accessible to me)

Internal/CORP network — Windows domain clients & admin VM (simulates organization)

DMZ — public-facing services (web server, simulated mail)

Test/Attacker network — pen-test tools and attacker VMs (isolated but able to reach targets as allowed)

Logging/SOC network — Splunk indexer/search head and forwarder endpoints

Firewall (pfSense) sits at the edge routing/VLAN/Internet-simulated access and enforcing inter-VLAN rules.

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
Core gateway, firewall, NAT, VLAN routing, and traffic segmentation.

VLAN/IPs:

VLAN10 – 10.10.10.1

VLAN20 – 10.10.20.1

VLAN30 – 10.10.30.1

VLAN40 – 10.10.40.1

VLAN50 – 10.10.50.1

Specs:

2 vCPU | 4 GB RAM | 16 GB disk

### 2. Admin-Linux (Proxmox Admin + Linux Admin)

Purpose:

Manages Proxmox

General Linux admin tasks

Scripting, troubleshooting

Optional Splunk Forwarder

VLAN/IP:

VLAN10 – 10.10.10.20

Specs:

2 vCPU | 4 GB RAM | 40 GB disk

### 3. Win-DC (Domain Controller)

Purpose:

Active Directory Domain Services

DNS

Optional DHCP

Critical target for escalation and detection

VLAN/IP:

VLAN20 – 10.10.20.10

Specs:

2 vCPU | 8 GB RAM | 60 GB disk

### 4. Win-Admin

Purpose:

Domain admin workstation

GPO management

Sysmon + Splunk UF

Privileged workstation for detection mapping

VLAN/IP:

VLAN20 – 10.10.20.11

Specs:

2 vCPU | 4 GB RAM | 50 GB disk

### 5. Win-Client-1

Purpose:

First corporate user endpoint

Phishing target

Malware delivery + lateral movement source

VLAN/IP:

VLAN20 – 10.10.20.21

Specs:

2 vCPU | 4 GB RAM | 40 GB disk

### 6. Win-Client-2

Purpose:

Second corporate user endpoint

RDP brute-force testing

Lateral movement variation

Especially useful for multi-host persistence and detection

VLAN/IP:

VLAN20 – 10.10.20.22

Specs:

2 vCPU | 4 GB RAM | 40 GB disk

### 7. Splunk+IDS (Combined Splunk Indexer + Suricata/Zeek Sensor)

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

### 8. DMZ-App (Web + DB + Mail All-in-One)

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

### 9. Attacker (Kali + Tooling)

Purpose:

Primary attacker system

Includes Hashcat (CPU), Responder, BloodHound, Burp, C2 staging, etc.

Used for exploitation, enumeration, and privilege escalation

VLAN/IP:

VLAN50 – 10.10.50.10

Specs:

3 vCPU | 6 GB RAM | 100 GB disk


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

This keeps your logs organized.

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
