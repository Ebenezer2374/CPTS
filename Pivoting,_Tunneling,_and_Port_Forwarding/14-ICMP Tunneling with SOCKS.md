ICMP Tunneling with SOCKS

HTB Academy CPTS path, module notes for Ebenezer (Pivoting, Tunneling, and Port Forwarding)

What ICMP Tunneling Is

ICMP tunneling encapsulates traffic inside ICMP echo request/response packets (i.e. ping traffic).

Only works when a firewalled network permits ping responses.
A host allowed to ping an external server can encapsulate its real traffic inside those ping packets; the external server validates and responds appropriately.
Extremely useful for data exfiltration and creating pivot tunnels, especially where other outbound protocols are blocked but ICMP isn't.
Tool used here: ptunnel-ng.
Setup: Build and Transfer Ptunnel-ng
1. Clone the project
git clone https://github.com/utoni/ptunnel-ng.git
2. Build it
sudo ./autogen.sh
Alternative: build a static binary
sudo apt install automake autoconf -y
cd ptunnel-ng/
sed -i '$s/.*/LDFLAGS=-static "${NEW_WD}/configure" --enable-static $@ \&\& make clean \&\& make -j${BUILDJOBS:-4} all/' autogen.sh
./autogen.sh
3. Transfer the whole repo to the pivot host
scp -r ptunnel-ng ubuntu@10.129.202.64:~/

(-r is needed since it's a full directory, not a single binary.)

1. Start the Ptunnel-ng Server (on the Pivot Host)
sudo ./ptunnel-ng -r10.129.202.64 -R22
-r — the IP ptunnel-ng should accept connections on (the pivot's own reachable IP from the attack host — essentially the "jump-box" address).
-R22 — the remote port to tunnel to (SSH, port 22, on the pivot itself in this example).
2. Connect from the Attack Host
sudo ./ptunnel-ng -p10.129.202.64 -l2222 -r10.129.202.64 -R22
-p — the ptunnel-ng server's IP to connect to.
-l2222 — local port the tunnel exposes on the attack host (traffic sent here goes through the ICMP tunnel).
-r / -R22 — same remote target/port as the server side.
3. Tunnel SSH Through the ICMP Tunnel
ssh -p2222 -lubuntu 127.0.0.1

Connects to 127.0.0.1:2222 locally, which ptunnel-ng relays — entirely encapsulated in ICMP — through to the pivot's SSH service. A normal SSH login prompt and session follow.

Confirming Traffic Is Actually Flowing via ICMP

Both client and server sides of ptunnel-ng print session logs and traffic statistics (I/O in MB, ICMP packet counts, loss %), which confirm the tunnel is passing real traffic.

Dynamic Port Forwarding Through the ICMP Tunnel

Since the ICMP tunnel carries a real SSH connection, you can layer SSH's own dynamic forwarding (-D) on top of it:

ssh -D 9050 -p2222 -lubuntu 127.0.0.1

This gives a SOCKS proxy on port 9050, usable with proxychains exactly like earlier sections — except all of its traffic is now riding inside ICMP.

Scan through the ICMP tunnel with proxychains
proxychains nmap -sV -sT 172.16.5.19 -p3389

Confirms reachability into the internal network (e.g. RDP open on 172.16.5.19), all tunneled via ICMP → SSH → SOCKS → proxychains.

Network Traffic Analysis Considerations
Always verify your tools are actually doing what they claim — analyze your own generated traffic with a packet analyzer like Wireshark.
A plain ssh ubuntu@10.129.202.64 shows normal TCP & SSHv2 traffic in a capture.
The tunneled version, ssh -p2222 -lubuntu 127.0.0.1, shows a different traffic signature — confirming the SSH session is actually riding inside ICMP packets rather than appearing as ordinary SSH traffic.
Quick Command Reference
Command	Purpose
git clone https://github.com/utoni/ptunnel-ng.git	Get ptunnel-ng
sudo ./autogen.sh	Build it
scp -r ptunnel-ng user@host:~/	Transfer repo to pivot
sudo ./ptunnel-ng -r<pivot_ip> -R<remote_port>	Start server on pivot
sudo ./ptunnel-ng -p<pivot_ip> -l<local_port> -r<pivot_ip> -R<remote_port>	Start client on attack host
ssh -p<local_port> -l<user> 127.0.0.1	Tunnel SSH through the ICMP tunnel
ssh -D <socks_port> -p<local_port> -l<user> 127.0.0.1	Layer SSH dynamic forwarding on top
proxychains <tool>	Route tools through the resulting SOCKS proxy
Key Takeaways
ICMP tunneling is a last-resort / highly stealthy option: it works where the firewall allows ping but may block or inspect other protocols.
It only carries traffic through ICMP as the outer transport — you still need something like SSH inside it (tunneled via ptunnel-ng's own port forward) to actually get a usable session.
Once SSH is tunneled over ICMP, every earlier SSH technique (dynamic forwarding, proxychains) stacks on top of it the same way.
Always validate what you're generating with Wireshark or similar, since ICMP tunneling's entire value is its stealth — confirming the traffic actually looks like ICMP (not SSH) is the point.
ptunnel-ng session statistics (I/O, packet counts, loss %) are a quick way to confirm the tunnel is functioning.
My Notes / To Work On

QUESTION 1
Using the concepts taught thus far, connect to the target and establish an ICMP tunnel. Pivot to the DC (172.16.5.19, victor:pass@123) and submit the contents of C:\Users\victor\Downloads\flag.txt as the answer.

> git clone https://github.com/utoni/ptunnel-ng.git
> cd ptunnel-ng/
> sudo ./autogen.sh

> scp -r ptunnel-ng ubuntu@10.129.45.223:~/

ubuntu@WEB01:~$ cd ptunnel-ng/
ubuntu@WEB01:~/ptunnel-ng$ cd src
ubuntu@WEB01:~/ptunnel-ng/src$ 

(the tool did not work)

so i did this inside
>  ssh -D 9050 ubuntu@10.129.247.61
> proxychains4 xfreerdp3 /v:172.16.5.19 /u:victor  /p:'pass@123'
Answer: N3Tw0rkTunnelV1sion!