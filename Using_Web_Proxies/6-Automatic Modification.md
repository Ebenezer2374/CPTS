Automatic Modification: Study Notes
HTB Academy, CPTS path. Quick-reference summary of the "Automatic Modification" section of the Web Proxies module.
1. Goal
• Apply changes automatically to all outgoing HTTP requests or incoming HTTP responses, using rules the proxy applies for you.
• Removes the need to intercept and edit every request or response by hand.
• Match any text in the request header, request body, or response, then replace it with different text.
2. Automatic Request Modification
Demo goal: replace the User-Agent with HackTheBox Agent 1.0. Handy when a filter blocks certain User-Agents.
Burp: Match and Replace
• Location: Proxy > Proxy settings > HTTP match and replace rules, then Add.
Option
Value
Why
Type
Request header
The change is in the header, not the body
Match
^User-Agent.*$
Regex matching the whole User-Agent line
Replace
User-Agent: HackTheBox Agent 1.0
The new line that replaces it
Regex match
True
We don't know the exact original string
• Click OK. The rule is added and enabled, and starts rewriting the header automatically.
• Verify: browse any site in the pre-configured Burp browser and check the intercepted request.
ZAP: Replacer
• Open with CTRL+R, or click Replacer in the options menu, then Add.
Option
Value
Description
HTB User-Agent
Match Type
Request Header (adds it if not present)
Match String
User-Agent (choose from the drop-down, and ZAP replaces its value)
Replacement String
HackTheBox Agent 1.0
Enable
True
• ZAP also offers a Request Header String match type that accepts a regex. Try it with the same values used in Burp.
• Initiators tab: choose where the rule applies. Keep the default Apply to all HTTP(S) messages.
• Verify: turn on interception with CTRL+B and visit a page in the pre-configured ZAP browser.
3. Automatic Response Modification
Problem: edits made while intercepting a response are temporary. They vanish when the page is refreshed unless you intercept and edit again.
Fix: automate the response change so the IP field always accepts any characters, which makes command injection easier.
Burp rule
• Location: Proxy > Proxy settings (match and replace rules), then add a new rule.
• Type is Response body, because the change is in the body, not the headers.
• Regex is not needed here because we know the exact string.
Option
Value
Type
Response body
Match
type="number"
Replace
type="text"
Regex match
False
• Add a second rule the same way: match maxlength="3" and replace with maxlength="100".
• Refresh with CTRL+SHIFT+R. The field now accepts any input, and this persists across refreshes.
• Click Ping: the command injection now works without intercepting or editing the request.
4. Burp vs. ZAP: Automatic Modification Comparison

Burp
ZAP
Feature name
Match and Replace
Replacer
Where
Proxy > Proxy settings > HTTP match and replace rules
CTRL+R or the options menu
Pick what to modify
Type (request header, response body, etc.)
Match Type
Regex support
Regex match toggle
Request Header String option
Scope control
Not covered in this section
Initiators tab
5. Exercises
1. Recreate the response rules in ZAP Replacer. Match type="number" to type="text" and maxlength="3" to maxlength="100", using a response body match type.
2. Auto-inject a payload: add a rule that matches and replaces the request body of the Ping request so that ;ls; is added automatically when you click Ping.
6. Key Takeaways
1. Match-and-replace rules apply changes to every request or response automatically.
2. Use request header rules for things like User-Agent, and response body rules for page changes.
3. Use regex when the exact text is unknown, and plain text when it is known.
4. Rule-based edits persist across refreshes, unlike one-off intercept edits.
5. Burp calls it Match and Replace and ZAP calls it Replacer (CTRL+R).
6. The same idea can inject payloads into requests, not just edit pages.
7. Quick Review Questions
• Where do you add a match and replace rule in Burp? And in ZAP?
• Why use regex for the User-Agent rule but not for type="number"?
• Why do automatic response rules beat editing a single intercepted response?
• What does the Initiators tab in ZAP control?
• Which rule type changes the page's input field: request header or response body?`