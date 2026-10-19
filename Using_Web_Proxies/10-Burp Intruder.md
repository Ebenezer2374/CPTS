Burp Intruder: Study Notes
HTB Academy, CPTS path. Quick-reference summary of the "Burp Intruder" section of the Web Proxies module.
1. Overview
• Burp and ZAP both include web fuzzers and web scanners, two of the most important extras beyond the proxy.
• The built-in fuzzers act as fuzzing, enumeration and brute-forcing tools, and can replace CLI fuzzers like ffuf, dirbuster, gobuster and wfuzz.
• Burp Intruder can fuzz pages, directories, sub-domains, parameters, parameter values and more. It is much more advanced than most CLI fuzzers.
Community vs. Pro speed

Community (free)
Pro
Speed
Throttled to 1 request/second
Unlimited, can rival common fuzzers
Best for
Short queries only
Large fuzzing and brute-forcing jobs
• CLI fuzzers can usually reach up to 10k requests/second, so free Intruder is very slow by comparison.
2. Target
1. Start Burp and the pre-configured browser, then visit the target web app.
2. In Proxy > HTTP history, find the request.
3. Right-click it > Send to Intruder, or press CTRL+I.
4. Open Intruder by clicking its tab or pressing CTRL+SHIFT+I.
• The Target box shows the host and port, filled in from the request you sent.
3. Positions
• Positions is where you place the payload position pointer: the spot where wordlist entries are inserted and iterated over.
• Demo: directory fuzzing, similar to ffuf or gobuster.
    ◦ Fuzz in GET /DIRECTORY/. An existing page returns 200 OK, otherwise 404 NOT FOUND.
    ◦ Mark DIRECTORY as the payload position by wrapping it in § symbols, or by selecting the word and clicking Add §.
• Attack type used: Sniper (one payload position).
Note: keep the extra two blank lines at the end of the request, or the server may return an error.
4. Payloads
Four things to configure:
1. Payload Position and Payload Type
2. Payload Configuration
3. Payload Processing
4. Payload Encoding
4.1 Payload Position and Payload Type
• The payload set number depends on the attack type and number of positions.
• With Sniper and one position, choose 1 - DIRECTORY.
• With Cluster Bomb and several positions, you get several payload sets, each with its own options.
Common payload types:
Type
What it does
Simple List
Basic type. You supply a wordlist and Intruder iterates over each line
Runtime file
Like Simple List, but loads line by line as the attack runs, saving memory
Character Substitution
You give characters and replacements, and Intruder tries all permutations
• Many other payload types exist, and some build custom wordlists for each attack.
• This demo uses Simple List.
4.2 Payload Configuration
• For Simple List, create or load a wordlist:
    ◦ Add: type items manually to build the list on the fly.
    ◦ Load: pick a file (the more common option).
• Demo wordlist: /opt/useful/seclists/Discovery/Web-Content/common.txt.
• You can add more wordlists or manual items, and they are appended to the same list. This lets you combine lists or build custom ones.
• Burp Pro also offers built-in lists via Add from list.
Tip: for a very large wordlist, use Runtime file instead of Simple List so Burp doesn't load the whole list into memory.
4.3 Payload Processing
• Applies rules over the loaded wordlist, for example adding an extension to each item or filtering by criteria.
• Demo rule: skip lines that start with a ..
    1. Click Add.
    2. Choose Skip if matches regex.
    3. Enter the regex: ^\..*$
4.4 Payload Encoding
• Lets you enable or disable URL-encoding of payloads.
• The demo leaves it enabled.
5. Settings
• Number of retries on network failure and Pause before retry: set both to 0 in the demo.
• Grep - Match: flags requests based on their responses.
    1. Enable it and click Clear to remove the default list.
    2. Type 200 OK and click Add.
    3. Disable Exclude HTTP headers, since the status line is in the header.
• Grep - Extract: shows only a chosen part of long responses. Not needed here, since we only care about the 200 OK status.
• Resource Pool (right-hand side tab): controls how much network resource Intruder uses. Useful for very large attacks. The demo keeps the default.
6. Running the Attack
1. Click Start Attack. On Community it is slow for long wordlists.
2. Lines starting with . are skipped, thanks to the processing rule.
3. Sort results by the 200 OK column, Status, or Length.
4. Most results show status 404 (length 458). One shows status 200 (length 244) and is flagged: /admin/.
5. Manually visit http://SERVER_IP:PORT/admin/ to confirm it exists.
7. Other Uses
• Brute-forcing passwords.
• Fuzzing PHP parameters and other parameters.
• Password spraying against apps with Active Directory authentication, such as:
    ◦ Outlook Web Access (OWA)
    ◦ SSL VPN portals
    ◦ Remote Desktop Services (RDS)
    ◦ Citrix
    ◦ custom web apps using AD auth
• Because free Intruder is so throttled, the next section covers ZAP's fuzzer, which has no paid tier.
8. Quick Reference
Task
How
Send request to Intruder
CTRL+I
Jump to Intruder
CTRL+SHIFT+I
Mark payload position
Wrap in § or click Add §
Skip lines starting with .
Skip if matches regex: ^\..*$
Flag successful pages
Grep - Match: 200 OK, with Exclude HTTP headers off
Find the hit
Sort by the 200 OK column, Status or Length
9. Key Takeaways
1. Intruder is Burp's fuzzer, an alternative to ffuf, gobuster, dirbuster and wfuzz.
2. Community is capped at 1 request/second, so use it only for short jobs. Pro is unlimited.
3. Workflow: Target, Positions (§), Payloads, Settings, Start Attack.
4. Keep the two trailing blank lines in the request.
5. Use Runtime file for big wordlists and Simple List for small ones.
6. Payload Processing shapes the wordlist (skip, add extensions, filter).
7. Grep - Match on 200 OK surfaces valid pages quickly.
8. Always verify hits manually.
9. Intruder also handles password brute-forcing and AD password spraying.
10. Quick Review Questions
• Why is free Burp Intruder impractical for large wordlists?
• How do you mark a payload position?
• Why must the two blank lines stay at the end of the request?
• When should you use Runtime file instead of Simple List?
• What does the regex ^\..*$ do in a payload processing rule?
• Why disable Exclude HTTP headers when using Grep - Match for 200 OK?
• Which directory did the demo attack find?
Question 1
Use Burp Intruder to fuzz for '.html' files under the /admin directory, to find a file containing the flag.
GET /admin/2010.html HTTP/1.1
Host: 154.57.164.64:33089
HTB{burp_1n7rud3r_fuzz3r!}