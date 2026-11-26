# Intro to Command Injections

> HTB Academy / CPTS: Command Injections module, intro section

---

## 1. Core Idea

- **Command Injection** is one of the most critical web vulnerabilities.
- It lets an attacker **execute system commands directly on the back-end server**.
- Impact: can lead to **compromise of the entire network**.
- **Root cause:** the app passes **user-controlled input** into a system command without sanitizing it, so the attacker can **subvert the intended command** and run their own.

---

## 2. What Are Injections?

- **Ranked #3 in the OWASP Top 10** web app risks, because of high impact and how common they are.
- **Definition:** user-controlled input is **misinterpreted as part of the query or code being executed**.
- **Result:** the intended outcome of the query is changed into one that benefits the attacker.
- **Core principle:** if user input is used in a query without proper sanitization, it may be possible to **escape the boundaries of the input string** and manipulate the parent query.
- As new web technologies appear, **new types of injection keep appearing**.

### Common Injection Types

| Injection | Description |
|---|---|
| **OS Command Injection** | User input is used directly as part of an OS command |
| **Code Injection** | User input is used directly within a function that evaluates code |
| **SQL Injection** | User input is used directly as part of an SQL query |
| **XSS / HTML Injection** | Exact user input is displayed on a web page |

**Others:** LDAP, NoSQL, HTTP Header, XPath, IMAP, ORM injection, and more.

---

## 3. OS Command Injections

- The user input we control must **directly or indirectly** go into (or affect) a query that **executes system commands**.
- Every web language has functions that let developers run OS commands on the back-end server.
- Legitimate uses: installing plugins, running certain applications, etc.

---

## 4. Vulnerable Code Examples

### PHP

**Dangerous functions:** `exec`, `system`, `shell_exec`, `passthru`, `popen`
(each has a slightly different use case)

```php
<?php
if (isset($_GET['filename'])) {
    system("touch /tmp/" . $_GET['filename'] . ".pdf");
}
?>
```

**Why it's vulnerable:**
- The app creates a `.pdf` in `/tmp` with a user-supplied file name.
- The `filename` GET parameter goes **straight into the `touch` command**.
- There is **no sanitization or escaping**, so arbitrary commands can run on the server.

### NodeJS

**Dangerous functions:** `child_process.exec`, `child_process.spawn`

```javascript
app.get("/createfile", function(req, res){
    child_process.exec(`touch /tmp/${req.query.filename}.txt`);
})
```

**Why it's vulnerable:**
- Same flaw: `req.query.filename` is used **directly in the command without sanitization**.

---

## 5. Key Takeaways

- Not limited to PHP or NodeJS. It can occur in **any language or framework**.
- **The same injection methods work** across languages.
- Not limited to web apps. It also affects **binaries and thick clients** that pass unsanitized input to a function that executes system commands.
- **Vulnerable pattern to remember:**
  `user input` → `concatenated into command string` → `executed by the system` (no validation or escaping)

---

## 6. Quick Reference: Dangerous Functions

| Language | Functions to look for |
|---|---|
| PHP | `exec`, `system`, `shell_exec`, `passthru`, `popen` |
| NodeJS | `child_process.exec`, `child_process.spawn` |

> When reviewing code or testing an app, look for any feature that might call the OS (file creation, ping/lookup tools, converters, plugin installs, etc.) and trace where the input goes.

---

## 7. Notes / Things To Revisit

- [ ] Next section: **detecting and exploiting** command injections (add notes in a new file)
- [ ] Practice: spin up the lab and identify which input parameters reach a system command
- [ ] Write a small vulnerable PHP and NodeJS app locally to test (in my Kali VM)
- [ ] Review the rest of the OWASP Top 10 injection category
- [ ] My own notes:
  -
  -