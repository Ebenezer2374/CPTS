AD Enumeration & Attacks — Scenario & Scoping Notes
Study notes from the "Scenario" section — the engagement setup for the module's skills assessment against Inlanefreight.
The scenario
• Role: Penetration Tester working for CAT-5 Security, now running an assessment solo after shadowing the team on prior engagements.
• Tasking email from Jack Smith, Red Team Lead at Cat-5 Security LLC, assigning an assessment against Inlanefreight.
• Required tasks: domain enumeration, credential discovery, lateral movement, privilege escalation, and acquiring Domain Admin credentials. Findings guide further actions.
• Module's final assessment = two internal penetration tests against Inlanefreight:
    1. Starting from an external breach position.
    2. Starting from an attack box already inside the internal network (a common client request).
• Completing both skills assessments = demonstrating the scoping document's goals: solid grasp of automated + manual AD enumeration/attack concepts, broad tool familiarity, and the ability to interpret AD data to make assessment decisions.
Scoping document — in scope
Range/Domain
Description
INLANEFREIGHT.LOCAL
Customer domain — includes AD and web services
LOGISTICS.INLANEFREIGHT.LOCAL
Customer subdomain
FREIGHTLOGISTICS.LOCAL
Subsidiary company owned by Inlanefreight; external forest trust with INLANEFREIGHT.LOCAL
172.16.5.0/23
In-scope internal subnet
Out of scope
• Any other subdomains of INLANEFREIGHT.LOCAL
• Any subdomains of FREIGHTLOGISTICS.LOCAL
• Phishing or social engineering attacks
• Any IPs/domains/subdomains not explicitly listed above
• Any attacks against the real-world inlanefreight.com site beyond passive enumeration
Authorized methods
External information gathering (passive only)
• Conducted from an anonymous internet perspective, with no advance info beyond the scoping doc.
• Goal: surface public info (OSINT) that could assist the internal test.
• No active enumeration, port scanning, or attacks against internet-facing "real-world" IPs or https://www.inlanefreight.com.
Internal testing
• Simulates an untrusted insider perspective — starts from an anonymous position on the internal network.
• Goal chain: obtain domain user creds → enumerate the internal domain → gain a foothold → move laterally/vertically → compromise all in-scope internal domains.
• Must not intentionally interrupt computer systems or network operations.
Password testing
• Captured/provided password files may be loaded onto offline workstations for decryption.
• Captured files or decrypted passwords must never be shown to anyone not officially on the assessment.
• All data stored securely on Cat-5-owned/approved systems, retained per the official contract terms.
Why this matters
• This is deliberate practice reading real-world-style documentation — scoping documents and Rules of Engagement (RoE) are standard artifacts on every real offensive engagement.
• Good habit to build now: always map tasks back to what's explicitly in scope/out of scope before acting.
Follow-ups / things to revisit
[ ] Before starting any test, re-check actions against the in-scope/out-of-scope tables above
[ ] Review how an external forest trust (FREIGHTLOGISTICS.LOCAL ↔ INLANEFREIGHT.LOCAL) could be abused once inside
[ ] Keep notes on OSINT sources used during the passive external phase, separate from internal findings
[ ] Note any password files/creds handling steps to make sure they align with the confidentiality terms above