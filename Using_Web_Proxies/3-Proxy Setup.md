Proxy Setup: Study Notes
HTB Academy, CPTS path. Quick-reference summary of the "Proxy Setup" section of the Web Proxies module.
1. Goal
• Route all web requests from an application through Burp or ZAP, so you can:
    ◦ see what requests the app sends and receives
    ◦ understand what the app does in the background
    ◦ intercept and change requests, or replay them with modifications to see how the app responds
2. Option A: Pre-Configured Browser (fastest)
• Both tools ship a browser with proxy settings and CA certificates already set up, so a pentest can start immediately.
• This is enough for this module.
Tool
How to open it
Burp
Proxy > Intercept > Open Browser (Chromium-based, routes traffic through Burp automatically)
ZAP
Click the Firefox icon at the end of the top bar
3. Option B: Your Own Browser (Firefox)
Manual proxy config
• In Firefox preferences, set the proxy to the web proxy's listening address and port.
• Default port is 8080 for both Burp and ZAP. Any free port works.
• If the chosen port is already in use, the proxy fails to start and shows an error.
• Changing the port:
    ◦ Burp: Proxy > Proxy settings > Proxy listeners
    ◦ ZAP: Tools > Options > Network > Local Servers/Proxies
    ◦ Firefox must then use the same port.
FoxyProxy (easier switching)
• Firefox extension to switch proxies quickly. Pre-installed on PwnBox, and installable on your own Firefox from the Firefox Extensions page (Add to Firefox).
• Setup steps:
    1. Click the FoxyProxy icon in the top bar, then Options.
    2. Click Add in the left pane.
    3. Enter IP 127.0.0.1, port 8080, and name it Burp or ZAP.
    4. Click Save.
    5. Click the FoxyProxy icon and select Burp/ZAP to enable it.
• On PwnBox this profile is already added, so skip the setup.
4. Installing the CA Certificate
Why: without the proxy's CA certificate, some HTTPS traffic may not route properly, or you must click accept every time Firefox makes an HTTPS request.
Get the certificate
Tool
How to get it
Burp
With Burp selected in FoxyProxy, browse to http://burp and click CA Certificate to download
ZAP
Tools > Options > Network > Server Certificates, then click Save (you can also Generate a new one)
Import into Firefox
1. Go to about:preferences#privacy.
2. Scroll to the bottom and click View Certificates.
3. Open the Authorities tab and click Import.
4. Select the downloaded CA certificate.
5. Tick Trust this CA to identify websites and Trust this CA to identify email users.
6. Click OK.
After this and the Firefox proxy config, all Firefox traffic routes through your web proxy.
5. Quick Reference
Item
Value
Default proxy port
8080
Proxy IP
127.0.0.1
Burp cert URL
http://burp
ZAP cert location
Tools > Options > Network > Server Certificates
Firefox cert page
about:preferences#privacy
Burp port setting
Proxy > Proxy settings > Proxy listeners
ZAP port setting
Tools > Options > Network > Local Servers/Proxies
6. Key Takeaways
1. The pre-configured browser is the quickest path: no proxy or certificate setup needed.
2. For Firefox, set the proxy to 127.0.0.1:8080 (or your custom port), and keep the port identical in the tool and the browser.
3. FoxyProxy makes toggling the proxy on and off easy.
4. Install the CA certificate to avoid HTTPS errors and prompts.
5. A port already in use means the proxy won't start.
7. Quick Review Questions
• What is the default port for Burp and ZAP?
• Why do you need to install the proxy's CA certificate?
• Where do you download Burp's certificate? And ZAP's?
• What happens if you set the proxy to a port already in use?
• Which two trust boxes must you tick when importing the certificate?