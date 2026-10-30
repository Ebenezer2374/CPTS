Study notes from "Initial Enumeration of the Domain" — internal setup, tasks, host identification, and finding a first user account against Inlanefreight.
Internal test setups a client might choose
• Pentest VM (Linux) inside their network, calling back over VPN to a jump host we SSH into
• Physical device plugged into an ethernet port, calling back over VPN
• Physical presence at the office, laptop plugged into an ethernet port
• Linux VM in Azure/AWS with internal access, SSH via public key + whitelisted IP
• Straight VPN access (limits some attacks, e.g. LLMNR/NBT-NS poisoning)
• Corporate laptop connected to client VPN
• Managed Windows workstation on-site — may have limited/no internet or tool access, or full internet + local admin + AV in monitor mode
• VDI (Citrix, etc.) over VPN, remote or from a corporate laptop
Other engagement-shape choices
• Grey box (given in-scope IP/CIDR ranges) vs black box (blind discovery)
• Evasive, non-evasive, or hybrid evasive (start quiet → find detection threshold → go loud)
• Starting with no credentials vs. a standard domain user account
Inlanefreight's chosen setup (this engagement)
• Custom pentest VM inside their network, SSH via jump host
• Also provided a Windows host for loading tools
• Start unauthenticated, but also given a standard domain user account (htb-student) for the Windows attack host
• Grey box: given network range 172.16.5.0/23, nothing else
• Non-evasive testing
• No credentials or network map provided for the unauthenticated portion
Tasks for this phase
1. Enumerate the internal network — hosts, critical services, potential foothold avenues
2. Use active and passive measures to find users, hosts, vulnerabilities
3. Document everything as you go — explicitly called out as critical
• Starting blind (no creds) from the Linux attack host is common — clients want to see what's possible from a true outsider/adversary perspective (phishing, physical access, rogue wireless, rogue employee) before handing over more access.
Key data points to track
Data point
What to look for
AD Users
Valid accounts to target for password spraying
AD-joined computers
Domain Controllers, file/SQL/web/Exchange/database servers
Key services
Kerberos, NetBIOS, LDAP, DNS
Vulnerable hosts/services
Anything that's a quick win / easy foothold
TTPs — the general flow
1. Passive identification of hosts on the network
2. Active validation of findings — services, names, possible vulnerabilities
3. Probe interesting hosts for more data
4. Regroup — assess what's known, aim to have creds/a foothold or move into credentialed enumeration
• Reproduce every example with multiple tools to build an intuition for syntax and how tools differ — this helps develop a personal, repeatable methodology over time.
Identifying hosts — passive
Wireshark / tcpdump — "listen to the wire" for ARP, MDNS, and other L2 traffic (limited to current broadcast domain on a switched network).
• Example findings: ARP revealed hosts 172.16.5.5, .25, .50, .100, .125; MDNS revealed ACADEMY-EA-WEB01.
• GUI-less host alternatives: tcpdump, net-creds, NetMiner. Can also capture to .pcap and open elsewhere in Wireshark.
• Windows has a built-in option too: pktmon.exe (Windows 10+).
• Always save PCAPs — useful to revisit later and great supporting evidence for the report.
Responder (Analyze mode, passive only)
sudo responder -I ens224 -A
• Listens/analyzes LLMNR, NBT-NS, MDNS traffic without poisoning anything.
• Surfaces additional hosts not seen via Wireshark — keep building the target list.
Identifying hosts — active
fping — ICMP sweep
fping -asgq 172.16.5.0/23
• -a alive targets only, -s stats, -g generate targets from CIDR, -q quiet (no per-target output).
• Fast, round-robin style (doesn't wait on one host before moving to the next). Good first-pass liveness check — not the only signal (other open ports/protocols may reveal more hosts later).
Nmap — deeper service enumeration
sudo nmap -v -A -iL hosts.txt -oN /home/htb-student/Documents/host-enum
• -A (aggressive) does quick enumeration of well-known ports (web, domain services, etc.)
• Feed in just unique IPs from passive+fping results to keep the host list clean.
• With an AD focus, prioritize standard AD-adjacent ports/protocols: DNS, SMB, LDAP, Kerberos.
• Always use -oA to save results in multiple formats for logging + downstream tooling.
• Findings example: DC (ACADEMY-EA-DC01.INLANEFREIGHT.LOCAL) identified via ports 53/88/135/139/389/445/464/593/636/3268/3269/3389 and LDAP/Kerberos banners; RDP (3389) NTLM info leaked domain/computer names.
• Second example host found running Windows Server 2008 R2 (legacy OS) — opens door to old exploits like EternalBlue or MS08-067.
    ◦ Legacy hosts often persist in large enterprises (tied to production/HVAC systems too costly to take offline) and are usually wrapped in extra defensive layers.
    ◦ Before exploiting a legacy/unstable-looking host, get written client approval — they may prefer observe-and-report only.
Scanning caution
• Some Nmap scripts run active vuln checks that can cause instability or outages — e.g. scanning a network with sensors/logic controllers could disrupt industrial equipment.
• Understand exactly what a scan does before running it in a client environment.
Identifying users
• If the client doesn't hand over a user account, the goal becomes: get cleartext creds, an NTLM hash, SYSTEM on a domain-joined host, or a domain-user-context shell.
• Even low-level access opens up major enumeration/attack opportunities.
Kerbrute — internal AD username enumeration
• Stealthier option: Kerberos pre-auth failures often don't trigger logs/alerts.
• Commonly paired with the jsmith.txt / jsmith2.txt wordlists from the Insidetrust repo.
• Best practice: compile your own binary rather than trust a precompiled one.
# Clone & build
sudo git clone https://github.com/ropnop/kerbrute.git
make help        # see build targets (windows / linux / mac / all)
sudo make all     # compiles for all platforms/architectures

# Move into PATH
sudo mv kerbrute_linux_amd64 /usr/local/bin/kerbrute

# Enumerate valid usernames against the DC
kerbrute userenum -d INLANEFREIGHT.LOCAL --dc 172.16.5.5 jsmith.txt -o valid_ad_users
• Example result: 56 valid usernames out of ~48,705 tested, in under 10 seconds — feeds directly into later password spraying.
• ⚠️ Failed Kerberos pre-auth still counts as a failed login attempt and can lock out accounts — be mindful of the password policy.
SYSTEM-level access on a domain-joined host
• NT AUTHORITY\SYSTEM is the highest-privilege built-in account; most services and many 3rd-party services run as it.
• SYSTEM on a domain-joined host can effectively act as the computer account, functionally similar to having a domain user account.
Ways to get SYSTEM:
• Remote exploits: MS08-067, EternalBlue, BlueKeep
• Abusing SeImpersonate privileges (e.g. Juicy Potato) — works on older OSes, not reliably on Server 2019
• Local privilege escalation bugs (e.g. Windows 10 Task Scheduler 0-day)
• Local admin + PsExec to spawn a SYSTEM cmd shell
What SYSTEM access enables:
• Domain enumeration via built-in tools, BloodHound, PowerView
• Kerberoasting / ASREPRoasting within the domain
• Inveigh for Net-NTLMv2 capture or SMB relay
• Token impersonation to hijack a privileged domain account
• ACL attacks
Scope/stealth reminder
• Tool choice should match the engagement style: noisy tools (e.g. a full Nmap sweep) are fine on a non-evasive test but will trip alarms during an evasive/red-team/adversarial-simulation engagement.
• Always clarify the assessment's stealth goals with the client in writing before starting.
Follow-ups / things to revisit
[ ] Practice the full passive → active host ID flow: Wireshark/tcpdump → Responder analyze mode → fping → Nmap
[ ] Get comfortable compiling tools from source (starting with Kerbrute) instead of using precompiled binaries
[ ] Review EternalBlue/MS08-067/BlueKeep mechanics given legacy-OS hosts are a realistic quick-win path
[ ] Build a personal checklist/template for documenting hosts, services, and users as they're discovered
[ ] Review SYSTEM-privilege-escalation techniques (Juicy Potato, PsExec, local 0-days) in more depth

Question 1
From your scans, what is the "commonName" of host 172.16.5.5 ?

> ssh htb-student@10.129.4.76
┌─[htb-student@ea-attack01]─[~]
└──╼ $sudo nmap -A -Pn -v 172.16.5.5
| Subject Alternative Name: DNS:ACADEMY-EA-DC01.INLANEFREIGHT.LOCAL, 
Answer: ACADEMY-EA-DC01.INLANEFREIGHT.LOCAL

Quetion 2
What host is running "Microsoft SQL Server 2019 15.00.2000.00"? (IP address, not Resolved name)

 ┌─[✗]─[htb-student@ea-attack01]─[~]
└──╼ $fping -asgq 172.16.5.0/23
172.16.5.5
172.16.5.130
172.16.5.225

┌─[✗]─[htb-student@ea-attack01]─[~]
└──╼ $sudo nmap -A -Pn -v 172.16.5.130
1433/tcp  open  ms-sql-s      Microsoft SQL Server 2019 15.00.2000.00
 

Answer: 170.16.5.130