HTB Academy, CPTS path. Quick-reference summary of the "Proxying Tools" section of the Web Proxies module.
1. Goal
• Intercept web requests made by command-line tools and thick client applications, not just browsers.
• This gives transparency into what those tools send and receive, and lets you use every proxy feature you used on web apps (intercept, modify, repeat, history).
• To do this, set the tool's proxy to the web proxy: http://127.0.0.1:8080.
• Each tool sets its proxy differently, so you may need to look up the method for each one.
• Burp or ZAP both work. The setup is the same.
Note: proxying tools usually slows them down. Only proxy a tool when you need to investigate its requests, not for normal use.
2. Proxychains
• A Linux tool that routes all traffic from any command-line tool through a proxy you specify.
• The simplest and easiest way to send command-line tool traffic through Burp or ZAP.
Setup
Edit /etc/proxychains.conf:
1. Comment out the final line (the default socks4 127.0.0.1 9050).
2. Add a line pointing to your web proxy at the end of the file.
#socks4         127.0.0.1 9050
http 127.0.0.1 8080
Usage
• Use the -q option for quiet mode. It suppresses connection information in the console, so you see only the proxied tool's output.
• Example with cURL against the target:
proxychains -q curl http://SERVER_IP:PORT
• The page HTML comes back in the terminal, and the request shows up in the proxy's history (Burp in the lesson).
3. Metasploit
• Proxying Metasploit modules helps you investigate and debug them.
• Use the set PROXIES option on any module.
Example: robots_txt scanner
msfconsole
use auxiliary/scanner/http/robots_txt
set PROXIES HTTP:127.0.0.1:8080
set RHOST SERVER_IP
set RPORT PORT
run
• Output ends with the scan completing (1 of 1 hosts scanned).
• Check the proxy history to see all requests the module sent.
• The same method works for other scanners, exploits and features in Metasploit.
4. Proxychains vs. Metasploit: Comparison

Proxychains
Metasploit
Applies to
Any command-line tool
Metasploit modules
Where to configure
/etc/proxychains.conf
Module option PROXIES
Proxy value
http 127.0.0.1 8080
HTTP:127.0.0.1:8080
How to run
proxychains -q <command>
Run the module normally after setting the option
Best for
Quickly proxying curl and similar tools
Debugging scanners and exploits
5. Other Tools
• The same idea applies to scripts, thick clients and other tools: set each tool's proxy to your web proxy.
• You can then examine exactly what they send and receive, and repeat and modify their requests during a web app pentest.
6. Quick Reference
Item
Value
Proxy address
http://127.0.0.1:8080
Proxychains config file
/etc/proxychains.conf
Proxychains config line
http 127.0.0.1 8080
Proxychains quiet flag
-q
Metasploit proxy option
set PROXIES HTTP:127.0.0.1:8080
7. Key Takeaways
1. Any tool can be proxied if you point its proxy setting at your web proxy.
2. Proxychains is the easiest method for command-line tools: edit the config, then run with -q.
3. In Metasploit, use set PROXIES per module.
4. Proxying slows tools down, so enable it only when you need to inspect requests.
5. Once proxied, tool traffic gets the same features as browser traffic: history, repeat and modify.
8. Quick Review Questions
• Why proxy command-line tools and thick clients through Burp or ZAP?
• Which file do you edit to configure Proxychains, and what do you change?
• What does the -q option do?
• What is the syntax for setting a proxy in a Metasploit module?
• Why shouldn't you proxy tools all the time?

QUESTION 1
Try running 'auxiliary/scanner/http/http_put' in Metasploit on any website, while routing the traffic through Burp. Once you view the requests sent, what is the last line in the request?
> msfconsole
msf > use auxiliary/scanner/http/http_put
[*] Setting default action PUT - view all 2 actions with the show actions command
msf auxiliary(scanner/http/http_put) > show options
msf auxiliary(scanner/http/http_put) > set PROXIES HTTP:127.0.0.1:8080
PROXIES => HTTP:127.0.0.1:8080
msf auxiliary(scanner/http/http_put) > set RHOSTS hackthebox.com
RHOSTS => hackthebox.com
msf auxiliary(scanner/http/http_put) > run
[-] hackthebox.com: File doesn't seem to exist. The upload probably failed
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed

ON BURP SUITE
PUT /msf_http_put_test.txt HTTP/1.1
Host: hackthebox.com
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 14_7_2) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.4.1 Safari/605.1.15
Content-Type: text/plain
Content-Length: 13
Connection: keep-alive

msf test file
Answer: msf test file