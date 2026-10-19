Repeating Requests: Study Notes
HTB Academy, CPTS path. Quick-reference summary of the "Repeating Requests" section of the Web Proxies module.
1. Goal
• Without repeating, every new command needs the full cycle: intercept, edit the payload, forward, then check the browser. That is 5-6 steps per command and far too slow for enumerating a system.
• Request repeating lets you resend any request that already went through the proxy.
• You make quick edits, send it, and read the response inside the tool, with no interception needed.
2. Proxy History

Burp
ZAP
Where to find it
Proxy > HTTP history
History tab at the bottom of the main UI, or the bottom History pane in the HUD
Filtering and sorting
Yes
Yes
WebSockets history
Yes
Yes
• Both tools support filtering and sorting, which helps when you have a huge number of requests. Try the filters in both.
• WebSockets history shows connections the app opens after the page loads (asynchronous updates, data fetching). Useful for advanced testing but out of scope for this module.
• Click any request in the history to see its request and response details.
Tip: original vs. edited requests
• ZAP only shows the final/modified request that was sent.
• Burp shows both. If a request was edited, the pane header says Original Request. Click it and choose Edited Request to see what was actually sent.
3. Repeating Requests in Burp (Repeater)
1. Find the request in the history.
2. Press CTRL+R to send it to the Repeater tab.
3. Go to the Repeater tab, or press CTRL+SHIFT+R to jump straight to it.
4. Edit the request if needed, then click Send.
Tip: right-click the request and choose Change Request Method to switch between POST and GET without rewriting the request.
4. Repeating Requests in ZAP
Request Editor (main UI)
1. Locate the request in History.
2. Right-click it and choose Open/Resend with Request Editor.
3. Edit the request and click Send.
• A Method drop-down lets you quickly switch to any other HTTP method.
• Tip: by default, request and response appear in separate tabs. Use the display buttons to change the layout (for example, side by side).
ZAP HUD (inside the pre-configured browser)
1. Find the request in the bottom History pane and click it.
2. The Request Editor window appears, so edit the request as needed.
3. Choose how to see the response:
    ◦ Replay in Console: the response shows in the same HUD window.
    ◦ Replay in Browser: the response is rendered in the browser.
• The HUD dialog also offers Active Scan.
5. Modifying and Resending
• In Burp Repeater, the ZAP Request Editor and the ZAP HUD, requests are editable. Select the text you want to change, replace it, and click Send.
• Example: change the command in the injected parameter, hit Send, and the output returns instantly. In the lesson, the response included a file list from the injected command.
• Exercise: repeat the same change using the ZAP Request Editor and the ZAP HUD.
6. Burp vs. ZAP: Repeating Comparison

Burp
ZAP
Tool for repeating
Repeater
Request Editor (main UI) or HUD
Send to the tool
CTRL+R
Right-click > Open/Resend with Request Editor
Jump to the tool
CTRL+SHIFT+R
Opens in its own window
Resend
Send
Send (or Replay in Console / Replay in Browser in the HUD)
Change method
Right-click > Change Request Method
Method drop-down
Original vs. edited request
Both viewable
Final/modified request only
7. Heads-Up for the Next Section
• The earlier POST request body was URL-encoded.
• Handling URL encoding correctly is an essential part of sending custom HTTP requests, and is covered next.
8. Key Takeaways
1. Repeating replaces the slow intercept, edit, forward, check cycle with edit, then Send.
2. Any request in the proxy history can be resent.
3. In Burp: CTRL+R sends to Repeater and CTRL+SHIFT+R jumps there.
4. In ZAP: right-click > Open/Resend with Request Editor, or use the HUD history pane.
5. In the HUD, Replay in Console shows the raw response and Replay in Browser renders it.
6. Burp shows original and edited requests, while ZAP shows only the final one.
7. Both tools can switch HTTP methods quickly.
8. WebSockets history exists in both tools but is out of scope here.
9. Quick Review Questions
• Where do you find the request history in Burp? And in ZAP?
• Which keyboard shortcuts send a request to Repeater and jump to the Repeater tab?
• What is the difference between Replay in Console and Replay in Browser?
• How can you see the original request in Burp after editing it?
• How do you switch a request from POST to GET in each tool?
• Why is repeating requests faster than interception for enumerating a system?

Question 1
Try using request repeating to be able to quickly test commands. With that, try looking for the other flag.
HTB{qu1ckly_r3p3471n6_r3qu3575}
