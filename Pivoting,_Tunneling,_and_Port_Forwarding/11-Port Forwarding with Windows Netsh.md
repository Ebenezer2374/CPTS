Port Forwarding with Windows Netsh

HTB Academy CPTS path, module notes for Ebenezer (Pivoting, Tunneling, and Port Forwarding)

What Netsh Is

Netsh is a built-in Windows command-line tool for network configuration — another living-off-the-land option, since it ships natively with Windows (no extra tooling needed).

What it can do
Finding routes
Viewing firewall configuration
Adding proxies
Creating port forwarding rules
Scenario

A compromised host is a Windows 10 IT admin's workstation (10.129.15.150 / 172.16.5.19) — the kind of machine that could realistically be reached via social engineering or phishing, and used to pivot further into the network it sits in.

1. Create a Port Forward with Netsh
netsh.exe interface portproxy add v4tov4 listenport=8080 listenaddress=10.129.15.150 connectport=3389 connectaddress=172.16.5.25
listenaddress/listenport — where the Windows pivot host listens (its own IP, port 8080).
connectaddress/connectport — where it forwards to: an internal host at 172.16.5.25, RDP port 3389.
v4tov4 — IPv4-to-IPv4 forwarding.
2. Verify the Port Forward
netsh.exe interface portproxy show v4tov4

Lists active forwarding rules, confirming 10.129.15.150:8080 → 172.16.5.25:3389.

3. Connect Through the Forward
xfreerdp3 /v:10.129.246.175:8080 /u:victor /p:'pass@123'

From the attack host, connect to the Windows pivot's listening port (8080) with xfreerdp. The pivot host routes the traffic per the portproxy rule, landing an RDP session on the internal target (172.16.5.25:3389) without the attack host needing direct access to that internal network.

Quick Command Reference
Command	Purpose
netsh.exe interface portproxy add v4tov4 listenport=<p1> listenaddress=<pivot_ip> connectport=<p2> connectaddress=<target_ip>	Create a port forward rule
netsh.exe interface portproxy show v4tov4	List active port forward rules
Key Takeaways
Netsh's portproxy is Windows' native answer to SSH local port forwarding — no extra software required, which makes it ideal for living off the land on a Windows pivot.
The pattern mirrors other pivoting techniques seen so far: listen on the pivot host's own IP/port, forward to the internal target's IP/port.
Particularly relevant for scenarios where the foothold is a regular employee workstation (e.g. via phishing) rather than a server you deliberately targeted.
Combine with netsh advfirewall checks (viewing firewall config) to understand what's actually permitted outbound/inbound on the pivot host before relying on a forward.
My Notes / To Work On

QUESTION 1
> xfreerdp3 /v:10.129.246.175 /u:htb-student /p:'HTB_@cademy_stdnt!'

open the cmd the administrator privilege
C:\Windows\system32>netsh.exe interface portproxy add v4tov4 listenport=8080 listenaddress=10.129.246.175 connectport=3389 connectaddress=172.16.5.19


C:\Windows\system32>netsh.exe interface portproxy show v4tov4

Listen on ipv4:             Connect to ipv4:

Address         Port        Address         Port
--------------- ----------  --------------- ----------
10.129.246.175  8080        172.16.5.19     3389

>  xfreerdp3 /v:10.129.246.175:8080 /u:victor /p:'pass@123'

Answer: Jim Flipflop
