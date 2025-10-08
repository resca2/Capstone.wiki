# Draft of Methods and Experiments
----
Experimental Environment
----
Windows and Linux virtual boxes will be used. A network will be designed and implemented on ProxMox. Network design will be provided in Methodology.


Software
----
Proxmox will be used for the virtual environmnent. Pfsense will be setup on a virtual box as a network firewall. Splunk will be used as a security platform to detect malicious traffic and the test hacks. EthHacking tools used for Pen-Testing will be determined in Methodology.

Network Setup
---
Will require:
* Firewall
* Administrative VM
* Two or more windows computer VMs
* Proper networking implementation

Pen-Testing
-----
Will include several different types of eth-hacking software on different parts of the network, such as network and vuln scanning, password cracking, phishing.

Reports and Playbook Creation
----
After each attempt, an attack report with findings and analysis of Splunk logs will be created. A playbook will be created for each attack in order to determine protocol and how to defend against it. To create these playbooks/attack reports, I may have to create an imaginary network of people, such as SOC team member and administration, in order to determine how a group or organization should respond to an attack.
