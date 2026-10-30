HTB Academy CPTS path, module notes for Ebenezer
The Big Picture
During a red team engagement, penetration test, or Active Directory assessment, you may already hold credentials, SSH keys, hashes, or access tokens to move onto another host, but nothing else is directly reachable from your attack host. The solution is to use a compromised host as a pivot to reach the next network segment.
Pivoting is moving to other networks through a compromised host to find more targets on different network segments. Its primary purpose is to defeat segmentation (physical and virtual) to reach an isolated network.
First Checks When Landing on a Host
• Check your privilege level
• Check network connections
• Look for VPN or other remote access software
• Check the network adapters: if the host has more than one, it can likely be used to move to a different network segment
Other Names for a Pivot Host
• Pivot Host
• Proxy
• Foothold
• Beach Head system
• Jump Host
Lateral Movement vs. Pivoting vs. Tunneling
Concept
What it is
Goal
Key idea
Lateral Movement
Technique to extend access to additional hosts, applications and services within a network
Spread wide; gain access to domain resources, often enabling privilege escalation across hosts
Moving across hosts in the same environment
Pivoting
Using multiple hosts to cross network boundaries you would not normally have access to
Go deeper; a targeted objective of reaching previously unreachable environments
Crossing network boundaries
Tunneling
Encapsulating traffic inside another protocol and routing it through that protocol
Obfuscate actions to avoid detection for as long as possible
Hiding traffic; also enables exfiltration and delivery of payloads/instructions
Tunneling is a subset of pivoting. Lateral movement is often used as another name for pivoting, but they are not exactly the same thing, so treat them as separate tactics.
Tunneling Analogy
You need to send a partner a key without anyone knowing it is a key. You hide it inside a stuffed toy with instructions and ship the package. Anyone inspecting the box sees only a toy; only your partner knows the key is inside. VPNs and specialized browsers are just other forms of tunneling network traffic.
Practical Examples from the Module
Lateral Movement: After gaining initial access and control of the local administrator account, a network scan found three more Windows hosts. The same local administrator credentials worked on one of them, allowing movement to that device and further compromise of the domain.
Pivoting: The target network was physically and logically separated. The team compromised the engineering workstation used to maintain and monitor operational equipment. It was dual-homed (more than one physical NIC on different networks), so it bridged the enterprise and operational networks, and without it the pivot would not have been possible.
Tunneling: Traffic was crafted to hide in HTTP/HTTPS to maintain Command and Control (C2) of compromised hosts. Instructions were masked inside GET and POST requests that look like normal web traffic. Properly formed packets were forwarded to the control server; malformed ones were redirected to another website, potentially throwing off a defender. Protocols with enhanced security such as HTTPS over TLS or SSH over other transport protocols are used for this.
Key Takeaways
1. Lateral movement spreads wide and elevates privileges; pivoting goes deeper into previously unreachable networks.
2. Multi-homed (dual-homed) hosts are prime pivot candidates.
3. Tunneling is about concealing and encapsulating traffic, and is a subset of pivoting.
4. Always check privileges, connections, adapters and remote access software on first landing.
5. Terminology overlaps heavily in infosec, so expect the same idea under different names.
Optional Reading from the Module
• Palo Alto Networks' explanation of Lateral Movement
• MITRE's explanation of Lateral Movement
My Notes / To Work On
• 