<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Capstone Methodology</h1>
<h2>Part 1: Network Setup</h2>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;VLAN Architecture&lt;/b&gt;&lt;/summary&gt;
<h3>Topology Overview</h3>
<p>Isolated virtual lab with functional separation via VLANs, routed through pfSense firewall with inter-VLAN access controls.</p>
<h3>VLAN Configuration</h3>

VLAN | Purpose | Network | Gateway
-- | -- | -- | --
10 | DMZ (Web Server) | 10.10.10.0/24 | 10.10.10.1
20 | Security Monitoring (Splunk) | 10.10.20.0/24 | 10.10.20.1
30 | Attacker Network (Kali) | 10.10.30.0/24 | 10.10.30.1


<h3>Response Checklist</h3>
<p><strong>1. Triage (SOC Analyst)</strong></p>
<ul>
<li>Validate alert and gather context (src/dest IPs, timestamps)</li>
<li>Execute predefined Splunk searches (2-3 queries)</li>
<li>Escalate to IC if confirmed incident</li>
</ul>
<p><strong>2. Contain (Network Admin + IC)</strong></p>
<ul>
<li>Block attacker IP in pfSense alias</li>
<li>Isolate affected VM (detach VLAN or shutdown)</li>
<li>Take forensic snapshot (disk + memory if possible)</li>
</ul>
<p><strong>3. Eradicate (IR + SysAdmin)</strong></p>
<ul>
<li>Remove malware/web shell</li>
<li>Patch vulnerabilities or re-image if necessary</li>
<li>Reset compromised credentials</li>
</ul>
<p><strong>4. Recover (SysAdmin)</strong></p>
<ul>
<li>Rebuild from clean snapshot</li>
<li>Test service functionality</li>
<li>Restore network connectivity after validation</li>
</ul>
<p><strong>5. Notify (IC + HR + Legal)</strong></p>
<ul>
<li>Internal stakeholder notification</li>
<li>Determine if external notification required</li>
</ul>
<p><strong>6. Lessons &amp; Hardening (IC + All)</strong></p>
<ul>
<li>Update IDS signatures</li>
<li>Adjust Splunk alert thresholds</li>
<li>Apply GPOs (e.g., disable LLMNR)</li>
<li>Document lessons learned</li>
</ul>
<p><strong>7. Closure (IC)</strong></p>
<ul>
<li>Complete final incident report</li>
<li>Update playbook based on findings</li>
<li>Schedule post-mortem meeting</li>
</ul>
<h3>Data to Capture</h3>
<ul>
<li>Full host snapshots (disk + memory if possible)</li>
<li>PCAP of relevant network segments</li>
<li>Splunk saved searches and exported results</li>
<li>File hashes and list of changed files</li>
<li>Timeline of events</li>
<li>Screenshots and command outputs</li>
</ul>
&lt;/details&gt;
<hr>
<h2>Summary</h2>
<p><strong>Network Infrastructure:</strong> 4 VMs across 3 VLANs with pfSense routing/firewalling, Splunk SIEM + Suricata IDS, vulnerable DVWA web application, and Kali attack platform.</p>
<p><strong>Attack Execution:</strong> 10 planned attack scenarios simulating common threat vectors with comprehensive documentation.</p>
<p><strong>Incident Response:</strong> 3 end-to-end scenarios exercising detection, containment, eradication, and recovery procedures with defined team roles and standardized playbooks.</p></body></html><!--EndFragment-->
</body>
</html>