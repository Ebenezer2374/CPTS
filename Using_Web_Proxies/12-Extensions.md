HTB Academy, CPTS path. Quick-reference summary of the "Extensions" section and closing thoughts of the Web Proxies module.
1. Overview
• Both Burp and ZAP support extensions, built by the community for everyone to use.
• Extensions can perform specific actions on captured requests or add new features, such as decoding and beautifying code.

Burp
ZAP
Extension system
Extensions feature
Add-ons
Where to get them
BApp Store
ZAP Marketplace
2. Burp: BApp Store
Finding extensions
• Go to the Extensions tab, then the BApp Store sub-tab.
• Sort by Popularity to see which ones users find most useful.
• Note: some extensions are Pro-only. Most are available to everyone.
Installing an extension
• Select the extension and install it. The demo uses Decoder Improved.
• Note: some extensions need components that aren't installed by default on Linux, macOS or Windows, such as Jython. Install these first.
• After installing, the extension adds its own tab in Burp.
• Each extension works differently. Read its documentation in the BApp Store or its GitHub page to learn how to use it.
Demo: Decoder Improved
• Works like Burp's built-in Decoder, but with many more encoders.
• Example: input text and choose Hash With > MD5 to hash it.
• Supports other encodings and hashing too, plus features like tabs, Unicode support and a hex editor.
Extensions worth checking out
Category
Extensions
Scanning and vulnerability checks
Active Scan++, Additional Scanner Checks, Backslash Powered Scanner, J2EEScan, Software Vulnerability Scanner, Java Deserialization Scanner, PHP Object Injection Check, CSRF Scanner, CMS Scanner, Error Message Checks
Cloud and infrastructure
AWS Security Checks, Cloud Storage Tester
Code and JavaScript analysis
.NET Beautifier, JavaScript Security, Retire.JS, JS Link Finder, Detect Dynamic JS
Headers and policies
Headers Analyzer, CSP Auditor, Random IP Address Header, HTML5 Auditor
Access and authorization
Autorize
Reporting and other
Software Version Reporter, Wsdler, C02
3. ZAP: Marketplace
Accessing it
• Click the Manage Add-ons button, then open the Marketplace tab.
Add-on maturity
Status
Meaning
Release
Should be stable to use
Beta / Alpha
May have issues
Demo: FuzzDB add-ons
• Install FuzzDB Files and FuzzDB Offensive. They add new wordlists and payloads to ZAP's fuzzer.
• They appear under File Fuzzers when you set up an attack.
• Example: for command injection fuzzing, use the OS command injection wordlist at fuzzdb > attack > os-cmd-execution (for example command_execution-unix.txt).
• Running the fuzzer on the ping exercise with this list exploited the target in various ways, with payloads like ;id and /usr/bin/id returning 200 OK.
• This is especially helpful against WAF-protected web applications.
• Exercise: repeat the fuzz on the first exercise in this module.
4. Burp vs. ZAP: Extensions Comparison

Burp
ZAP
Name
Extensions (BApp Store)
Add-ons (Marketplace)
Open it
Extensions > BApp Store
Manage Add-ons > Marketplace
Sorting and status
Sort by Popularity
Release vs. Beta/Alpha status
Pro-only items
Some extensions
None
Possible prerequisites
Jython and similar
Not mentioned
Demo used
Decoder Improved
FuzzDB Files and FuzzDB Offensive
5. Closing Thoughts
• The module compared Burp Suite (free and Pro) with the free, open-source ZAP.
• These tools are essential for web application security assessments, and are also useful for all offensive security practitioners, blue team members and developers.
• Next steps:
    ◦ Finish all the module's examples and exercises.
    ◦ Try web attack-focused boxes on the main Hack The Box platform.
    ◦ Work through other web application security modules in HTB Academy.
• Treat Burp and ZAP as must-haves in your toolbox, alongside Nmap, Hashcat, Wireshark, tcpdump, sqlmap, ffuf and Gobuster.
6. Key Takeaways
1. Extensions add features to Burp and ZAP and are community-built.
2. Burp uses the BApp Store. ZAP uses the Marketplace (Manage Add-ons).
3. Some Burp extensions are Pro-only and some need prerequisites like Jython.
4. In ZAP, prefer Release add-ons over Beta/Alpha for stability.
5. Decoder Improved adds extra encoders and hashing to Burp.
6. FuzzDB add-ons give ZAP's fuzzer more wordlists, including OS command injection payloads.
7. Read each extension's documentation or GitHub page before using it.
8. Keep practicing on HTB boxes and modules to build skill with both tools.
7. Quick Review Questions
• Where do you find Burp extensions? And ZAP add-ons?
• What might you need to install before some Burp extensions will work?
• What is the difference between Release and Beta/Alpha add-ons in ZAP?
• Which ZAP add-ons add new wordlists, and where do they appear?
• Why can FuzzDB's command injection list help against a WAF?
• Name three Burp extensions worth checking out.