Beyond This Module

HTB Academy CPTS path, module notes for Ebenezer (Pivoting, Tunneling, and Port Forwarding)

Real World Relevance
Pivoting, tunneling, port forwarding, and lateral movement are everyday tasks on real engagements — sometimes under direct supervision, sometimes independently, depending on skill level.
These actions directly influence teammates and senior testers, since joint assessments often build on each other's results.
Where these skills get used on an engagement
Using established tunnels/pivot points for further exploitation and lateral movement
Implanting persistence mechanisms in each subnet to maintain access
Running Command & Control (C2) inside and across enterprise environments
Using tunnels for security control bypass when bringing tools in or exfiltrating data

A solid grasp of networking fundamentals underlies all of this. If any concept in this module felt shaky, the Introduction to Networking module covers subnetting, layer 2–3 technologies, and addressing mechanisms as a foundation.

What's Next (Recommended Follow-On Modules)
Module	Why
Introduction to Active Directory	Builds toward enterprise pentesting with AD
Active Directory Enumeration and Attacks	Applies pivoting skills in an AD context
Shells and Payloads	Deeper understanding of payloads used in this module
Introduction to Web Applications	Clarifies the webserver-related shells/pivots content
File Upload Attacks	Same — reinforces webserver shell/pivot topics

Also worth doing: Starting Point on the main HTB platform, as a lower-stakes way to apply these skills.

Practice Opportunities
Boxes to Pwn (with IppSec walkthroughs)
Enterprise — IppSec walkthrough
Inception — IppSec walkthrough
Reddish — IppSec walkthrough (noted as "quite a challenge")

Even without solving a box solo, working through it via a walkthrough or video builds familiarity.

Pro Labs (large simulated corporate networks)
Dante — great for chaining pivoting skills with broader enterprise attack knowledge
RastaLabs — intermediate, rich in pivoting opportunities
Offshore — intermediate, same focus

Full list of HTB Pro Labs is linked from the module page.

Mini Pro Labs
Ascension — extreme-difficulty, features two separate AD domains, heavy on AD enumeration/attack practice.
Writers, Educators, and Blogs to Follow
0xdf — walkthroughs that tie tools/tactics/concepts into full attack paths
RastaMouse — Red-Teaming, C2 infrastructure, pivoting, payloads (also built a Pro Lab around these themes)
SpecterOps — a notable post on SSH tunneling and proxying over multiple protocols
HTB Blog — current threats and TTP how-tos
SANS — infosec content and webcasts, including one covering multiple pivoting tools
Plaintext's Pivoting Workshop — built by an HTB Academy Training Developer to prep for Cyber Apocalypse CTF 2022; recommended as engaging and durable reference material
Closing Thoughts (from the module)
Pivoting, Tunneling, and Port Forwarding are foundational skills every pentester should have.
From a defensive angle, knowing how to spot a compromised host being used as a pivot, or traffic being tunneled through a non-standard route, is just as critical.
My Notes / To Work On