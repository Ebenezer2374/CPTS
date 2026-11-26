# Verb Tampering Prevention

> **Module:** Web Attacks (HTB Academy, CPTS path)
> **Section:** Verb Tampering Prevention
> **Status:** Read ✅ | Labs / practice: ⬜

---

## 1. Overview

- Verb Tampering is introduced by two root causes: **insecure configuration** and **insecure coding**.
- This section covers how to **patch both**, with real examples across **Apache, Tomcat, ASP.NET** (config) and **PHP** (code).

---

## 2. Insecure Configuration — Prevention

Happens when authorization is **limited to specific HTTP verbs**, leaving the rest unprotected. Seen across most modern web servers.

### 2.1 Apache (vulnerable)

Found in site config (`000-default.conf`) or `.htaccess`:

```xml
<Directory "/var/www/html/admin">
    AuthType Basic
    AuthName "Admin Panel"
    AuthUserFile /etc/apache2/.htpasswd
    <Limit GET>
        Require valid-user
    </Limit>
</Directory>
```

- `<Limit GET>` → auth only applies to **GET**. Page is reachable via **POST** (or HEAD/OPTIONS even if both GET+POST were listed).

### 2.2 Tomcat (vulnerable)

Found in `web.xml`:

```xml
<security-constraint>
    <web-resource-collection>
        <url-pattern>/admin/*</url-pattern>
        <http-method>GET</http-method>
    </web-resource-collection>
    <auth-constraint>
        <role-name>admin</role-name>
    </auth-constraint>
</security-constraint>
```

- `<http-method>GET</http-method>` → same issue, other methods bypass the constraint.

### 2.3 ASP.NET (vulnerable)

Found in `web.config`:

```xml
<system.web>
    <authorization>
        <allow verbs="GET" roles="admin">
            <deny verbs="GET" users="*">
        </deny>
        </allow>
    </authorization>
</system.web>
```

- `allow`/`deny` scoped to `verbs="GET"` only → other verbs are unrestricted.

### 2.4 The Fix — Use "all verbs except" keywords

| Server | Safe keyword/approach |
|---|---|
| Apache | `LimitExcept` (covers all verbs except the ones listed) |
| Tomcat | `http-method-omission` |
| ASP.NET | `add` / `remove` |

- **Golden rule:** Never scope authorization to a specific HTTP verb — always allow/deny **all** verbs/methods by default.
- Additionally: **disable/deny HEAD requests** unless the application specifically needs them.

---

## 3. Insecure Coding — Prevention

- Much **harder** to catch than config issues — requires spotting **inconsistent use of HTTP parameter sources** across different functions in the codebase.

### 3.1 Vulnerable PHP Example (File Manager)

```php
if (isset($_REQUEST['filename'])) {
    if (!preg_match('/[^A-Za-z0-9. _-]/', $_POST['filename'])) {
        system("touch " . $_REQUEST['filename']);
    } else {
        echo "Malicious Request Denied!";
    }
}
```

- Looks secure for **Command Injection** at first glance — `preg_match` blocks special characters.
- **The actual bug:** the filter checks `$_POST['filename']`, but the command uses `$_REQUEST['filename']` (GET **or** POST).
- Sending the payload via **GET** → `$_POST['filename']` is empty → passes the filter → `$_REQUEST['filename']` picks up the **GET** value → injected into `system()`.
- **Root cause:** inconsistent HTTP method usage between the **check** and the **sink**, not a flaw in the regex itself.

### 3.2 Why This Survives to Production

- In real codebases this won't be two adjacent lines — it'll be:
  - A **dedicated injection-check function**
  - A **separate function** that creates files
- That separation makes the **mismatch hard to spot** during review, which is why these bugs persist.

### 3.3 The Fix

- Be **consistent** with HTTP method usage for any given functionality across the whole app — same method, same parameter source, everywhere.
- **Widen the scope of security filters** to inspect all request parameter sources, not just one:

| Language | "All parameters" function/object |
|---|---|
| PHP | `$_REQUEST['param']` |
| Java | `request.getParameter('param')` |
| C# | `Request['param']` |

- If the **filter's scope matches the sink's scope** (both check "all methods"), this bypass class is eliminated.

---

## 4. Key Takeaways

- **Config fix:** Never limit auth to one verb — use "all except" directives (`LimitExcept`, `http-method-omission`, `add`/`remove`) and disable unneeded methods like HEAD.
- **Code fix:** Keep HTTP parameter sources **consistent** between validation and usage — if the sink reads `$_REQUEST`, the filter must check `$_REQUEST` too.
- Insecure coding bugs are **structurally harder to catch** than config bugs — look for where "check" and "use" are in **different functions/files**.
- When writing or reviewing security filters, always ask: *"Does this filter cover every parameter source the vulnerable function can actually read from?"*

---

## 5. Things to Revisit / Work On

- [ ] Go back to File Manager exercise code and re-map: which line checks, which line executes, which method each uses
- [ ] Practice rewriting the vulnerable Apache/Tomcat/ASP.NET configs using the safe keywords (`LimitExcept`, etc.)
- [ ] Review how `$_REQUEST` works in PHP (GET + POST + depends on `request_order` ini setting — worth double-checking)
- [ ] Apply this "check source vs. sink source" review technique to other modules/projects (e.g. IDOR, XXE when covered)
- [ ] Skills Assessment for HTTP Verb Tampering

---

## 6. My Notes

<!-- Add your own notes, config diffs, and code review checklists below -->