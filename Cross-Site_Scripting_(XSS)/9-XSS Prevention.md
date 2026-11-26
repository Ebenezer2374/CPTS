# XSS Prevention

> Section notes: defending against XSS on the front-end, back-end, and via server configuration.

---

## 1. Overview

- This section concludes the module: after understanding XSS, its types, detection, and exploitation, we now focus on **defense**.
- XSS revolves around two key points: the **Source** (user input field) and the **Sink** (where input is displayed).
- These are exactly the two points to **secure**, on **both the front-end and back-end**.
- **Most important measure:** proper **input sanitization and validation** on both ends.
- Additional measures also help reduce risk further.

---


## 2. Front-end Defenses

- Most (not all) user input originates on the front-end, so **JavaScript-based sanitization and validation** matters here too.

### 2.1 Input Validation

- Ensures input **matches an expected format** before submission.
- Example: email format validation (from the XSS Discovery exercise).

```javascript
function validateEmail(email) {
    const re = /^(([^<>()[\]\\.,;:\s@\"]+(\.[^<>()[\]\\.,;:\s@\"]+)*)|(\".+\"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/;
    return re.test($("#login input[name=email]").val());
}
```

- Tests the email field against a **regex** and returns `true`/`false`.

### 2.2 Input Sanitization

- Prevent input containing **JavaScript code** by **escaping special characters**.
- Use the **DOMPurify** library:

```javascript
<script type="text/javascript" src="dist/purify.min.js"></script>
let clean = DOMPurify.sanitize( dirty );
```

- Escapes special characters with a backslash `\`.
- Helps prevent vulnerabilities like **DOM XSS**.

### 2.3 Direct Input — What to Avoid

**Never place user input directly inside:**

| Context | Example |
|---|---|
| JavaScript code | `<script></script>` |
| CSS style code | `<style></style>` |
| Tag/attribute fields | `<div name='INPUT'></div>` |
| HTML comments | `<!-- -->` |

- Input placed in these contexts can **inject malicious JavaScript**, leading to XSS.

**Avoid these JavaScript functions** (they write raw text to HTML):
- `DOM.innerHTML`
- `DOM.outerHTML`
- `document.write()`
- `document.writeln()`
- `document.domain`

**Avoid these jQuery functions** (same risk):
- `html()`
- `parseHTML()`
- `add()`
- `append()`
- `prepend()`
- `after()`
- `insertAfter()`
- `before()`
- `insertBefore()`
- `replaceAll()`
- `replaceWith()`

> If user input flows into any of these, it may carry malicious JavaScript and cause XSS.

---

## 3. Back-end Defenses

- Needed to prevent **Stored and Reflected XSS**.
- **Key lesson from the XSS Discovery exercise:** front-end validation alone was **not enough** — a malicious payload was still injectable.
- Back-end defenses include:
  1. Input & Output **Sanitization and Validation**
  2. **Server Configuration**
  3. **Back-end Tools**

### 3.1 Input Validation

- Similar concept to front-end: use **Regex or library functions** to confirm input matches expectations.
- If invalid, the back-end **rejects and does not display** it.

**PHP example (email validation):**

```php
if (filter_var($_GET['email'], FILTER_VALIDATE_EMAIL)) {
    // do task
} else {
    // reject input - do not display it
}
```

**Node.js:** can reuse the same front-end JavaScript regex approach.

### 3.2 Input Sanitization

- **Critical on the back-end**, because front-end sanitization can be **bypassed** via custom GET/POST requests.
- Strong sanitization libraries exist for most back-end languages.

**PHP example — `addslashes`:**

```php
addslashes($_GET['email'])
```

- Escapes special characters with a backslash.

> **Rule:** raw user input (e.g., `$_GET['email']`) should **never** be displayed directly.

**Node.js example — DOMPurify:**

```javascript
import DOMPurify from 'dompurify';
var clean = DOMPurify.sanitize(dirty);
```

### 3.3 Output HTML Encoding

- Encode special characters into their **HTML codes** (e.g., `<` → `&lt;`).
- Lets you safely display the **full user input** without causing an injection.

**PHP example — `htmlentities` / `htmlspecialchars`:**

```php
htmlentities($_GET['email']);
```

- The browser **displays** the characters correctly, but they **can't execute** as code.

**Node.js example — `html-entities`:**

```javascript
import encode from 'html-entities';
encode('<'); // -> '&lt;'
```

> Combining **validation + sanitization + output encoding** significantly reduces XSS risk.

---

## 4. Server Configuration

Additional back-end/server-level measures:

| Measure | Purpose |
|---|---|
| **HTTPS across the entire domain** | Encrypts traffic |
| **XSS prevention headers** | Browser-level protections |
| **Correct Content-Type** (`X-Content-Type-Options=nosniff`) | Prevents MIME-type sniffing attacks |
| **Content-Security-Policy** (e.g., `script-src 'self'`) | Restricts scripts to **locally hosted** sources only |
| **`HttpOnly` cookie flag** | Prevents JavaScript from **reading cookies** |
| **`Secure` cookie flag** | Ensures cookies are only sent over **HTTPS** |

### Additional tools
- A good **Web Application Firewall (WAF)**:
  - Automatically **detects injection attempts** in HTTP requests.
  - **Rejects** malicious requests automatically.
- Some frameworks include **built-in XSS protection** (e.g., **ASP.NET**).

---

## 5. Defense-in-Depth Mindset

- Even with all prevention techniques applied, **gaps can remain**.
- **Recommendation:** continue practicing **both offensive and defensive** skills:
  - Attempt to **identify and exploit** XSS in input fields, even on "secured" apps.
  - This combined practice leads to a **reliable security level** against XSS.

---

## 6. Prevention Checklist (Quick Reference)

**Front-end:**
- [ ] Validate input format (regex, expected patterns)
- [ ] Sanitize input (e.g., DOMPurify)
- [ ] Never place raw input inside `<script>`, `<style>`, tag attributes, or HTML comments
- [ ] Avoid `innerHTML`, `outerHTML`, `document.write()`, `document.writeln()`, `document.domain`
- [ ] Avoid risky jQuery functions (`html()`, `append()`, `replaceWith()`, etc.)

**Back-end:**
- [ ] Validate input server-side (never trust front-end validation alone)
- [ ] Sanitize input server-side (`addslashes`, DOMPurify, etc.)
- [ ] Never display raw `$_GET`/`$_POST`/request values directly
- [ ] Encode output (`htmlentities`, `htmlspecialchars`, `html-entities`)

**Server/Infrastructure:**
- [ ] Enforce HTTPS site-wide
- [ ] Set `X-Content-Type-Options: nosniff`
- [ ] Set a strict `Content-Security-Policy` (e.g., `script-src 'self'`)
- [ ] Set `HttpOnly` and `Secure` flags on cookies
- [ ] Deploy a WAF
- [ ] Use framework-level XSS protections where available

---

## 7. Key Takeaways

- XSS prevention centers on securing the **Source** and the **Sink**.
- **Validation ≠ Sanitization ≠ Encoding** — all three are needed, at **both** front-end and back-end.
- **Front-end validation is not sufficient** on its own — it can be bypassed.
- Certain JS/jQuery functions (`innerHTML`, `append()`, etc.) are inherently risky with unsanitized input.
- `HttpOnly` cookies directly block the **cookie-stealing attack** covered in Session Hijacking.
- CSP (`script-src 'self'`) directly blocks the **remote script loading** technique used in Blind XSS detection and cookie stealing.
- Defense is layered: **code-level fixes + server configuration + WAF + continuous testing**.

---

## 8. Quick Recall (self-test)

- [ ] What are the two key points ("Source" and "Sink") that XSS prevention focuses on?
- [ ] Why is front-end validation alone insufficient?
- [ ] What does DOMPurify do?
- [ ] Name three JavaScript/jQuery functions to avoid using with raw user input.
- [ ] What's the difference between sanitization and output encoding?
- [ ] What does the `HttpOnly` cookie flag prevent?
- [ ] What does `Content-Security-Policy: script-src 'self'` restrict?
- [ ] Why should offensive testing continue even after prevention measures are applied?

---

## 9. To Revisit / Work On

- [ ] Review how `HttpOnly` would have stopped the Session Hijacking cookie theft from the earlier lab
- [ ] Review how CSP (`script-src 'self'`) would have blocked the remote-script-loading Blind XSS technique
- [ ] Practice writing PHP input validation + `htmlentities` output encoding for a sample form
- [ ] Try integrating DOMPurify into a test page and attempt to bypass it
- [ ] Research how a WAF detects and blocks XSS payloads
- [ ] Look into ASP.NET's built-in XSS protections as a reference example
- [ ] Re-test earlier labs (Stored, Reflected, DOM) against these prevention techniques conceptually — which would block which attack?

---

## 10. My Notes

<!-- Add your own observations, payloads tried, lab results, questions -->