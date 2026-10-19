Intercepting Responses: Study Notes
HTB Academy, CPTS path. Quick-reference summary of the "Intercepting Responses" section of the Web Proxies module.
1. Goal
• Intercept the HTTP response from the server before it reaches the browser, then edit it.
• Useful for changing how a page looks, for example:
    ◦ enabling disabled fields
    ◦ showing hidden fields
• Builds on the previous exercise: the IP field only accepted numbers. By editing the response, the field can accept any value, so the earlier payload can be typed directly in the browser.
2. Burp: Intercepting Responses
Enable response interception
• Go to Proxy > Proxy settings.
• Under Response interception rules, tick Intercept Response.
Workflow
1. Turn request interception on again.
2. Refresh the page with CTRL+SHIFT+R (forces a full refresh).
3. In Burp, Forward the intercepted request.
4. The response is now intercepted. Edit it, then Forward again.
5. Go back to the browser to see the modified page.
The edit that makes the field accept anything
On the input field in the response HTML:
• Change type="number" to type="text" (any characters allowed).
• Change maxlength="3" to maxlength="100" (longer input allowed).
<input type="text" id="ip" name="ip" min="1" max="255" maxlength="100"
    oninput="javascript: if (this.value.length > this.maxLength) this.value = this.value.slice(0, this.maxLength);"
    required>
• The same technique can persistently enable any disabled HTML button by editing its HTML.
Exercise: use the earlier payload directly in the browser to see how response interception speeds up testing.
3. ZAP: Intercepting Responses
• When a request is intercepted, click Step. ZAP sends the request and automatically intercepts the response.
• Make the same HTML edits, then click Continue. The field now accepts any input.
4. ZAP HUD Shortcuts: No Interception Needed
Show/Enable (light bulb icon)
• Click the third button on the left (light bulb) in the HUD.
• It enables disabled fields and shows hidden fields or buttons, with no response interception and no page refresh.
• Example: an IP input that is disabled becomes usable after clicking Show/Enable.
Comments button
• Shows indicators where HTML comments exist (normally only visible in the page source).
• To add it: click the + button on the left pane and choose Comments.
• Hover over an indicator to read the comment's content.
5. Burp Equivalent of Show/Enable
• Go to Proxy > Proxy settings > Response modification rules.
• Select an option such as Unhide hidden form fields.
6. Burp vs. ZAP: Response Handling Comparison

Burp
ZAP
Turn on response interception
Proxy > Proxy settings > Intercept Response
Click Step on an intercepted request
Forward the edited response
Forward
Continue
Quick enable/unhide fields
Response modification rules (e.g. Unhide hidden form fields)
HUD Show/Enable (light bulb)
Reveal HTML comments
Not covered in this section
HUD Comments button
7. Key Takeaways
1. Intercepting responses lets you change how a page renders, not just what you send.
2. Editing type="number" to type="text" and raising maxlength removes front-end input limits.
3. Disabled buttons and fields can be enabled by editing their HTML.
4. ZAP Step (then Continue) handles requests and responses, while the HUD Show/Enable and Comments buttons skip interception entirely.
5. Burp's Response modification rules give a similar automatic unhide feature.
6. Editing the page is often easier than sending input through an intercepted request.
7. The next section covers automating these changes, so you don't have to edit each response manually.
8. Quick Review Questions
• Where do you enable response interception in Burp?
• Which two attributes do you change to let the IP field accept long, non-numeric input?
• What does the light bulb button in the ZAP HUD do?
• How do you reveal HTML comments in the ZAP HUD?
• What is Burp's equivalent of the HUD Show/Enable feature?
• Why is CTRL+SHIFT+R used when refreshing the page?