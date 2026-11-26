# Command Injection: Prevention

> HTB Academy / CPTS: Command Injections module, Prevention section (final/defensive section)

---

## 1. Core Idea

- Shift from **attacker perspective → defender perspective**.
- Three main pillars of prevention:
  1. Avoid/limit system command functions
  2. Input validation
  3. Input sanitization
- Plus: **secure server configuration** as a defense-in-depth layer.

---

## 2. System Commands — Avoid Where Possible

- **General rule:** avoid functions that execute system commands, **especially with user input**.
- **Even indirect influence** by a user on these functions can lead to command injection — not just direct input.

### Prefer built-in functions over system commands

- Back-end languages usually have **secure built-in alternatives** for common functionality.
- **Example:** checking if a host is alive in PHP
  - ❌ Avoid: shelling out to `ping` via `system()`/`exec()`
  - ✅ Use: `fsockopen()` — achieves the same goal without being exploitable for arbitrary command execution

### If a system command is unavoidable

- **Never** pass user input directly into the function.
- Always **validate and sanitize** user input on the **back-end** first.
- **Minimize usage** of system command functions overall — only use them when there is truly **no built-in alternative**.

---

## 3. Input Validation

- **Definition:** confirm the input matches the **expected format**; deny the request if it doesn't.
- **Must be done on BOTH front-end AND back-end** (front-end-only validation is bypassable, as shown earlier in this module).

### PHP — built-in format filters

```php
if (filter_var($_GET['ip'], FILTER_VALIDATE_IP)) {
    // call function
} else {
    // deny request
}
```

- `filter_var()` has built-in validators for common formats (IP, email, URL, etc.)

### PHP/custom formats — regex validation

- Use `preg_match()` with a **Regular Expression** for non-standard formats.

### JavaScript (front-end AND back-end/NodeJS)

```javascript
if(/^(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$/.test(ip)){
    // call function
}
else{
    // deny request
}
```

- Libraries also available, e.g. **`is-ip`** (npm) → `isIp(ip)` function for NodeJS.
- Other languages (.NET, Java) have their own equivalent validation approaches — check respective docs.

---

## 4. Input Sanitization

- **Most critical step** for preventing injection vulnerabilities.
- **Definition:** strip out **unnecessary special characters** from user input.
- **Always performed AFTER validation** — validation can still fail (e.g. a flawed regex), so sanitization is a **required second layer**, not a redundant one.

### Why blacklisting isn't enough

- The module's own lab used **word/character blacklists** — shown throughout the module to be **bypassable**.
- ✅ Better approach: use **built-in sanitization functions** that strip anything not explicitly allowed (allow-list style), rather than trying to block known-bad patterns.

### PHP — strip to alphanumeric + dot (IP use case)

```php
$ip = preg_replace('/[^A-Za-z0-9.]/', '', $_GET['ip']);
```

- Only allows `A-Z`, `a-z`, `0-9`, and `.` — everything else is stripped.

### JavaScript equivalent

```javascript
var ip = ip.replace(/[^A-Za-z0-9.]/g, '');
```

### NodeJS — DOMPurify library

```javascript
import DOMPurify from 'dompurify';
var ip = DOMPurify.sanitize(ip);
```

### When special characters must be allowed (e.g. free-text comments)

- Use `filter_var()` with the **`escapeshellcmd`** filter (PHP) to escape special characters instead of stripping them.
- NodeJS equivalent: **`escape(ip)`**.
- ⚠️ **Caveat:** escaping is **not considered fully secure** — as demonstrated throughout this module, escaping/blacklisting mechanisms can often still be **bypassed** with the right techniques.

### Further reading

- **Secure Coding 101: JavaScript** module → covers auditing source code to find command injection vulnerabilities, and properly patching them.

---

## 5. Server Configuration (Defense in Depth)

Checklist of server-level hardening measures:

- [ ] **Use the web server's built-in WAF** (e.g. Apache `mod_security`) **+** an **external WAF** (e.g. Cloudflare, Fortinet, Imperva)
- [ ] **Principle of Least Privilege (PoLP):** run the web server as a **low-privileged user** (e.g. `www-data`)
- [ ] **Disable dangerous functions** at the language/runtime level (e.g. PHP: `disable_functions=system,...`)
- [ ] **Restrict file system scope** the app can access (e.g. PHP: `open_basedir = '/var/www/html'`)
- [ ] **Reject double-encoded requests** and **non-ASCII characters** in URLs
- [ ] **Avoid sensitive/outdated libraries and modules** (e.g. PHP CGI)

---

## 6. Key Takeaways

- **Defense priority order:** (1) avoid system command functions entirely if possible → (2) validate input → (3) sanitize input → (4) harden server config as a final safety net.
- **Validation ≠ Sanitization** — both are required, in that order; validation alone is not sufficient because it can fail or be bypassed.
- **Allow-listing (strip everything except what's permitted) beats blacklisting** (block known-bad patterns) — this whole module demonstrated why blacklists fail.
- **Escaping special characters is a weaker fallback**, only for cases where special characters must be preserved (e.g. comments) — still bypassable in some cases.
- **No single layer is bulletproof.** Even with all mitigations in place, **penetration testing is still required** — large codebases (millions of lines) only need **one missed line** to introduce a vulnerability.
- **Secure coding + thorough penetration testing together**, not either alone, is the real defense strategy.

---

## 7. Quick Reference: Prevention Techniques by Layer

| Layer | Technique | Example |
|---|---|---|
| Code design | Avoid system command functions | Use `fsockopen()` instead of `system("ping ...")` |
| Input validation | Built-in format filters | `filter_var($ip, FILTER_VALIDATE_IP)` |
| Input validation | Regex for custom formats | `preg_match()` / JS regex `.test()` |
| Input sanitization | Strip disallowed characters | `preg_replace('/[^A-Za-z0-9.]/', '', $ip)` |
| Input sanitization | Library-based sanitization | `DOMPurify.sanitize(ip)` |
| Input sanitization (fallback) | Escape special characters | `escapeshellcmd` (PHP), `escape(ip)` (Node) — weaker |
| Server config | WAF (built-in + external) | `mod_security`, Cloudflare, Imperva |
| Server config | Least privilege | Run as `www-data` |
| Server config | Disable dangerous functions | `disable_functions=system,...` |
| Server config | Restrict filesystem scope | `open_basedir` |
| Server config | Reject malformed requests | Block double-encoding, non-ASCII in URLs |
| Server config | Avoid outdated components | No PHP CGI, etc. |

---

## 8. Quick Checklist: Securing an App Against Command Injection

- [ ] Replace system command calls with built-in language functions wherever possible
- [ ] If system commands are unavoidable, never pass raw user input directly
- [ ] Add input validation on **both front-end and back-end**
- [ ] Use built-in validators/regex matching the expected format
- [ ] Add input sanitization **after** validation (allow-list approach preferred over blacklist)
- [ ] Only use escaping as a last resort for free-text fields where special chars must be preserved
- [ ] Harden server config: WAF, least privilege, disabled functions, `open_basedir`, reject malformed requests, no outdated components
- [ ] **Still perform penetration testing** even after implementing all of the above

---

## 9. Notes / Things To Revisit — Module Wrap-Up

- [ ] Review **Secure Coding 101: JavaScript** module for deeper source-code auditing practice
- [ ] Practice writing a secure version of the vulnerable PHP/NodeJS examples from section 01, applying validation + sanitization
- [ ] Set up `mod_security` (or equivalent) on my own Kali/test server and test it against payloads from this module
- [ ] Build a personal "secure coding checklist" I can reuse when reviewing code for command injection risk
- [ ] Consolidate files 01–11 into one master command-injection notes file, or keep as a numbered series for easy navigation
- [ ] My own notes:
  -
  -