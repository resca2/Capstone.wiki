
# Emilie's CC-410 Capstone Wiki!
----
Here I will add all documentation of my progress with my capstone.

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Capstone Project — Methodology, Results, and Discussion</h1>
<blockquote>
<p>Penetration testing and detection engineering against a controlled lab environment, executed end-to-end from initial access through lateral movement attempts, with detection coverage and incident response playbooks built around the Splunk SIEM.</p>
</blockquote>
<hr>
<h2>Methodology</h2>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Lab Architecture (As Built)&lt;/b&gt;&lt;/summary&gt;
<p>The original methodology specified a three-VLAN segmented design (DMZ, monitoring, attacker). For time and resource reasons, the implemented lab was consolidated into a single flat <code>10.10.10.0/24</code> subnet routed through pfSense. All other functional separation between hosts was preserved.</p>

Host | IP | Role | OS
-- | -- | -- | --
pfSense | 10.10.10.1 | Gateway, firewall, syslog target | pfSense 2.7.2-RELEASE
Kali | 10.10.10.2 | Attacker platform | Kali Linux
Splunk | 10.10.10.3 | SIEM, log aggregation | Windows
Web server | 10.10.10.4 | DVWA on XAMPP | Windows 10 Enterprise LTSC


<p>Each playbook defines team roles (Incident Commander, SOC Analyst, IR, Network Admin, SysAdmin), a triage-contain-eradicate-recover-lessons response checklist, evidence collection requirements, and hardening recommendations that map directly to the Phase 3 detection gaps.</p>
&lt;/details&gt;
<hr>
<h2>Discussion</h2>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Why the Attack Chain Stalled at Privilege Escalation&lt;/b&gt;&lt;/summary&gt;
<p>The most informative finding of the engagement was not the success of the five DVWA attacks — those outcomes were largely expected at Medium security — but the dependency chain that emerged after initial access. Credential dumping was assumed early in the methodology to be a near-term goal, but the filtered medium-integrity token inherited from the non-elevated XAMPP launch stripped the privileges (<code>SeDebugPrivilege</code>, <code>SeBackupPrivilege</code>, <code>SeImpersonatePrivilege</code>) required for SAM hive reads, LSASS access, and token impersonation. Lateral movement attempts using only the credentials obtainable without privesc — config-file reads and default credential guesses — produced zero successful authentications against pfSense or the Splunk host.</p>
<p>The result reinforces a structural point about real-world post-exploitation: privilege escalation is a prerequisite for credential access at scale, which is in turn a prerequisite for credential-based lateral movement. The engagement did not reach the lateral movement payoff that the original plan anticipated, but the reasoning for why it did not is itself a substantive finding.</p>
&lt;/details&gt;
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Tooling Constraints and Their Documentation Value&lt;/b&gt;&lt;/summary&gt;
<p>A PHP <code>system()</code>-based web shell proved insufficient for any operation requiring reliable child process spawning (scheduled task creation, multi-stage PowerShell payloads). This is not a Windows-side defensive control — it is a limitation of the chosen execution channel. The original Phase 2 plan called out the upgrade to a full reverse shell as a near-term priority; this engagement now provides empirical justification for that recommendation.</p>
<p>Similarly, Defender's presence on the target was treated as a planning input rather than a blocker. Off-the-shelf tooling (unobfuscated WinPEAS, plain Mimikatz, standard PowerShell reverse shell one-liners) would almost certainly be signatured. The implication for future phases is that any tooling brought into the environment must either be renamed, obfuscated, or replaced with LOLBin equivalents.</p>
&lt;/details&gt;
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Detection Gaps as the Primary Defensive Finding&lt;/b&gt;&lt;/summary&gt;
<p>The four telemetry gaps documented in the Results section are arguably the most actionable output of the engagement from a defensive standpoint. The absence of EventCode 4104 collection in particular would, in a production environment, blind the SOC to the entire class of fileless PowerShell attacks that have dominated post-exploitation tradecraft for the past decade. Inconsistent 4688 collection meaningfully degrades the signal of every process-tree-based detection, including the high-value <code>httpd.exe → cmd.exe</code> chain that defined the Playbook 2 trigger.</p>
<p>The hardening recommendations embedded in each playbook close the loop on these gaps with specific remediation commands (<code>auditpol</code> settings, registry values, GPO paths, syslog target verification), giving the lab build a concrete punch-list rather than a vague set of follow-ups.</p>
&lt;/details&gt;
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Future Work&lt;/b&gt;&lt;/summary&gt;
<p>Three extensions are well-defined and would each occupy a coherent next phase of work:</p>
<ol>
<li><strong>UAC bypass and SeImpersonatePrivilege exploitation.</strong> A <code>fodhelper.exe</code> or <code>computerdefaults.exe</code> registry hijack against <code>HKCU\Software\Classes\ms-settings\Shell\Open\Command</code> would auto-elevate champuser without a UAC prompt. With a full token, a potato-family attack against <code>SeImpersonatePrivilege</code> becomes viable, unlocking SAM and LSASS extraction and the credential reuse path against the Splunk host.</li>
<li><strong>Detection gap remediation and re-test.</strong> The four gaps documented above should be remediated in the lab build, after which the entire Phase 2/3 attack chain should be re-executed. The expected outcome is that the existing playbook triggers fire on every relevant action, providing a clean before-and-after demonstration of detection engineering value.</li>
<li><strong>SOC-style Splunk dashboard.</strong> The five existing alert SPL queries can be consolidated into a single dashboard panel layout (port scan activity, SQLi indicators, brute force counts, web shell access timeline, 4624/4625 correlation), giving the engagement a defender-facing artifact to complement the attacker-facing reports.</li>
</ol>
&lt;/details&gt;</body></html><!--EndFragment-->
</body>
</html>