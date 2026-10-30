AD Enumeration & Attacks — External Recon & Enumeration Principles
Study notes from "External Recon and Enumeration Principles." Covers why/what/where/how of external recon, plus the overarching enumeration mindset, worked against the inlanefreight.com example.
Why do external recon first
• Validates what the client told you in the scoping document.
• Confirms you're acting within the correct scope when working remotely.
• Surfaces publicly available info that could affect the test — e.g. leaked credentials.
• Goal: get the lay of the land before going hands-on — from a simple username format on the company site up to scanning GitHub for leaked creds or hunting documents for intranet links.
What we're looking for
Data point
What it covers
IP space
ASN, netblocks, cloud presence/hosting providers, DNS records
Domain information
Domain admin, subdomains, public-facing services (mail, DNS, web, VPN), visible defenses (SIEM/AV/IPS/IDS)
Schema format
Email/AD username formats, password policies — builds a valid username list for spraying/stuffing/brute force
Data disclosures
Public files (.pdf, .ppt, .docx, .xlsx) revealing intranet listings, user metadata, shares, leaked creds in repos, etc.
Breach data
Publicly released usernames/passwords/other info useful for a foothold
Where to look
Resource
Examples
ASN / IP registrars
IANA, ARIN (Americas), RIPE (Europe), Hurricane Electric BGP Toolkit
Domain registrars & DNS
Domaintools, PTRArchive, ICANN, manual DNS queries (e.g. against 8.8.8.8)
Social media
LinkedIn, Twitter, Facebook, regional sites, news articles
Public company websites
News, embedded docs, About Us / Contact Us pages
Cloud & dev storage
GitHub, AWS S3 buckets, Azure Blob storage, Google dorks
Breach data sources
HaveIBeenPwned (corporate emails in breaches), Dehashed (cleartext/hashed creds to crack or test against AD-auth portals: Citrix, RDS, OWA, O365, VPN, VMware Horizon, custom apps)
Address space & scope-safety notes
• BGP Toolkit (Hurricane Electric): look up address blocks/ASN for a domain or IP.
• Large orgs often self-host and have their own ASN; smaller orgs usually sit on shared infra (Cloudflare, GCP, AWS, Azure).
• Critical scope risk: on shared/3rd-party infra, you only have authorization for the client — not the host/provider or co-tenants. Hitting the wrong shared infra can mean testing someone you have no agreement with.
• Clarify self-hosted vs. 3rd-party-managed infra during scoping, and get it explicitly documented.
• Some providers require prior written approval to test (varies by provider); e.g. AWS has specific self-service testing guidelines for some services, Oracle requires a Cloud Security Testing Notification. These approvals are handled by management/legal/contracts — escalate rather than guess if in doubt.
DNS recon
• Good for scope validation and finding reachable hosts the client didn't disclose.
• Tools: domaintools, viewdns.info — DNS resolution, DNSSEC testing, accessibility in restricted countries, reverse IP/whois/MX/NS lookups.
• Out-of-scope hosts found this way can be brought back to the client to ask about adding to scope.
• In-scope IPs hosting undisclosed subdomains are fair game even if not explicitly listed.
Public data mining
• Job postings (LinkedIn, Indeed, Glassdoor) can reveal software/versions in use — e.g. a SharePoint Admin listing implying SharePoint 2013/2016 still in use (possible in-place-upgrade vulnerabilities).
• Company websites: contact emails, phone numbers, org charts, published docs — docs often link to intranet/internal infra.
• Leaked dev data: GitHub, cloud storage, etc. can unintentionally expose hardcoded creds/notes. Tools: Trufflehog, sites like Greyhat Warfare. A developer credential leak can skip hours/days of spraying and may carry elevated privileges.
• Related deeper-dive modules: Footprinting, and OSINT: Corporate Recon.
Overarching enumeration principles
• Goal: find every possible avenue toward a foothold.
• Enumeration is iterative — repeated throughout the engagement, not a one-time pass.
• Process: start passive, wide in scope → narrow down → exhaust passive recon → move into active enumeration.
Worked example: inlanefreight.com
1. ASN/IP & domain data (BGP.he.net)
• IP: 134.209.24.248
• Mail server: mail1.inlanefreight.com
• Nameservers: NS1.inlanefreight.com, NS2.inlanefreight.com
• Inlanefreight is small — as expected, no dedicated ASN found.
2. Validate with viewdns.info
• Reverse IP lookup confirmed the IP matched.
3. Resolve nameservers directly
nslookup ns1.inlanefreight.com → 178.128.39.165
nslookup ns2.inlanefreight.com → 206.189.119.186
• New IPs found — but confirm scope before testing them. In this case, the actual IPs were out of scope for scanning, though passive browsing of any hosted sites was still fair game.
4. Social media — skipped (fictitious company, no real presence); in a real engagement, check LinkedIn/Twitter/Instagram/Facebook here.
5. Google dorking for files
• filetype:pdf inurl:inlanefreight.com → found a "corporate goals and strategy" PDF.
• Always save a copy locally + note where it was found as soon as it's discovered.
6. Google dorking for emails
• intext:"@inlanefreight.com" inurl:inlanefreight.com → found a staff contact page with names/emails.
• Revealed the email naming convention: first.last — useful for spraying/username lists and (if in scope) social engineering.
7. Username harvesting
• linkedin2username: scrapes a company LinkedIn page to generate username mashups (flast, first.last, f.last, etc.).
8. Credential hunting
• Dehashed: searches breach data for cleartext passwords/hashes tied to corporate emails (via site or API script).
• Old breached passwords often don't work directly, but occasionally do — and either way it builds a solid user list for spraying.
Key takeaway
• Much of internal AD enumeration (and many attacks) can be done with just a single set of low-privilege domain user credentials — external recon's real payoff is often just getting that first valid credential, frequently via a wordlist built from Google dorking, LinkedIn scraping, and Dehashed results, then a targeted internal password spray.
Follow-ups / things to revisit
[ ] Practice BGP Toolkit + viewdns.info workflow on a safe target to get comfortable with the flow
[ ] Build a personal library of useful Google dorks for file/email discovery
[ ] Try linkedin2username and Dehashed workflows hands-on (lab/safe data only)
[ ] Review AWS/Oracle/other cloud provider pentest pre-approval requirements before any real engagement touches cloud-hosted infra
[ ] Internalize the scope-check habit: always confirm an IP/host is in-scope before acting on it, even passively found ones

Question 1
While looking at inlanefreights public records; A flag can be seen. Find the flag and submit it. ( format == HTB{******} )
>  nslookup -type=TXT inlanefreight.com