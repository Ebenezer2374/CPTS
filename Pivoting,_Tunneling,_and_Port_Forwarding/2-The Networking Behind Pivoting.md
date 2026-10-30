The Networking Behind Pivoting
HTB Academy CPTS path, module notes for Ebenezer (Pivoting, Tunneling, and Port Forwarding)
Why This Section Matters
To pivot successfully you need a solid grasp of a few core networking concepts. Pivoting opportunities depend on which networks a compromised host can reach, and that is revealed by its IP addresses, NICs, routing table and ports.
IP Addressing and NICs
• Every computer on a network needs an IP address; without one it is not on a network.
• IPs are assigned in software, usually automatically by a DHCP server, or statically.
• Static assignment is common for: servers, routers, switch virtual interfaces, printers, and any device providing critical services.
• The IP is assigned to a NIC (Network Interface Controller, also called Network Interface Card or Network Adapter).
• A computer can have multiple NICs (physical and virtual), so multiple IPs, so it can talk to multiple networks.
• Always check for additional NICs on a compromised host: ifconfig (Linux/macOS) and ipconfig (Windows).
Reading ifconfig output (Linux)
Interface
Meaning
eth0
Public IP in the example (134.122.100.200), publicly routable, internet-facing
eth1
Private IP in the example (10.106.0.172), internal network
lo
Loopback (127.0.0.1)
tun0
Tunnel interface, shows a VPN is active (e.g. HTB VPN via Pwnbox or your own attack host)
• Each interface shows addressing info plus traffic statistics (RX/TX).
• HTB lab networks are not reachable without the tunnel. The VPN encrypts traffic and creates a tunnel over a public network (often the Internet), through NAT on a public-facing appliance, into the internal/private network.
• Public IPs are routed by ISPs over the Internet; seen on directly internet-facing devices, commonly in DMZs.
• Private IPs are routable inside internal networks but not over the public Internet.
• To communicate over the Internet, at least one interface on the network appliance must have a public IP. NAT translates private IPs to public IPs.
Reading ipconfig output (Windows)
• A system can have several adapters while only one has addresses assigned (others show "Media disconnected").
• Dual-stack: an adapter can have both IPv4 and IPv6 so resources are reachable over either.
• This module focuses on IPv4, still the most common in enterprise LANs.
Subnet Mask and Default Gateway
• Every IPv4 address has a subnet mask. Analogy: IP is like a phone number, the mask is like the area code. It defines the network portion and host portion of the address.
• Traffic destined for a different network goes to the default gateway, usually a NIC on the router for that LAN.
• On an engagement, document as much IP addressing information as possible, since it shows which networks a host can reach.
Routing
• Technically any computer can act as a router, not only the device that connects you to the Internet.
• Some module challenges require making a pivot host route traffic to another network. One way is AutoRoute, which gives the attack box routes to target networks reachable through a pivot host.
• A defining feature of a router is its routing table, used to forward traffic based on destination IP.
• View it with netstat -r or ip route.
Reading the routing table (Pwnbox example)
• Columns: Destination, Gateway, Genmask, Flags, MSS, Window, irtt, Iface.
• Before a packet leaves, the routing table decides which gateway and which NIC (Iface) to use. For example, traffic to 10.129.10.25 would go out tun0 via gateway 10.10.14.1.
• Pwnbox is not using routing protocols (EIGRP, OSPF, BGP). It learned routes from its directly connected interfaces (eth0, eth1, tun0).
• Dedicated routers learn routes through a mix of static routes, dynamic routing protocols, and directly connected interfaces.
• Traffic for networks not in the table goes to the default route, also called the default gateway or gateway of last resort.
• When hunting for pivots, check the host's routing table to see which networks you can reach, or which routes you may need to add.
Protocols, Services and Ports
• Protocols are the rules governing network communication.
• Ports are logical, software-assigned identifiers for applications. An IP identifies a computer; an open port on that IP identifies an application you may be able to connect to.
• Connecting to ports a device is already listening on can let you use ports and protocols permitted through the firewall to gain a foothold.
• Example: a web server on HTTP (port 80) cannot block inbound port 80 without breaking the website, so that same path is often a way in.
• Remember the source port generated on the client side to track established connections.
• Stay mindful of which ports your payloads use so they connect back to the intended listeners.
Quick Command Reference
Command
Use
ifconfig
List NICs and IPs (Linux/macOS)
ipconfig
List adapters and IPs (Windows)
netstat -r
Show routing table
ip route
Show routing table (Linux)
Key Takeaways
1. Multiple NICs on a host mean multiple reachable networks, which means pivot potential.
2. A tun0 interface means a VPN tunnel is up; HTB labs need it.
3. Public IPs are internet-routable; private IPs are internal only; NAT bridges the two.
4. The subnet mask splits network and host; off-network traffic goes to the default gateway.
5. The routing table tells you where traffic goes and what routes you may need to add on a pivot.
6. Ports on a pivot or target are how you slip through firewalls, and your payload ports must match your listeners.
Author's Tip (LTNB0B)
Practice many pivoting methods creatively, and draw out the network topology with a diagramming tool such as Draw.io. It helps find pivot opportunities and doubles as documentation. The module gets harder gradually with multi-host networks to practice on. For deeper review, see the module Introduction to Networking.
My Notes / To Work On
• 

Question 1
Reference the Using ifconfig output in the section reading. Which NIC is assigned a public IP address?
eth0

Question 2
Reference the Routing Table on Pwnbox output shown in the section reading. If a packet is destined for a host with the IP address of 10.129.10.25, out of which NIC will the packet be forwarded?
tun0

Question 3
Reference the Routing Table on Pwnbox output shown in the section reading. If a packet is destined for www.hackthebox.com what is the IP address of the gateway it will be sent to?
178.62.64.1