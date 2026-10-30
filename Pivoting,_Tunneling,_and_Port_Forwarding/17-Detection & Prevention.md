Detection & Prevention

HTB Academy CPTS path, module notes for Ebenezer (Pivoting, Tunneling, and Port Forwarding)

Why This Matters

As penetration testers, we're also expected to give clients mitigations and fixes, not just findings. Fixes can span:

Physical hardware changes
Changes to network infrastructure
Modifications to host baselines
Setting a Baseline

Defenders need to quickly identify new hosts, new/unapproved tools, and new or unusual network traffic. An audit of the environment should happen at least annually, ideally every few months.

Things to Document and Track
DNS records, network device backups, DHCP configurations
Full and current application inventory
A list of all enterprise hosts and their location
Users with elevated permissions
Any dual-homed hosts (more than one network interface) — directly relevant to pivoting risk
A kept-current visual network diagram (tools: Netbrain for interactive diagrams; diagrams.net as a free option)

Knowing which assets are critical to operations and monitoring those specifically is essential.

People, Process, and Technology

Network hardening breaks into three categories.

People
Users are often the weakest link, even in hardened environments.
Enforce security best practices for both standard users and admins.
BYOD risk example: an employee using a personal device for work can introduce malware (e.g. via illegal torrenting) that gives an attacker remote access; once that device connects to the office network, the attacker inherits reachability to Domain Controllers, file shares, printers, etc. — turning a personal security lapse into an organizational pivot point.
Multi-factor authentication (something you have/know/are, location, etc.) makes compromised passwords/hashes far less useful to an attacker, especially for admin accounts.
Consider a dedicated SOC (in-house or as a service) for 24/7 monitoring — technology alone can't replace human operators for things like incident response.
Process
Defined policies and procedures are what make accountability and incident response possible.
Key areas:
Asset monitoring/management (host audits, asset tags, periodic inventories)
Access control policies (account provisioning/de-provisioning), MFA
Host provisioning/decommissioning processes (baseline hardening guidelines, gold images)
Change management (who did what, when)
Technology
Periodically check for legacy misconfigurations and emerging threats.
Watch for new vulnerabilities introduced by tools/applications as the environment changes.
Remember the CIA triad is a balancing act — sometimes accepting a risk is the realistic choice for a given environment.
From the Outside Moving In

A useful exercise: assess security posture starting from the perimeter and moving inward, so findings are concrete enough for a client to act on.

Perimeter-First Questions
What exactly are we protecting? What are the most valuable assets?
What is the perimeter of the network?
What devices/services are internet-facing?
How do we detect and prevent an attack in progress?
How do we make sure the right person/team gets alerted quickly?
Who owns monitoring alerts and flagged activity?
Do we have external trusts with partners?
What authentication mechanisms are in use?
Is Out-of-Band (OOB) management required for infrastructure, and who has access?
Is there a Disaster Recovery plan?

Most organizations run hybrid-cloud infrastructure (on-prem + AWS/Azure/GCP/etc.), which affects how these questions get answered.

External Considerations
Next-Gen Firewall capabilities on the external interface:
Blocking suspicious connections by IP
Ensuring only approved individuals connect via VPN
Ability to quickly disconnect suspicious connections without disrupting the business
Internal Considerations
Are internet-exposed hosts properly hardened and placed in a DMZ?
Are IDS/IPS in use?
Is the network segmented by team/function?
Are production and management networks separated?
How is remote access to admin/management networks tracked?
How is log data from infrastructure and endpoints correlated (e.g. via a SIEM)?
Are host-based IDS, IPS, and event logging in use?

Core idea: visibility + segmentation together make it dramatically harder for an attacker to gain a foothold and pivot. Simple controls — e.g. making sure a standard user in HR can't reach switches, routers, or internal admin panels — close off easy lateral movement paths.

MITRE ATT&CK Mapping of This Module's Techniques
TTP	MITRE Tag	Prevention/Detection Notes
External Remote Services	T1133	Firewall to segment from the Internet and control traffic flow; block internal protocols from reaching out to the world; require VPN or similar so a host must be logically inside the network before accessing services.
Remote Services (SSH/RDP)	T1021	MFA to blunt stolen passwords; limit which accounts have remote access and separate duties by network portion; use network and host firewalls to restrict in/outgoing remote-service connections to authorized networks; expose remote management on infrastructure devices (routers/switches) only via an Out-of-Band (OOB) network so a compromised user host can't hop into infrastructure.
Use of Non-Standard Ports	T1571	Hard to catch since attackers often use common protocols (HTTP/HTTPS) — but pairing a known protocol with an unusual port (e.g. 444 instead of 443) is a tell. A solid baseline of normal ports/protocols plus a Network IDS/IPS helps spot and stop this.
Protocol Tunneling	T1572	Covers exactly the techniques practiced in this module (e.g. tunneling other traffic inside SSH, or using DNS to pass instructions). Lock down what ports/protocols are allowed in/out. If you run your own DC/DNS, hosts generally shouldn't need to resolve externally — disallow external DNS resolution except for the DNS server itself. Monitor for beaconing (periodic traffic patterns), a common C2 trait, even when the payload is encrypted.
Proxy Use	T1090	Threat actors commonly proxy or distribute traffic across multiple hosts to avoid exposing their real infrastructure directly. Hard to detect without intimate knowledge of normal net flow; the most effective approach is maintaining an allow/block list of domains and IPs, blocking anything not explicitly allowed.
LOTL (Living off the Land)	N/A	Hard to spot since it uses resources already present. A solid baseline of normal network traffic and user behavior is key to noticing the abnormal. Properly configured EDR/AV, watching for command shells, and feeding monitoring/logging into a SIEM that defenders actually check all help catch this early.
Key Takeaways
Good defense starts with a current baseline — you can't spot anomalies without knowing what normal looks like.
Dual-homed hosts are exactly what makes pivoting possible offensively, so tracking them is a defensive priority too.
Hardening spans People, Process, and Technology — human behavior (BYOD, MFA) matters as much as firewalls and segmentation.
Network segmentation + visibility (SIEM) together are the strongest general defense against lateral movement/pivoting.
Every pivoting/tunneling technique from this module maps to a MITRE ATT&CK technique (T1133, T1021, T1571, T1572, T1090), each with concrete, specific mitigations.
Beaconing detection and allow/block lists for proxies are especially relevant countermeasures against the SOCKS/tunneling techniques covered earlier in this module.
My Notes / To Work On