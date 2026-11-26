# Command Injection: Injecting Commands

> HTB Academy / CPTS: Command Injections module, Injecting Commands section

---

## 1. Core Idea

- Start exploiting the Host Checker app using the **semicolon (`;`)** operator.
- Approach: append `; whoami` to a normal IP input and see if the extra command executes.

---

## 2. Building the Payload

- **Input IP:** `127.0.0.1`
- **Command to inject:** `whoami`
- **Final payload:** `127.0.0.1; whoami`
- **Resulting back-end command:**

```bash
ping -c 1 127.0.0.1; whoami
```

### Confirm it works locally first (Linux VM)

```shellsession
21y4d@htb[/htb]$ ping -c 1 127.0.0.1; whoami

PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=1.03 ms

--- 127.0.0.1 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 1.034/1.034/1.034/0.000 ms
21y4d
```

- Both commands run and both outputs appear — matches the `;` behavior from the operators table (executes both).

---

## 3. Front-End Validation Blocks the Payload

- Submitting `127.0.0.1; whoami` directly in the **Host Checker form** gets rejected.
- Error: **"Match the requested format"** → the field only accepts IP-formatted input.
- **Error looks like it's front-end only**, not from the back-end.

### How to confirm it's front-end validation

- Open **Firefox DevTools** → `CTRL + SHIFT + E` (Network tab)
- Click **Check** again
- **No new network request is made**, yet the error still shows
- ✅ Confirms validation happens **client-side only**, before any request is sent

---

## 4. Why This Matters

- Very common real-world issue: **front-end validates, back-end does not**.
- Reasons this happens:
  - Separate front-end/back-end teams
  - Developers **trusting front-end validation** as sufficient
- **Front-end validation is not a security control** — it can be bypassed by sending **custom HTTP requests directly to the back-end**, skipping the browser/form entirely.

---

## 5. Bypassing Front-End Validation (Proxy Method)

### Tooling

- Use a **web proxy**: **Burp Suite** or **ZAP**
- Configure **Firefox** to route traffic through the proxy

### Steps

1. Enable **proxy intercept**.
2. Submit a **normal request** from the app with a valid IP (`127.0.0.1`).
3. Send the intercepted request to **Repeater**: `CTRL + R`.
4. In Repeater, **edit the IP parameter** to the injection payload: `127.0.0.1; whoami`
5. **URL-encode the payload** before sending: select it, then `CTRL + U`.
6. Click **Send**.

### Result

- Response now contains:
  - The normal **ping output** for `127.0.0.1`
  - **AND** the output of **`whoami`**
- ✅ Confirms the back-end **does not sanitize input** → command injection successful, even though the front-end blocked it.

---

## 6. Key Takeaways

- Detection/exploitation attempt order: **try payload in the app UI first → if blocked, check whether it's front-end-only → bypass via proxy/Repeater if so.**
- **DevTools Network tab** is a fast way to tell front-end vs back-end validation (no request = front-end only).
- **Burp/ZAP Repeater** is the standard tool for crafting and resending custom requests straight to the back-end.
- Always **URL-encode payloads** when sending via HTTP requests/parameters.
- A front-end "format" check (e.g. IP regex) gives **no real protection** if the back-end doesn't revalidate.

---

## 7. Quick Checklist: Front-End Bypass Workflow

- [ ] Try payload directly in the form/UI
- [ ] If rejected, open DevTools → Network tab, retry, check for outgoing requests
- [ ] If no request fires → front-end-only validation confirmed
- [ ] Set up Burp/ZAP proxy with Firefox
- [ ] Intercept a normal request, send to Repeater
- [ ] Modify the vulnerable parameter with the injection payload
- [ ] URL-encode the payload (`CTRL + U` in Burp)
- [ ] Send and compare response output to the "normal" baseline

---

## 8. Notes / Things To Revisit

- [ ] Next: try other operators (`&&`, `|`, `||`, backticks, `$()`) against this same Host Checker lab
- [ ] Practice setting up Burp/ZAP proxy + Repeater workflow from scratch
- [ ] Test what happens if back-end filters certain characters (filter bypass techniques, later module section)
- [ ] My own notes:
  -
  -
  
Question 1
Review the HTML source code of the page to find where the front-end input validation is happening. On which line number is it?

at the website, i press 'ctrl u'. Then i saw the input validation on line 17
        <input type="text" name="ip" placeholder="127.0.0.1" pattern="^((\d{1,2}|1\d\d|2[0-4]\d|25[0-5])\.){3}(\d{1,2}|1\d\d|2[0-4]\d|25[0-5])$">

Answer : 17