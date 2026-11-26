# IDOR Prevention

> **Module:** Web Attacks (HTB Academy, CPTS path)
> **Section:** IDOR Prevention
> **Status:** Read ✅ | Labs / practice: ⬜

---

## 1. Overview

- IDOR's root cause = **improper back-end access control**.
- Prevention requires **two layers**, applied in order:
  1. **Object-Level Access Control** (the real fix)
  2. **Secure Object Referencing** (a hardening measure on top)

---

## 2. Object-Level Access Control

- Access control should be **central to the web app's design**, not bolted on.
- Needs a **centralized, role/permission-based structure** across the entire app.
- Core mechanism: **Role-Based Access Control (RBAC)**, mapped to **every object and resource**.
- On every request: check the requester's **role/privileges** against the **specific object** being requested — allow only if authorized.

### 2.1 Example — Secure Access Control Rule

```javascript
match /api/profile/{userId} {
    allow read, write: if user.isAuth == true
    && (user.uid == userId || user.roles == 'admin');
}
```

- Logic:
  - User must be **authenticated** (`user.isAuth == true`)
  - **AND** either:
    - Their `uid` (from the **back-end-resolved session/token**) matches the `userId` in the request, **OR**
    - Their role (also back-end-resolved) is `admin`
- **Critical distinction from the vulnerable examples earlier in the module:** `user.uid` and `user.roles` here come from the **user's authenticated session/token on the back-end**, NOT from a value the client sent in the request body or a cookie.

### 2.2 Why This Matters (tie-back to earlier sections)
- Earlier in the module: `role` was stored in **user details / cookies**, both **client-controlled** → trivially escalated by just changing the value sent.
- **The fix:** roles/permissions must be **resolved server-side** from a trusted source (e.g. authenticated session, server-side DB lookup) — **never trust a role value handed to you by the client.**

> RBAC design itself is a deep topic — this section only covers its relevance to IDOR specifically.

---

## 3. Object Referencing (Secondary Hardening)

- The core problem is **broken access control** ("Insecure"). Having **direct references** ("Direct Object Referencing") is what makes broken access control **easy to find and exploit**.
- **Direct references can still be used safely** — but only **on top of** a solid access control system (§2).

### 3.1 Rules for Safer References
- **Never** use cleartext or simple/predictable patterns (e.g. `uid=1`).
- Use **strong, unique, unpredictable references**:
  - **Salted hashes**
  - **UUIDs** (e.g. UUID v4: `89c9b29b-d19f-4515-b2dd-abb6e693eb20`)
- Map the UUID to the actual object in the **back-end database** — the UUID itself carries no guessable structure.

### 3.2 Vulnerable Example (for contrast)

```php
$uid = intval($_REQUEST['uid']);
$query = "SELECT url FROM documents where uid=" . $uid;
$result = mysqli_query($conn, $query);
$row = mysqli_fetch_array($result);
echo "<a href='" . $row['url'] . "' target='_blank'></a>";
```

- Uses a **raw sequential `uid`** directly in the query — trivially enumerable (as seen in the Mass IDOR Enumeration section).

### 3.3 Important Implementation Rule
- **Never calculate hashes/references on the front-end** (as seen in the "Bypassing Encoded References" section — front-end hashing logic was fully reversible).
- **Generate references when the object is created**, store them server-side, and build a **database mapping** for quick cross-referencing.

### 3.4 Limitations of UUIDs Alone
- UUIDs can make IDOR **harder to detect/test for**, which is a double-edged sword — it doesn't mean the vulnerability is gone, just **harder to find**.
- This is why **object referencing is always the second step**, after access control — never a replacement for it.
- Even with strong UUIDs, **broken access control is still exploitable** via other means, e.g. **replaying one user's valid request using another user's session** (as demonstrated in the "Chaining IDOR Vulnerabilities" section).

---

## 4. Key Takeaways

- **Access control is the real fix.** Object referencing only reduces discoverability, not actual risk.
- Roles/permissions must be resolved **server-side from a trusted source** (session/token lookup), never trusted from client-supplied cookies or JSON fields.
- Use **UUIDs or salted hashes**, generated and stored **server-side at object creation time** — never computed client-side, never sequential/predictable.
- **Both layers together** (strong access control + strong referencing) = the combination needed to be "relatively safe" against IDOR — neither one alone is sufficient.

---

## 5. Module-Wide Summary: IDOR Fix Checklist

- [ ] Implement **RBAC** (or equivalent) at the object level, not just the page/route level
- [ ] Resolve user identity & role from an **authenticated session/token server-side** — never from client-supplied data
- [ ] Compare the **requester's permissions** against **the specific object** on every single request
- [ ] Replace sequential/predictable IDs with **UUIDs or salted hashes**
- [ ] Generate and store references **server-side at creation time** — never compute them in front-end JS
- [ ] Remember UUIDs reduce discoverability but do **not** replace access control
- [ ] Still test for broken access control even when references are strong (e.g. session replay across users)

---

## 6. Things to Revisit / Work On

- [ ] Review RBAC design patterns in more depth (separate study topic — "vast topic" per the material)
- [ ] Practice spotting client- vs. server-resolved identity/role in real API traffic
- [ ] Review UUID versions (v4 vs others) and when each is appropriate
- [ ] Revisit this checklist when reviewing code/configs in future labs or pentests
- [ ] **This closes out the IDOR sub-topic** — next up: XML External Entity (XXE) Injection
- [ ] Skills assessment for IDOR (if not already done)

---

## 7. My Notes

<!-- Add your own notes, RBAC design ideas, and review findings below -->