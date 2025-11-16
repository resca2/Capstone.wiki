## VIRTUAL NETWORK BUILD DOCUMENTATION
------

### 1. Proxmox & VLAN Configuration

Create VLAN-aware Linux bridge vmbr0 in Proxmox.

Add VLANs: 10 (Mgmt), 20 (Corp), 30 (DMZ), 40 (SOC), 50 (Attacker).

Ensure the physical NIC trunk port is VLAN-tagged for all VLANs.

Verify that VMs can be assigned VLAN tags through hardware → network settings.

### 2. Deploy pfSense Gateway

Create new VM → attach WAN (vmbr0) and LAN trunk (vmbr0, VLAN aware).

Install pfSense with default settings.

Create VLAN interfaces: 10, 20, 30, 40, 50.

Assign interfaces to subnets (e.g., 10.10.10.1, 10.10.20.1).

Set DHCP optionally per VLAN (Corp only is recommended).

Configure NAT → automatic outbound.

Allow internal VLAN-to-VLAN rules as needed.

Confirm you can reach pfSense from VLAN10.

### 3. Build Admin-Linux (Management VM)

Install Ubuntu Server.

Assign static IP: 10.10.10.20 (VLAN10).

Install SSH and basic tools (curl, net-tools).

Use this VM to manage Proxmox, pfSense, and Splunk if needed.

### 4. Build Windows Domain Controller (Win-DC)

Create Windows Server VM in VLAN20.

Assign static IP: 10.10.20.10, DNS points to self.

Install AD DS + DNS roles.

Promote to Domain Controller and create domain.

Snapshot after installation.

### 5. Build Win-Admin Workstation

Create Windows 10/11 VM in VLAN20.

Assign static IP or DHCP reservation (10.10.20.11).

Join domain.

Install management tools (RSAT).

Install Sysmon + Splunk UF.

### 6. Build Windows Client 1 & 2

Create two Windows 10/11 VMs in VLAN20.

Assign 10.10.20.21 and 10.10.20.22.

Join domain.

Install Sysmon + Splunk UF.

Create unique test user accounts for each.

### 7. Build Splunk + IDS Server

Install Ubuntu Server using VLAN40 → IP 10.10.40.10.

Install Splunk Enterprise and start service.

Create indexes: winevt, linux, pfSense, web_access, ids.

Install Suricata or Zeek and configure NIC for monitoring.

Enable Splunk data receiver on port 9997.

Snapshot after successful configuration.

### 8. Build DMZ-App Server (Web + DB + Mail)

Install Ubuntu Server in VLAN30 → IP 10.10.30.10.

Install Apache/Nginx and deploy DVWA or other vulnerable web app.

Install MySQL/MariaDB and create database + user table.

Install Postfix/Dovecot for internal mail testing.

Configure app to log to /var/log/ and forward logs via UF to Splunk.

Snapshot final DMZ configuration.

### 9. Build Attacker VM (Kali Linux)

Install Kali Linux in VLAN50 → IP 10.10.50.10.

Update tools: nmap, metasploit, responder, bloodhound, burp.

Add SecLists and exploitation utilities.

Configure pfSense rules to strictly limit attacker egress.

Take attack-ready snapshot.

### 10. Optional Helper VM

Install tiny Ubuntu instance (VLAN40).

Use for scripting, testing, or lightweight syslog relay.

Keep minimal resources; snapshot if used.

### 11. Configure Splunk Forwarders

Install Splunk UF on all Windows/Linux machines.

Point forwarder to indexer: 10.10.40.10:9997.

Enable Windows event collection (Security, Sysmon, PowerShell).

Enable syslog + app logs on Linux and DMZ servers.

Verify data ingestion in Splunk.

### 12. Final Testing

Ping between VLANs (where allowed).

Test domain join and login from both Windows clients.

Load DVWA in browser from Corp network to DMZ.

Ensure IDS logs and pfSense logs appear in Splunk.

Validate attacker reachability from VLAN50.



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
