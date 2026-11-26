# Intro to HTTP Verb Tampering

> **Module:** Web Attacks (HTB Academy, CPTS path)
> **Section:** Intro to HTTP Verb Tampering
> **Status:** Read ✅ | Labs / practice: ⬜

---

## 1. Core Concept

- HTTP requests begin with a **verb (method)**, and the web server and app decide what to do based on it.
- Developers mostly think about **GET** and **POST**, but **any client can send any method** and see how the server reacts.
- **If the server and app only accept GET/POST:** other methods return an error page. That isn't severe on its own (bad UX, possible information disclosure).
- **If the server is not restricted to the methods it needs** and the app isn't built to handle other methods (e.g. HEAD, PUT), we may be able to:
  - Access functionality we shouldn't have access to
  - Bypass certain security controls

---

## 2. HTTP Verbs to Know

HTTP has **9 verbs** in total. Besides GET and POST, the common ones:

| Verb | Description |
|---|---|
| `HEAD` | Same as GET, but the response contains **only headers, no body** |
| `PUT` | Writes the request payload to the specified location |
| `DELETE` | Deletes the resource at the specified location |
| `OPTIONS` | Shows options the server accepts, such as allowed HTTP verbs |
| `PATCH` | Applies partial modifications to the resource at the specified location |

- Some of these are very sensitive: **PUT** (write files) and **DELETE** (delete files) in the webroot can give control over the back-end server if not securely configured.
- Verb Tampering is **more common (and more critical)** because it can be caused by a misconfiguration in **either** the back-end web server **or** the web application.

---

## 3. The Two Types of Verb Tampering Vulnerabilities

### 3.1 Insecure Configurations (Web Server)

- **Cause:** Authentication is configured for **specific HTTP methods only**, which leaves other methods reachable **without authentication**.
- **Example config (Apache-style):**

```xml
<Limit GET POST>
    Require valid-user
</Limit>
```

- Auth is only enforced for GET and POST. An attacker can use another method (e.g. **HEAD**) to **bypass authentication entirely**.
- **Impact:** Authentication bypass, access to pages/domains that should be restricted.
- **Frequency:** Less common, since it is usually avoided with secure server configs and documentation warns against it.

### 3.2 Insecure Coding (Web Application)

- **Cause:** A developer adds a **filter/sanitization for a vulnerability** but **doesn't cover all HTTP methods**.
- **Example (PHP):**

```php
$pattern = "/^[A-Za-z\s]+$/";

if(preg_match($pattern, $_GET["code"])) {
    $query = "Select * from ports where port_code like '%" . $_REQUEST["code"] . "%'";
    ...SNIP...
}
```

- **What's wrong:**
  - The filter only checks `$_GET["code"]`.
  - The query uses `$_REQUEST["code"]`, which **also includes POST parameters**.
  - **Inconsistent use of HTTP verbs** between the check and the usage.
- **Attack:** Send the payload via **POST**. The GET parameter is empty, so it passes the filter, and the query still runs with the malicious POST input, giving **SQL injection**.
- **Frequency:** **More common**, because it comes from coding mistakes.

---

## 4. Quick Comparison

| | Insecure Configuration | Insecure Coding |
|---|---|---|
| **Where** | Web server config | Application code |
| **Cause** | Auth restricted to specific methods only | Filters applied to only some methods |
| **Typical result** | Authentication bypass | Bypass of input filters (e.g. SQLi) |
| **Example trick** | Use `HEAD` instead of GET/POST | Send payload via `POST` when filter checks `GET` |
| **How common** | Less common | More common |

---

## 5. Key Takeaways

- Never assume only GET/POST will be sent. **Test other verbs** against restricted pages and filtered inputs.
- Server-side: auth rules tied to a **specific method list** can leave other methods unprotected.
- App-side: security filters must apply to **all methods and all input sources**, not just `$_GET`.
- `$_REQUEST` mixes GET + POST (+ cookies depending on config), so **check what the filter checks vs. what the code uses**.
- Verb tampering can also act as a **filter bypass** for other attacks like SQLi.

---

## 6. Things to Revisit / Work On

- [ ] Next section: Bypassing Basic Authentication (HEAD-based auth bypass)
- [ ] Next section: Bypassing Security Filters (POST vs GET filter bypass)
- [ ] Next section: Verb Tampering Prevention
- [ ] Practice using `OPTIONS` to discover allowed methods on a target
- [ ] Practice changing methods in Burp Suite Repeater / `curl -X`
- [ ] Skills assessment

---

## 7. My Notes

<!-- Add commands, payloads, and lab findings below -->