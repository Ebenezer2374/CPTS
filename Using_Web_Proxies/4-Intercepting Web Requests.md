Intercepting Web Requests: Study Notes
HTB Academy, CPTS path. Quick-reference summary of the "Intercepting Web Requests" section of the Web Proxies module.
1. Goal
• Use the proxy to intercept HTTP requests from the target web app, change them, then forward them to their destination.
• An intercepted request hangs until you act on it (forward, drop, step or continue).
• This shows what data the app sends and how it responds to changes.
2. Intercepting Requests: Burp
• Go to Proxy > Intercept. Interception is on by default.
• Toggle it with the Intercept is on/off button.
• Workflow:
    1. Turn interception on.
    2. Open the pre-configured browser and visit the target.
    3. Return to Burp: the request is waiting for your action.
    4. Click Forward to send it.
• Drop discards the request instead.
• Note: the browser may generate other requests first, so you might see an unrelated request intercepted. Keep clicking Forward until you reach the request to your target IP.
3. Intercepting Requests: ZAP
• Interception is off by default. The top-bar button is green (requests pass through, nothing is intercepted).
• Toggle with the button or the shortcut CTRL+B.
• Workflow:
    1. Turn interception on.
    2. Open the pre-configured browser and revisit the target page.
    3. The request shows in the top-right pane.
    4. Click the step button (to the right of the red break button) to forward it.
ZAP HUD (Heads Up Display)
• Lets you control most main ZAP features from inside the pre-configured browser.
• Enable it with the HUD button at the end of the top menu bar.
• To turn on interception in the HUD: click the second button from the top on the left pane.
• Once you refresh the page or send a request, the HUD shows an HTTP Message dialog with three options:
Button
What it does
Best for
Step
Sends the request, lets you see its response, and breaks on the next request
Examining every step of a page's functionality
Continue
Sends the request and lets the remaining requests through
When you only care about one target request
Drop
Discards the request
Blocking a request entirely
• Note: the HUD may not work properly in some browser versions.
• Tip: the first time you use the ZAP pre-configured browser you get the HUD tutorial. If you miss it, click the configuration button (bottom right) and choose Take the HUD tutorial.
4. Burp vs. ZAP: Interception Comparison

Burp
ZAP
Default state
On
Off (green button)
Toggle
Proxy > Intercept button
Top-bar button or CTRL+B
Forward a request
Forward
Step (or HUD Step/Continue)
Discard a request
Drop
Drop (in HUD)
Intercepted request appears in
Intercept tab
Top-right pane or HUD dialog
5. Manipulating Intercepted Requests
Once intercepted, you can examine the request, edit anything, then send it. Common vulnerabilities tested this way:
• SQL injection
• Command injection
• Upload bypass
• Authentication bypass
• XSS
• XXE
• Error handling
• Deserialization
(Specific attacks are covered in other HTB web modules. This module focuses on how the proxy supports them.)
6. Worked Example: Command Injection via a Ping Page
Setup: a page with an IP field and a Ping button. Turn on interception, enter an IP, click Ping.
Intercepted request (key parts):
POST /ping HTTP/1.1
Host: <target-ip>:<port>
Content-Type: application/x-www-form-urlencoded
Content-Length: 4
...

ip=1
Key idea: the browser's front-end JavaScript only allows numbers in the IP field. But the proxy edits the request after the browser has validated it, so the front-end check is bypassed.
Attack steps:
1. Intercept the POST request to /ping.
2. Change the body from ip=1 to ip=;ls;.
3. Click Continue (ZAP) or Forward (Burp).
4. The response now shows the output of ls instead of the ping output. The listing included flag.txt, index.html, node_modules, package-lock.json, public and server.js.
Result: the command was injected, which proves the back end does not validate input.
Note on "breaking": it means breaking the request/response flow by manipulating the parameter, not damaging the target application.
7. Key Takeaways
1. Front-end validation is not security. It can be bypassed by editing the request in a proxy.
2. Back-end servers must validate input themselves.
3. Burp has interception on by default, and ZAP has it off (toggle with CTRL+B).
4. Forward unrelated requests until you reach the one to your target IP.
5. In the ZAP HUD, use Step to go request by request and Continue to let the rest through.
6. Intercept, then modify, then forward is the core loop of web request testing.
8. Quick Review Questions
• Is interception on or off by default in Burp? And in ZAP?
• What is the ZAP shortcut to toggle interception?
• What is the difference between Step and Continue in the HUD?
• Why does changing ip=1 to ip=;ls; work, given the page only allows numbers?
• Why might you see unrelated requests when you first turn on interception?

Question 1
Try intercepting the ping request on the server shown above, and change the post data similarly to what we did in this section. Change the command to read 'flag.txt'
HTB{1n73rc3p73d_1n_7h3_m1ddl3}