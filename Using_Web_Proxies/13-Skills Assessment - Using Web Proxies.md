Skills Assessment - Using Web Proxies

We are performing internal penetration testing for a local company. As you come across their internal web applications, you are presented with different situations where Burp/ZAP may be helpful. Read each of the scenarios in the questions below, and determine the features that would be the most useful for each case. Then, use it to help you in reaching the specified goal.

Question 1
The /lucky.php page has a button that appears to be disabled. Try to enable the button, and then click it to get the flag.
'HTB{d154bl3d_bu770n5_w0n7_570p_m3}'

Question 2
The /admin.php page uses a cookie that has been encoded multiple times. Try to decode the cookie until you get a value with 31-characters. Submit the value as the answer.
"3dac93b8cd250aa8c1a36fffc79a17a"

Question 3
Once you decode the cookie, you will notice that it is only 31 characters long, which appears to be an md5 hash missing its last character. So, try to fuzz the last character of the decoded md5 cookie with all alpha-numeric characters, while encoding each request with the encoding methods you identified above. (You may use the "alphanum-case.txt" wordlist from Seclist for the payload)
'HTB{burp_1n7rud3r_n1nj4!}'

Question 4
You are using the 'auxiliary/scanner/http/coldfusion_locale_traversal' tool within Metasploit, but it is not working properly for you. You decide to capture the request sent by Metasploit so you can manually verify it and repeat it. Once you capture the request, what is the 'XXXXX' directory being called in '/XXXXX/administrator/..'?

msf > use auxiliary/scanner/http/coldfusion_locale_traversal
msf auxiliary(scanner/http/coldfusion_locale_traversal) > set RHOSTS http://154.57.164.81:41047/admin.php
RHOSTS => http://154.57.164.81:41047/admin.php
msf auxiliary(scanner/http/coldfusion_locale_traversal) > set PROXIES HTTP:127.0.0.1:8080
PROXIES => HTTP:127.0.0.1:8080
msf auxiliary(scanner/http/coldfusion_locale_traversal) > show options
msf auxiliary(scanner/http/coldfusion_locale_traversal) > run
[*] Scanned 1 of 1 hosts (100% complete)

GET /CFIDE/administrator/index.cfm HTTP/1.1
Host: 154.57.164.81:41047
"CFIDE"
    