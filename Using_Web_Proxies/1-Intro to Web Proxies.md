Intro to Web Proxies: Study Notes
HTB Academy, CPTS path. Quick-reference summary of the module introduction.
1. Why Web Proxies Matter
• Modern web and mobile apps constantly talk to back-end servers, sending and receiving data and processing it on the user's device (browser or phone).
• Because apps rely so heavily on back ends, testing and securing the back end is increasingly important.
• Testing web requests to back-end servers is the bulk of Web Application Penetration Testing, and the concepts apply to both web and mobile apps.
• To capture and manipulate that traffic, we need a web proxy.
2. What Is a Web Proxy?
• A specialized tool placed between the browser/mobile app and the back-end server.
• Captures and shows all web requests passing between both ends, so it acts as a man-in-the-middle (MITM) tool.
• Works mainly with web ports such as HTTP/80 and HTTPS/443 (not limited to these).
• Lets us intercept a request, modify its data, and observe how the server handles it. This is an essential part of any web pentest.
• Far simpler for capturing and replaying requests than earlier CLI-based tools.
• Considered one of the most essential tools for any web pentester.
Web Proxy vs. Wireshark

Web Proxy
Wireshark (network sniffer)
Scope
Mainly web ports (HTTP/HTTPS)
All local traffic on the network
Main use
Capture, modify and replay web requests
Analyze whatever passes through the network
3. Uses of Web Proxies
Primary use: capturing and replaying HTTP requests. Other uses:
• Web application vulnerability scanning
• Web fuzzing
• Web crawling
• Web application mapping
• Web request analysis
• Web configuration testing
• Code reviews
Module scope: no specific web attacks are taught here (other HTB web modules cover those). The module covers how to use proxies and features, and notes which attacks need which feature.
4. Burp Suite
• Most common web proxy for web pentesting (pronounced "Burp Sweet").
• Strong user interface and a built-in Chromium browser.
• Community (free) version is extremely powerful and enough for most pentesters.
• Pro/Enterprise (paid) only features:
    ◦ Active web app scanner
    ◦ Fast Burp Intruder
    ◦ Ability to load certain Burp extensions
• Most features in this module work in the free version; some Pro features (e.g. Active Scanner) are touched on.
• Tip: an educational or business email address can be used to apply for a free trial of Burp Pro, useful for following the Pro-only parts.
5. OWASP ZAP (Zed Attack Proxy)
• Free, open-source project started by OWASP and maintained by the community.
• No paid-only features, and no throttling or scan limits that a subscription would lift.
• Growing quickly and gaining market recognition as the leading open-source web proxy.
• Community keeps adding features that were previously Burp Pro-only.
• Has certain strengths over Burp (covered later in the module).
6. Burp vs. ZAP: Which to Use?

Burp Suite
OWASP ZAP
Cost
Free community edition, paid Pro/Enterprise
Fully free
Licensing
Commercial
Open source
Limits
Some features and speed locked behind Pro
No throttling or paid tiers
Best when
You need a mature solution for advanced or corporate pentests
You want a completely open and free workflow
• Learning both is quite similar, and gives options for every situation.
• Pick whichever suits the engagement. Switch to ZAP if Burp Pro isn't worth paying for, or to Burp Pro when its features justify the cost.
7. Key Takeaways
1. Web proxies are MITM tools sitting between client and back end, focused on HTTP/HTTPS.
2. Core skill: intercept, modify, replay requests and study the server's response.
3. They also support scanning, fuzzing, crawling, mapping and more.
4. Burp Suite (free + Pro) and ZAP (fully free, open source) are the two tools to master.
5. Proxies differ from Wireshark: they handle web traffic specifically, not all network traffic.
8. Quick Review Questions
• What does it mean that a web proxy acts as a MITM tool?
• How does a web proxy differ from Wireshark?
• Name three Burp Pro-only features.
• Why might a tester choose ZAP over Burp?
• Which ports do web proxies mainly operate on?