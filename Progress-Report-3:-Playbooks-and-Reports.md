# Attack report template (short, repeatable)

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

# Playbook template (operational, who does what)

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

## Data to capture during incident

* **Full host snapshots (disk + memory if possible)**

* **PCAP of relevant network segments (pfSense or tap)**

* **Splunk saved searches results and time windows exported**

* **Hashes and list of changed files**