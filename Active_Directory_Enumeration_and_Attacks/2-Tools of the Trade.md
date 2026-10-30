AD Enumeration & Attacks — Tools of the Trade Notes

Quick-reference list of tools from the "Tools of the Trade" section. Grouped by function so it's easier to recall what to reach for at each stage of an AD engagement.

Lab setup reminder
Windows tools live in C:\Tools on the provided Windows host.
Linux attack sections use a preconfigured Parrot Linux host (simulates an anonymous attacker already inside the internal network) — tools are installed or sit in /opt.
Situational awareness & enumeration
Tool	What it's for
PowerView / SharpView	PowerShell / .NET tools for AD situational awareness; replace various net* commands; good for checking access with new creds, targeting specific users/computers, finding quick wins (Kerberoastable/ASREPRoastable users)
BloodHound	Visually maps AD relationships and attack paths; Electron app + Neo4j DB; fed by SharpHound or BloodHound.py
SharpHound	C# data collector for BloodHound — pulls users, groups, computers, ACLs, GPOs, sessions, attributes into JSON
BloodHound.py	Python/Impacket-based BloodHound ingestor; can run from a non-domain-joined host
rpcclient	Samba suite tool for AD enumeration via RPC
rpcinfo	Queries/enumerates RPC services on a host (rpcinfo -p <target>); needs sufficient privileges
ldapsearch	Built-in LDAP query interface
windapsearch	Python script for enumerating users/groups/computers via LDAP queries; good for automating custom queries
enum4linux / enum4linux-ng	Enumerate info from Windows/Samba systems (ng is a rework that behaves a bit differently)
smbmap	SMB share enumeration across a domain
Active Directory Explorer	AD viewer/editor; browse objects/attributes, save/compare offline snapshots
ADRecon	Extracts AD data, outputs to Excel with summary views for analysis
PingCastle	Audits AD security maturity/risk (CMMI-based framework)
Group3r	Finds security misconfigurations in GPOs
adidnsdump	Enumerates/dumps AD-integrated DNS records (like a zone transfer)
Kerberos abuse
Tool	What it's for
Kerbrute	Go tool; enumerates AD accounts, password sprays/brute-forces via Kerberos pre-auth
Rubeus	C# tool built specifically for Kerberos abuse (TGT/TGS handling, etc.)
GetUserSPNs.py	Impacket module to find SPNs tied to normal users (Kerberoasting)
GetNPUsers.py	Impacket module for ASREPRoasting — grabs AS-REP hashes for users without Kerberos pre-auth, then crack offline
setspn.exe	Add/read/modify/delete SPNs on a service account
ticketer.py	Create/customize TGT/TGS tickets — Golden Ticket creation, child-to-parent trust attacks
gettgtpkinit.py	Manipulate certificates and TGTs
getnthash.py	Uses an existing TGT to request a PAC via U2U to get an NT hash
Credential capture, spraying & cracking
Tool	What it's for
Responder	Poisons LLMNR, NBT-NS, MDNS to capture hashes
Inveigh.ps1	PowerShell version of network spoofing/poisoning (like Responder)
C# Inveigh (InveighZero)	C# version with a semi-interactive console for captured creds/hashes
DomainPasswordSpray.ps1	PowerShell password spraying against domain users
Mimikatz	Pass-the-hash, plaintext password extraction, Kerberos ticket extraction from memory
secretsdump.py	Remote dump of SAM and LSA secrets (Impacket)
Hashcat	Hash cracking / password recovery
gpp-decrypt	Extracts usernames/passwords from Group Policy Preferences files
Execution, lateral movement & post-exploitation
Tool	What it's for
CrackMapExec (CME)	Enumeration/attack/post-exploitation toolkit; lives off the land via SMB, WMI, WinRM, MSSQL
psexec.py	Impacket; PsExec-like semi-interactive shell
wmiexec.py	Impacket; command execution over WMI
evil-winrm	Interactive shell over WinRM
mssqlclient.py	Impacket; interact with MSSQL databases
smbserver.py	Quick SMB server for file transfer within a network
Snaffler	Finds sensitive info (e.g. credentials) across accessible file shares
LAPSToolkit	PowerView-based functions to audit/attack LAPS deployments
Specific exploits / CVE tooling
Tool	What it's for
noPac.py	CVE-2021-42278 + CVE-2021-42287 combo — impersonate DA from a standard domain user
CVE-2021-1675.py	PrintNightmare PoC
PetitPotam.py	PoC for CVE-2021-36942 — coerces auth via MS-EFSRPC (EfsRpcOpenFileRaw, etc.)
ntlmrelayx.py	Impacket; SMB relay attacks
Misc / utility
Tool	What it's for
Impacket toolkit	Python toolkit underlying many of the above — general network protocol interaction/attacks
rpcdump.py	Impacket; RPC endpoint mapper
lookupsid.py	SID bruteforcing
raiseChild.py	Impacket; automated child-to-parent domain privilege escalation
Follow-ups / things to revisit
 Get hands-on with PowerView/SharpView vs BloodHound — understand when manual > graph
 Practice full BloodHound pipeline: SharpHound/BloodHound.py → Neo4j → analysis
 Compare Responder vs Inveigh workflows
 Build a cheat-sheet of Impacket script syntax (psexec.py, wmiexec.py, secretsdump.py, GetUserSPNs.py, GetNPUsers.py)
 Review the noPac / PetitPotam / PrintNightmare CVE chains conceptually before using the exploit scripts