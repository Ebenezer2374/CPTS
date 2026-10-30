Dynamic Port Forwarding with SSH and SOCKS Tunneling
HTB Academy CPTS path, module notes for Ebenezer (Pivoting, Tunneling, and Port Forwarding)
Port Forwarding in Context
• Port forwarding: redirecting a communication request from one port to another.
• Uses TCP as the primary communication layer for the forwarded port.
• Application layer protocols (SSH) or non-application layer (SOCKS) can encapsulate the forwarded traffic.
• Useful for bypassing firewalls and using an existing service on a compromised host to pivot into other networks.
SSH Local Port Forwarding
Scenario: Attack host (10.10.15.x) has compromised an Ubuntu target (10.129.x.x). MySQL runs locally on the target, port 3306.
1. Scan the pivot target
nmap -sT -p22,3306 10.129.202.64
SSH (22) is open; MySQL (3306) shows closed externally because it's bound to localhost on the target.
2. Why forward instead of just SSHing in
• You could SSH in and use MySQL from inside the box.
• But to run a remote exploit against MySQL from your attack host, you need it reachable locally — that requires port forwarding, since MySQL is only bound to localhost on the target.
3. Local port forward command
ssh -L 1234:localhost:3306 ubuntu@10.129.202.64
• -L tells the SSH client to ask the SSH server to forward all data sent to local port 1234 to localhost:3306 on the Ubuntu server.
• MySQL is now reachable locally at 127.0.0.1:1234.
4. Confirm the forward
netstat -antp | grep 1234
nmap -v -sV -p1234 localhost
Both confirm port 1234 is listening locally and fingerprint it as MySQL.
5. Forwarding multiple ports at once
ssh -L 1234:localhost:3306 -L 8080:localhost:80 ubuntu@10.129.202.64
Chain multiple -L flags to forward several services in one SSH session.
Setting Up to Pivot
Running ifconfig on the compromised Ubuntu host (WEB01) reveals multiple NICs:
Interface
Role
ens192
Connected to the attack host (10.129.202.64)
ens224
Connected to a different internal network (172.16.5.129)
lo
Loopback
This dual-homing is what makes the host usable as a pivot into 172.16.5.0/23.
The problem: unlike the MySQL case, you don't know what services exist on the other side (172.16.5.0/23), and your attack host has no route to that network — you can't scan it directly. The fix is dynamic port forwarding to pivot packets through the Ubuntu server.
SSH Tunneling over a SOCKS Proxy
• SOCKS = Socket Secure, a protocol for communicating with servers across firewall restrictions.
• Unlike typical connections, the SOCKS client initiates traffic to a SOCKS server controlled by the user wanting access; traffic is then routed through that server on the client's behalf.
• Used to circumvent firewall restrictions and let an external entity reach a service inside the firewalled environment.
• SOCKS proxies can also pivot by creating a route to an external server from NAT'd networks.
• Two versions:
    ◦ SOCKS4 — no authentication, no UDP support
    ◦ SOCKS5 — supports both authentication and UDP
Enabling dynamic port forwarding
ssh -D 9050 ubuntu@10.129.202.64
• -D enables dynamic port forwarding.
• The SSH client starts listening on localhost:9050; anything sent there is broadcast across the 172.16.5.0/23 network over SSH.
Routing tool traffic with Proxychains
• Proxychains redirects TCP connections through TOR, SOCKS, and HTTP/HTTPS proxies, and can chain multiple proxies together.
• Also hides the requesting host's IP — the receiving host only sees the pivot host's IP.
• Config file: /etc/proxychains.conf — add:
  socks4  127.0.0.1 9050
Scanning through the tunnel (SOCKS tunneling)
proxychains nmap -v -sn 172.16.5.1-200
Packets are routed to local port 9050 → forwarded over SSH → land on 172.16.5.0/23. This whole process (packing data via proxychains and forwarding it to a remote server) is called SOCKS tunneling.
Important constraints:
• Only a full TCP connect scan works over proxychains — it can't interpret partial packets (e.g. half-open/SYN scans give wrong results).
• Host-alive (ICMP ping) checks may fail against Windows targets, since Windows Defender Firewall blocks ICMP by default.
• A full connect scan with no ping across an entire range is slow — scan individual hosts or small known-alive ranges instead.
Targeted scan example
proxychains nmap -v -Pn -sT 172.16.5.19
-Pn skips host discovery (treats host as up). Found open: 445, 135, 3389 (RDP), 139.
Pivoting Metasploit through Proxychains
proxychains msfconsole
Routes all Metasploit traffic through the SOCKS tunnel.
RDP detection with rdp_scanner
search rdp_scanner
use auxiliary/scanner/rdp/rdp_scanner
set rhosts 172.16.5.19
run
Confirms RDP is open and fingerprints the OS (e.g. Windows 10.0.17763) via the SOCKS tunnel.
Logging In Over the Tunnel with xfreerdp
proxychains xfreerdp /v:172.16.5.19 /u:victor /p:pass@123
• Requires accepting an RDP certificate on first connect.
• Result: a full RDP session to the internal Windows host, pivoted entirely through the compromised Ubuntu server.
Quick Command Reference
Command
Purpose
ssh -L local_port:localhost:remote_port user@host
Local port forward (single service)
ssh -L p1:localhost:r1 -L p2:localhost:r2 user@host
Forward multiple ports
ssh -D local_port user@host
Dynamic port forward (SOCKS proxy)
proxychains <command>
Route any tool's traffic through the SOCKS proxy
/etc/proxychains.conf
Proxychains config — set socks4 127.0.0.1 <port>
Key Takeaways
1. Local port forwarding (-L) is for reaching one known service on the far side (like MySQL) at a local port.
2. Dynamic port forwarding (-D) + proxychains is for exploring an unknown network you have no route to.
3. Dual-homed hosts (multiple NICs) are what make dynamic forwarding/pivoting possible.
4. Proxychains only supports full TCP connect scans — no partial/SYN scans, and ICMP pings often fail against Windows targets.
5. Nmap, Metasploit, and RDP clients (xfreerdp) can all be routed through the same SOCKS tunnel via proxychains.
My Notes / To Work On

Question 1
You have successfully captured credentials to an external facing Web Server. Connect to the target and list the network interfaces. How many network interfaces does the target web server have? (Including the loopback interface)
> ssh ubuntu@10.129.243.77
ubuntu@WEB01:~$ ifconfig
answer : 3

question 2
Apply the concepts taught in this section to pivot to the internal network and use RDP (credentials: victor:pass@123) to take control of the Windows target on 172.16.5.19. Submit the contents of Flag.txt located on the Desktop.
>  tail -4 /etc/proxychains4.conf
# meanwile
# defaults set to "tor"
socks4 	127.0.0.1 9050
#http 127.0.0.1 8080
> ssh -D 9050 ubuntu@10.129.243.77
> proxychains4 xfreerdp3 /v:172.16.5.19 /u:victor  /p:'pass@123'
Answer: N1c3Piv0t