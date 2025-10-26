

# Stage 1 — Information-gathering (stealthy recon)

Goal: collect useful intel for the next stage while minimizing noisy signatures. will run these against only my isolated lab networks.

* Passive DNS / WHOIS / banner collection

* ARP / LLMNR / NetBIOS discovery

* Service/version fingerprinting (low-and-slow)

* Credential-harvesting probes (quiet SMB/LDAP queries)

* Web reconnaissance and spidering (throttled)

* Low-volume SQL injection probing

* Email reconnaissance (phish crafting research)


# Stage 2 — Full-scale attack list (≈10 attacks)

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

# Stage 3 — “Chess with myself” — play both attacker and defender (3 scenarios)

These are controlled end-to-end exercises where I will act as attacker and defender. For each: steps for attacker role, steps for defender role, Splunk detection, evidence to collect, and what the playbook should test.

## **Scenario A — Phishing → credential capture → lateral movement**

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

## **Scenario B — SMB LLMNR poisoning → captured creds → admin access**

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

## **Scenario C — Web shell + data exfil → simulate attacker stealing DB**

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









<!-- DRAFT - first set of pen-testing- information gathering stage. perform attacks that will go unoticed but will gather informaytion for the next stage. basic stuff like sql injection
- next, actual attacks. probably around 10 different types of full scale attempts. trying to gain stuff an attacker wants, like access to a database with personal information, or attempting to gain admin controls
- last- chess with myself. a couple of attacks, maybe 3? where I play both sides of the field, my network, and the attacker. one of these attacks will be a phishing email, which i, as the network user will click on in order to see how it plays out, what i may need to do afterwards in remediation, seeing if splunk will know what happened, ect.

then, i need to write reports. i will write a report on each attack from the network side, describing what happened and if the attack succeded, what damage was done. perhaps? and then the most important part, playbooks, where i use my design for my "organization" to determine which of the employees, cyber team, hR and others must do in case of a future attack of the type.
