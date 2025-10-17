Note: I am wondering if this should be simulated in a CISCO program or in proxmox.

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