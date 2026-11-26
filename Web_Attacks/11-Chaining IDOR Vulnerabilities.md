# Chaining IDOR Vulnerabilities

> **Module:** Web Attacks (HTB Academy, CPTS path)
> **Section:** Chaining IDOR Vulnerabilities
> **Status:** Read ✅ | Labs / practice: ⬜

---

## 1. Overview

- Follows on from the previous section: all direct **Insecure Function Call** attempts failed due to `uid`/`uuid`/`role` checks.
- This section tests the **GET** request on the same API — and chains the results into a **full account takeover + privilege escalation** chain.

---

## 2. Information Disclosure — Reading Other Users

- The page itself loads user data via a **GET** to `/profile/api.php` on load.
- **Only authorization present:** `Cookie: role=employee` — no JWT, no session token tied to the specific user.
- **Even if a token existed**, it would only matter if the **back-end actually compares it** to the requested object — otherwise it's irrelevant to access control.

### 2.1 Test: GET another user's data

Response:

```json
{
    "uid": "2",
    "uuid": "4a9bd19b3b8676199592a346051f950c",
    "role": "employee",
    "full_name": "Iona Franklyn",
    "email": "i_franklyn@employees.htb",
    "about": "It takes 20 years to build a reputation and few minutes of cyber-incident to ruin it."
}
```

- **Confirmed: IDOR Information Disclosure.** No access control on GET → any user's full profile (including their real `uuid`) is readable.
- This `uuid` is exactly the missing piece needed to defeat the **PUT uuid-mismatch check** from the previous section.

---

## 3. Modifying Other Users' Details

- With the target's real `uuid` in hand, send a **PUT** to `/profile/api.php/profile/2` using their leaked `uuid` + desired changes.
- **Result:** `200 OK`, **no error** — update succeeds. Confirmed via a follow-up GET.

### 3.1 What This Enables
- **Account takeover via password reset:** change the victim's **email** to one you control → request a password reset → reset link goes to **your** inbox.
- **Stored XSS:** place an XSS payload in a free-text field (e.g. `about`) → executes when the victim (or an admin) views their profile.

---

## 4. Chaining Two IDORs for Privilege Escalation

### Step 1 — Enumerate all users via the Information Disclosure IDOR
- Script-loop GET requests across UIDs (same pattern as earlier mass-enumeration sections) looking for a **privileged role**.

### Step 2 — Find the admin account

```json
{
    "uid": "X",
    "uuid": "a36fa9e66e85f2dd6f5e13cad45248ae",
    "role": "web_admin",
    "full_name": "administrator",
    "email": "webadmin@employees.htb",
    "about": "HTB{FLAG}"
}
```

- Now we know the **exact valid role name**: `web_admin` (previously blocked by "Invalid role" because we didn't know a valid value).

### Step 3 — Set our own role to `web_admin`
- Intercept our own **Update profile** PUT request, set `"role": "web_admin"`.
- **No `Invalid role` error, no access control error** → role updates successfully.
- Confirmed via GET: our profile now shows `"role": "web_admin"`.

> **Key finding:** There is **no back-end restriction on which roles a user can set for themselves** — the only earlier block was not knowing a valid role string.

### Step 4 — Use the new role to perform privileged actions
- Update the `role=` cookie (refresh page, or set manually: `Cookie: role=web_admin`).
- Send a **POST** (create user) request → previously blocked with *"Creating new employees is for admins only"*.
- **Result:** `200 OK` — **user successfully created**, confirmed via GET.

---

## 5. The Full Attack Chain

1. **IDOR Information Disclosure** (GET, no access control) → leak any user's `uuid`, `role`, and PII.
2. Use a leaked `uuid` → **IDOR Insecure Function Call** (PUT) → modify another user's details (email takeover / stored XSS).
3. Enumerate all users via #1 → find an **admin account** → learn the **valid privileged role name**.
4. Use that role name in a PUT on **our own** profile → **self-escalate** to `web_admin` (no role-assignment restriction server-side).
5. With the escalated role (reflected via cookie), **POST/DELETE** become available → **create or delete arbitrary users**.
6. With `web_admin`, **mass assignment** becomes possible: loop all `uuid`s and PUT changes to every user (e.g. mass email change, mass stored-XSS injection).

---

## 6. Key Takeaways

- **IDOR Information Disclosure and IDOR Insecure Function Calls are rarely isolated** — leaked data (uuid, valid role names) is often the exact key needed to defeat another endpoint's validation.
- A role/permission field is **not secure** just because an *arbitrary* value is rejected ("Invalid role") — if the **valid values themselves are discoverable** via another leak, the check provides no real protection.
- **Self-service role assignment with no server-side whitelist/authorization check** is a critical flaw — a user should never be able to simply "ask for" a privileged role in the same way they update their own name/email.
- Once an attacker can modify **any** user's profile, this opens multiple secondary attack paths: **account takeover (password reset via email change)**, **stored XSS**, and **mass data manipulation**.
- "No valid role name" is a weak protection — once discovered (through legitimate-looking data from an info-disclosure bug), it's trivially bypassed.

---

## 7. Methodology Checklist (reusable)

1. Test the **GET** method on any API already tested for write operations — info disclosure is often overlooked.
2. If GET leaks internal identifiers (`uuid`, role names, tokens) → **immediately revisit earlier blocked write attempts** using the newly leaked values.
3. Enumerate **all objects** (users) via the info-disclosure endpoint to hunt for **privileged accounts**.
4. Once a privileged role name is known, test whether **self-assignment** of that role is possible (no whitelist enforced).
5. After privilege escalation, **re-test previously blocked actions** (create/delete/admin-only functions) with the new role/cookie.
6. Consider and test **downstream attacks** enabled by write access: password-reset hijack via email change, stored XSS via free-text fields, mass assignment across all users.

---

## 8. Things to Revisit / Work On

- [ ] Practice the exercise: write a script to enumerate all users via GET and find the admin account
- [ ] Practice self-escalating role via PUT once the valid role name is known
- [ ] Practice creating/deleting a user once privilege escalation succeeds
- [ ] **Do the challenge:** write a script that retrieves all `uuid`s and sends a PUT to change every user's email to one you choose (mass assignment)
- [ ] Think through how to responsibly test/report the email-change → password-reset takeover chain in a real engagement
- [ ] Think through a stored-XSS payload for the `about` field and where it would execute (victim profile page vs. admin view)
- [ ] Next section: likely IDOR Prevention, then module moves to XXE Injection
- [ ] Skills assessment for IDOR (full module)

---

## 9. My Notes

<!-- Add your own scripts, payloads, and lab findings below -->

Question 1
Try to change the admin's email to 'flag@idor.htb', and you should get the flag on the 'edit profile' page.

### so i tranfered the request to repeater on burpsuite 
"GET /profile/api.php/profile/1"
### i change the 1 to 10, and it happens to be an admin. i change the request method to "PUT" and i modify the email value to  'flag@idor.htb', and send the request. 

Answer : HTB{1_4m_4n_1d0r_m4573r}

