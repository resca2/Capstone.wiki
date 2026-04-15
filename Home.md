# Capstone Project — Methodology, Results, and Discussion
 
## Methodology
 
<details>
<summary><b>Lab Architecture (As Built)</b></summary>
The original methodology specified a three-VLAN segmented design (DMZ, monitoring, attacker). For time and resource reasons, the implemented lab was consolidated into a single flat 10.10.10.0/24 subnet routed through pfSense. All other functional separation between hosts was preserved.
 
| Host | IP | Role | OS |
|------|----|----|----|
| pfSense | 10.10.10.1 | Gateway, firewall, syslog target | pfSense 2.7.2-RELEASE |
| Kali | 10.10.10.2 | Attacker platform | Kali Linux |
| Splunk | 10.10.10.3 | SIEM, log aggregation | Windows |
| Web server | 10.10.10.4 | DVWA on XAMPP | Windows 10 Enterprise LTSC |
 
pfSense is dual-homed: WAN on vtnet0 (10.0.17.10/24) and LAN on vtnet1 (10.10.10.1/24). The DMZ application server was implemented on Windows + XAMPP rather than the originally planned Linux + Apache stack to better exercise Windows-specific detection telemetry (EventCode 4624/4625/4688) through Splunk.
 
</details>
<details>
<summary><b>Detection Pipeline</b></summary>
A Splunk Enterprise instance receives logs from three sources: the Splunk Universal Forwarder on the Windows web server (Security and Application channels, including EventCode 4688 process creation), pfSense syslog over UDP/514, and Apache access.log from the XAMPP install. Five custom indexes were created (winevt, linux, pfSense, web_access, ids).
 
Pre-attack baseline validation was performed via index=* | stats count by host, index, sourcetype to confirm end-to-end log delivery and to correct an early index/sourcetype mismatch before attack execution began. Five scheduled alerts were authored against the validated pipeline: port scan detection, SQL injection signatures in web logs, brute force via 4625 bursts, web shell access patterns, and 4624/4625 correlation for post-failure success.
 
</details>
<details>
<summary><b>Attack Methodology</b></summary>
The engagement followed a phase-based structure mapped to the MITRE ATT&CK framework:
 
1. Reconnaissance (TA0043) — nmap service scan from Kali, with -Pn selected to bypass the default Windows ICMP block.
2. Initial Access (TA0001) — DVWA at Medium security level was targeted with five distinct web attacks, each chosen to defeat a specific Medium-tier control.
3. Execution (TA0002) — A PHP web shell was established via the file upload vector and operated through a Bash wrapper (ws.sh) on Kali.
4. Discovery (TA0007) — Host and network enumeration via the established web shell.
5. Privilege Escalation (TA0004) — Local privesc enumeration via AutoLogon registry, AlwaysInstallElevated policy, and unquoted service paths.
6. Credential Access (TA0006) — Filesystem search for cleartext credentials in application config files.
7. Lateral Movement (TA0008) — Credential reuse testing against pfSense and Splunk management interfaces.
Each phase was instrumented for detection: SPL queries were authored or validated alongside the corresponding offensive action so that detection gaps surfaced as findings rather than as silent failures.
 
</details>

## Results
 
<details>
<summary><b>Initial Access — Five Successful Web Application Attacks</b></summary>
All five planned attacks against DVWA at Medium security level succeeded.

[[Attack Phase 1]]

| Attack | Vector | Outcome |
|--------|--------|---------|
| SQL Injection | Numeric UNION payload via sqlmap | Full dvwa.users table extracted (5 MD5 credential records) |
| Default Credentials | admin / password against login | Authenticated session established |
| File Upload | Burp Suite MIME-type spoof (image/jpeg) | PHP web shell at /dvwa/hackable/uploads/shell.php |
| Brute Force | Hydra against http-get-form with -t 1 -w 3 | Credential pair recovered despite 2-second response delay |
| Reflected XSS | img onerror event handler payload | Blacklist filter bypassed; JavaScript execution confirmed |
 
Each attack was confirmed in Splunk via the corresponding pre-configured alert, validating both the offensive technique and the detection rule in a single execution.
 
</details>
<details>
<summary><b>Post-Exploitation — Host Enumeration</b></summary>

[[Attack Phase 2]]

Command execution was established as desktop-64la2ve\champuser. The whoami /all output revealed that champuser is a member of BUILTIN\Administrators with the attribute marked "Group used for deny only," and whoami /priv returned only the five default user privileges. This was identified as Windows UAC token filtering: XAMPP was launched non-elevated by champuser, so the Apache process inherited a filtered medium-integrity token. The implication is that the privilege escalation problem is a UAC bypass problem, not a classical limited-user privesc problem.
 
| Area | Finding |
|------|---------|
| Host | Windows 10 Enterprise LTSC build 17763, WORKGROUP-joined, ~4-year patch gap |
| Accounts | Five local accounts; only champuser active; built-in Administrator disabled |
| Password policy | Minimum length 0, lockout threshold Never |
| Defender | Real-time protection active (MsMpEng.exe, NisSrv.exe) |
| SIEM exposure | Live ESTABLISHED connection 10.10.10.4 to 10.10.10.3:9997 confirmed |
| Cleartext credentials | DVWA config.inc.php exposed db_user=root, db_password=(empty) |
 
The Splunk query index=* host="DESKTOP-64LA2VE" EventCode=4688 returned 204 process creation events during the 15-minute enumeration window, with the httpd.exe to cmd.exe to enumeration_binary parent-child chain providing a high-confidence signature of web shell post-exploitation.
 
</details>
<details>
<summary><b>Post-Exploitation — Privilege Escalation, Persistence, Lateral Movement</b></summary>

[[Attack Phase 3]]

Three local privesc vectors were enumerated and all returned negative.
 
| Vector | Result |
|--------|--------|
| AutoLogon DefaultPassword | Not configured (secure default) |
| AlwaysInstallElevated (HKLM and HKCU) | Value not present |
| Unquoted service paths | All Auto-start services properly quoted |
 
The host was determined to be reasonably hardened against the three most common quick-win local privesc paths. Token impersonation via SeImpersonatePrivilege (potato-family attack) was identified as the strongest remaining candidate but was deferred pending a reliable reverse shell.
 
A scheduled task creation attempt via schtasks failed to execute reliably through the PHP system()-based shell. The failure was attributed to constrained child-process spawning under the Apache process context rather than a Windows-side block, validating the original Phase 2 plan recommendation to upgrade to a PowerShell reverse shell before attempting persistence.
 
Internal reconnaissance against pfSense returned port 80 open and 443 closed, indicating that the pfSense webConfigurator is bound to plaintext HTTP on the LAN interface — a configuration finding worth flagging.
 
Default credential testing against the pfSense webConfigurator and the Splunk Web interface both failed. Credential reuse with the recovered MySQL root credentials produced no successful authentications against adjacent hosts.
 
</details>
<details>
<summary><b>Detection Coverage — Alerts and Gaps</b></summary>
Five Splunk alerts were authored, scheduled on 5-minute cycles with throttling, and validated against the executed attack chain. The web access log pipeline successfully captured every web shell command — even commands that did not generate a corresponding 4688 event remained visible via the encoded cmd= parameter in the GET request.
 
Four telemetry gaps were documented during execution:
 
| Gap | Impact |
|-----|--------|
| PowerShell Script Block Logging (EventCode 4104) | Not enabled or forwarded; blinds SOC to fileless PowerShell attacks |
| Process Creation auditing (EventCode 4688) | Collecting inconsistently; degrades process-tree detections |
| pfSense syslog forwarding | Configured but not confirmed receiving in Splunk index |
| Splunk Web access logs | Not confirmed as a monitored input |
 
</details>
<details>
<summary><b>Incident Response Deliverables — Three Playbooks</b></summary>
Three incident response playbooks were authored, each grounded in an attack technique that was actually executed during the engagement and each tied to an SPL trigger query.
 
[[Playbooks]]

| Playbook | Trigger | MITRE ATT&CK | Severity |
|----------|---------|--------------|----------|
| 1. Web Shell Upload and RCE | Apache log entries with cmd= parameter on uploaded .php files; 4688 showing httpd.exe to cmd.exe | T1505.003, T1059 | HIGH |
| 2. Post-Exploitation Discovery | Burst of enumeration binaries with httpd.exe parent | TA0007 (T1033, T1082, T1087, T1016, T1057) | HIGH |
| 3. Credential Access and Lateral Movement | Outbound auth attempts from a host that fired Playbook 1 or 2; 4625 bursts on adjacent hosts | T1003, T1552.001, T1021 | CRITICAL |
 
Each playbook defines team roles (Incident Commander, SOC Analyst, IR, Network Admin, SysAdmin), a triage-contain-eradicate-recover-lessons response checklist, evidence collection requirements, and hardening recommendations that map directly to the Phase 3 detection gaps.
 
</details>

## Discussion
 
<details>
<summary><b>Why the Attack Chain Stalled at Privilege Escalation</b></summary>
The most informative finding of the engagement was not the success of the five DVWA attacks — those outcomes were largely expected at Medium security — but the dependency chain that emerged after initial access. Credential dumping was assumed early in the methodology to be a near-term goal, but the filtered medium-integrity token inherited from the non-elevated XAMPP launch stripped the privileges (SeDebugPrivilege, SeBackupPrivilege, SeImpersonatePrivilege) required for SAM hive reads, LSASS access, and token impersonation. Lateral movement attempts using only the credentials obtainable without privesc — config-file reads and default credential guesses — produced zero successful authentications against pfSense or the Splunk host.
 
The result reinforces a structural point about real-world post-exploitation: privilege escalation is a prerequisite for credential access at scale, which is in turn a prerequisite for credential-based lateral movement. The engagement did not reach the lateral movement payoff that the original plan anticipated, but the reasoning for why it did not is itself a substantive finding.
 
</details>
<details>
<summary><b>Tooling Constraints and Their Documentation Value</b></summary>
A PHP system()-based web shell proved insufficient for any operation requiring reliable child process spawning, including scheduled task creation and multi-stage PowerShell payloads. This is not a Windows-side defensive control; it is a limitation of the chosen execution channel. The original Phase 2 plan called out the upgrade to a full reverse shell as a near-term priority, and this engagement now provides empirical justification for that recommendation.
 
Defender's presence on the target was treated as a planning input rather than a blocker. Off-the-shelf tooling such as unobfuscated WinPEAS, plain Mimikatz, and standard PowerShell reverse shell one-liners would almost certainly be signatured. The implication for future phases is that any tooling brought into the environment must either be renamed, obfuscated, or replaced with LOLBin equivalents.
 
</details>
<details>
<summary><b>Detection Gaps as the Primary Defensive Finding</b></summary>
The four telemetry gaps documented in the Results section are arguably the most actionable output of the engagement from a defensive standpoint. The absence of EventCode 4104 collection in particular would, in a production environment, blind the SOC to the entire class of fileless PowerShell attacks that have dominated post-exploitation tradecraft for the past decade. Inconsistent 4688 collection meaningfully degrades the signal of every process-tree-based detection, including the high-value httpd.exe to cmd.exe chain that defined the Playbook 2 trigger.
 
The hardening recommendations embedded in each playbook close the loop on these gaps with specific remediation commands (auditpol settings, registry values, GPO paths, syslog target verification), giving the lab build a concrete punch-list rather than a vague set of follow-ups.
 
</details>
<details>
<summary><b>Future Work</b></summary>
Three extensions are well-defined and would each occupy a coherent next phase of work:
 
1. UAC bypass and SeImpersonatePrivilege exploitation. A fodhelper.exe or computerdefaults.exe registry hijack against HKCU\Software\Classes\ms-settings\Shell\Open\Command would auto-elevate champuser without a UAC prompt. With a full token, a potato-family attack against SeImpersonatePrivilege becomes viable, unlocking SAM and LSASS extraction and the credential reuse path against the Splunk host.
2. Detection gap remediation and re-test. The four gaps documented above should be remediated in the lab build, after which the entire Phase 2/3 attack chain should be re-executed. The expected outcome is that the existing playbook triggers fire on every relevant action, providing a clean before-and-after demonstration of detection engineering value.
3. SOC-style Splunk dashboard. The five existing alert SPL queries can be consolidated into a single dashboard panel layout (port scan activity, SQLi indicators, brute force counts, web shell access timeline, 4624/4625 correlation), giving the engagement a defender-facing artifact to complement the attacker-facing reports.
</details>