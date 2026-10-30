SSH for Windows: plink.exe

HTB Academy CPTS path, module notes for Ebenezer (Pivoting, Tunneling, and Port Forwarding)

What Plink Is

Plink (PuTTY Link) is a Windows command-line SSH tool bundled with the PuTTY package. Like SSH on Linux, it can create dynamic port forwards and SOCKS proxies.

Windows had no native SSH client before late 2018, so sysadmins commonly installed PuTTY (and therefore Plink) to connect to other hosts.
This makes Plink a strong living-off-the-land option: on an older or already-locked-down Windows host, PuTTY/Plink may already be present (or findable on a file share), avoiding the need to pull your own tools onto the host and reducing detection risk.
When It's Useful
Pivoting from a compromised Windows host — on an engagement, if you land on a moderately locked-down Windows box and PuTTY/Plink is already there (or available via file share), you can use it to pivot without introducing new tooling.
Windows as your primary attack host — if you're operating from a Windows-based attack machine instead of Linux, Plink fills the same role SSH does on Linux.
Using Plink for Dynamic Port Forwarding
plink -ssh -D 9050 ubuntu@10.129.15.50
Starts an SSH session from the Windows attack host to the Ubuntu pivot (10.129.15.50).
-D 9050 sets up dynamic port forwarding: Plink starts listening locally on port 9050, mirroring SSH's -D flag on Linux.
Routing Windows Tools Through the Tunnel: Proxifier

Proxifier is a Windows tool that tunnels desktop client applications' traffic through a SOCKS or HTTPS proxy, and supports proxy chaining — it's the Windows-world equivalent of proxychains.

Setup
Create a Proxifier profile pointing at the SOCKS server Plink started: 127.0.0.1, port 9050.
With that configured, Windows GUI tools can be routed through the tunnel. Example: launch mstsc.exe (Remote Desktop Connection) directly to start an RDP session with a Windows target reachable only through the pivot.
Quick Command Reference
Command	Purpose
plink -ssh -D <local_port> user@pivot_ip	Start a dynamic port forward / SOCKS proxy from a Windows host via SSH
Key Takeaways
Plink is functionally SSH's -D dynamic forwarding, but for Windows — same concept, different binary.
It's especially valuable as a living-off-the-land technique: using tools already present on a host (PuTTY/Plink) instead of introducing new ones.
Proxifier is the Windows counterpart to proxychains — it routes individual desktop applications (like mstsc.exe) through the SOCKS proxy Plink creates.
Worth practicing this technique from a Windows-based attack host as an alternative path through the module's labs.
When spinning up a target for practice, allow 3–5 minutes for the lab environment to finish configuring before connecting.
My Notes / To Work On