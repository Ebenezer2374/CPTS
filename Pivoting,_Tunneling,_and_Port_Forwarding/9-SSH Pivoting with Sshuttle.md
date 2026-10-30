SSH Pivoting with Sshuttle

HTB Academy CPTS path, module notes for Ebenezer (Pivoting, Tunneling, and Port Forwarding)

What Sshuttle Is

Sshuttle is a Python tool that removes the need for proxychains entirely.

Works only over SSH — unlike proxychains, it has no TOR or HTTP/HTTPS proxy options.
Automates the execution of iptables rules, adding pivot rules for the remote host.
Biggest advantage: once set up, you can run tools directly, with no proxychains prefix needed — sshuttle transparently redirects matching traffic at the OS level.
1. Install Sshuttle
sudo apt-get install sshuttle
2. Run Sshuttle Against the Pivot
sudo sshuttle -r ubuntu@10.129.202.64 172.16.5.0/23 -v
-r user@host — the pivot host to connect to via SSH (prompts for password or uses key auth).
172.16.5.0/23 — the subnet to route through the pivot.
-v — verbose output.
What happens under the hood
Sshuttle starts a firewall manager and a TCP redirector (e.g. listening on 127.0.0.1:12300).
It connects to the remote host and starts a matching Python process there.
It inserts iptables (and ip6tables) rules, e.g.:
Creates a custom chain sshuttle-12300.
Hooks it into OUTPUT and PREROUTING.
Excludes local/loopback traffic from redirection.
Redirects traffic destined for 172.16.5.0/32 to the local port sshuttle is listening on (--to-ports 12300).
Net effect: any traffic your machine sends toward 172.16.5.0/23 is transparently captured and tunneled through the pivot over SSH.
3. Use Tools Directly — No Proxychains Needed
sudo nmap -v -A -sT -p3389 172.16.5.19 -Pn

Because the routing happens at the OS/iptables level, Nmap (or any other tool) runs normally, with no proxychains prefix, and still reaches the pivoted network. In the example, this reveals RDP open on 172.16.5.19, the host's NetBIOS/DNS names (DC01, inlanefreight.local), and OS/service fingerprinting info.

Quick Command Reference
Command	Purpose
sudo apt-get install sshuttle	Install sshuttle
sudo sshuttle -r user@pivot_ip <subnet> -v	Route all traffic to a subnet through the pivot via SSH
Key Takeaways
Sshuttle's main selling point over proxychains + SSH -D: no per-command prefix needed — any tool works as-is once sshuttle is running.
It's SSH-only — no TOR/SOCKS/HTTP proxy support like proxychains has.
It works by manipulating iptables to transparently redirect matching subnet traffic through a local port tunneled over SSH.
Good fit for whole-session pivoting work (lots of different tools against the same pivoted subnet) rather than one-off pivoted commands.
My Notes / To Work On

PRACTICE
> sudo sshuttle -r ubuntu@10.129.202.64 172.16.5.0/23 -v
> xfreerdp3 /v:172.16.5.19 /u:victor /p:'pass@123'