# Bypassing Basic Authentication (HTTP Verb Tampering)

> **Module:** Web Attacks (HTB Academy, CPTS path)
> **Section:** Bypassing Basic Authentication
> **Status:** Read ✅ | Labs / practice: ⬜

---

## 1. Overview

- Exploiting HTTP Verb Tampering is usually **straightforward** — try alternate HTTP methods and see how the server/app handles them.
- **Automated scanners** are good at catching the **insecure-configuration** type (easy to spot once you bypass an auth page) but usually **miss the insecure-coding type**, which needs **active manual testing** of filters.
- This section covers the **insecure web server configuration** type — bypassing an **HTTP Basic Authentication** prompt.

---

## 2. Identify

- Target: a **File Manager** web app where you can add files, plus a **Reset** button that deletes all files.
- Clicking **Reset** triggers a request to `/admin/reset.php`, which is **restricted** → returns an **HTTP Basic Auth prompt**.
- Without credentials → **401 Unauthorized**.
- **Scope check:** Visit `/admin` directly — if it also prompts for login, the **entire `/admin` directory** is restricted (not just `reset.php`).

---

## 3. Exploit Process

### Step 1 — Find the method in use
- Intercept the request (e.g. in **Burp Suite**).
- Observe the original request is a **GET** to `/admin/reset.php`.

### Step 2 — Try POST
- Use Burp's **"Change Request Method"** to convert GET → POST.
- Forward it → still get the **login prompt / 401**.
- Conclusion: auth config covers **both GET and POST**.

### Step 3 — Enumerate allowed methods with OPTIONS

```bash
curl -i -X OPTIONS http://SERVER_IP:PORT/
```

Example response:

```
HTTP/1.1 200 OK
Allow: POST,OPTIONS,HEAD,GET
```

- `Allow:` header shows the server accepts **HEAD** too (default on many web servers).

### Step 4 — Try HEAD
- Change the intercepted request's method from POST → **HEAD**, forward it.
- Result: **no login prompt, no 401** — just an **empty response** (expected for HEAD).
- Check the app: the **Reset function actually executed** — all files deleted.
- **Outcome:** Admin-only functionality triggered **without credentials or admin access**.

---

## 4. Why This Works

- The server's auth config (e.g. `<Limit GET POST>`) only locks down **GET and POST**.
- **HEAD** wasn't included in the `<Limit>` directive, so it bypasses auth entirely.
- HEAD still triggers the **same server-side logic** as GET, just without returning a body — which is exactly enough to fire the "reset" action blindly.

---

## 5. Methodology Checklist (reusable)

1. Identify the **restricted endpoint/directory**.
2. Confirm **scope** of the restriction (single page vs. whole directory).
3. Intercept the **original request method**.
4. Try other **standard verbs** (POST, HEAD, PUT, DELETE, PATCH).
5. Use `curl -i -X OPTIONS <url>` (or similar) to see the **`Allow:` header** — i.e., what the server actually supports.
6. Test each allowed-but-unchecked verb against the restricted endpoint.
7. Confirm **functional impact** even with no visible output (e.g., check app state, not just HTTP response).

---

## 6. Key Takeaways

- `OPTIONS` + the `Allow` header is a fast way to **enumerate accepted HTTP methods** on a server.
- **HEAD** is a classic bypass vector since many admins/devs forget it behaves like GET.
- A **blind bypass** (no response body) can still have a **real, visible side effect** on the app.
- Always verify by checking **application state**, not just the HTTP status code.

---

## 7. Things to Revisit / Work On

- [ ] Practice: run this exact chain (GET → POST → OPTIONS → HEAD) on the HTB exercise
- [ ] Try other verbs mentioned (PUT, DELETE, PATCH) against the same endpoint
- [ ] Try the same technique on a different auth-restricted page to confirm the pattern
- [ ] Note down the exact `<Limit>` config difference between vulnerable vs. secure setups
- [ ] Next section: Bypassing Security Filters (insecure coding type)

---

## 8. My Notes

<!-- Add your own commands, Burp steps, screenshots notes, and lab findings below -->

Question 1
Try to use what you learned in this section to access the 'reset.php' page and delete all files. Once all files are deleted, you should get the flag.

I change the HTTP method from GET to HEAD 

HEAD /admin/reset.php HTTP/1.1
Host: 154.57.164.79:44260
Cache-Control: max-age=0
Sec-Ch-Ua: "Google Chrome";v="156", "Not=A?Brand";v="8", "Chromium";v="156"
Sec-Ch-Ua-Mobile: ?0
Sec-Ch-Ua-Platform: "Linux"
Accept-Language: en-US;q=0.9,en;q=0.8
User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/156.0.0.0 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
Sec-Fetch-Site: none
Sec-Fetch-Mode: navigate
Sec-Fetch-User: ?1
Sec-Fetch-Dest: document
Accept-Encoding: gzip, deflate, br
Connection: close

Answer : HTB{4lw4y5_c0v3r_4ll_v3rb5}