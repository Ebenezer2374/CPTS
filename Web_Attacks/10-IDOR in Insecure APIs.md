# IDOR in Insecure APIs

> **Module:** Web Attacks (HTB Academy, CPTS path)
> **Section:** IDOR in Insecure APIs
> **Status:** Read ✅ | Labs / practice: ⬜

---

## 1. Overview

- Up to now: **IDOR Information Disclosure** (reading files/resources we shouldn't).
- This section: **IDOR Insecure Function Calls** — using IDOR in **APIs/functions** to **perform actions** as another user.
- Possible impact of Insecure Function Call IDORs:
  - Change another user's **private information**
  - **Reset another user's password**
  - **Make purchases** using another user's payment info
- These two IDOR types are often **chained**: leak info via **Information Disclosure IDOR**, then use it to pull off an **Insecure Function Call IDOR**.

---

## 2. Identifying the Insecure API

- Target: Employee Manager → **Edit Profile** page.
- Editable fields in the UI: **Full Name, Email, About Me**.
- Intercepting the **Update profile** action shows a **PUT** request to:

```
/profile/api.php/profile/1
```

### 2.1 HTTP Method Meaning (REST convention)
| Method | Typical Use |
|---|---|
| GET | Retrieve item details |
| POST | Create new item |
| PUT | Update item details |
| DELETE | Delete item |

### 2.2 The Request Body

```json
{
    "uid": 1,
    "uuid": "40f5888b67c748df7efba008e7c2f9d2",
    "role": "employee",
    "full_name": "Amy Lindon",
    "email": "a_lindon@employees.htb",
    "about": "A Release is like a boat. 80% of the holes plugged is not good enough."
}
```

- Beyond the editable fields, there are **hidden/extra parameters**: `uid`, `uuid`, and crucially **`role`**.
- **Role is also reflected client-side** via a cookie: `Cookie: role=employee`.
- **Core issue:** access-control-relevant data (`role`, `uid`, `uuid`) is being sent **from the client**, meaning it's potentially **attacker-controlled**, unless the back-end independently verifies it.

---

## 3. Exploitation Attempts (and What Got Blocked)

Things worth trying against an API like this:
1. Change `uid` to another user's ID → account takeover attempt
2. Change another user's details directly
3. Create new users / delete existing users
4. Escalate `role` to something more privileged (e.g. `admin`)

### 3.1 Attempt: Change `uid` directly
- Send `"uid": 2` while hitting endpoint `/profile/api.php/profile/1`.
- **Result:** `uid mismatch`.
- **Why:** Back-end compares the **JSON `uid`** against the **URL endpoint's ID** (`/1`). A control exists here.

### 3.2 Attempt: Target another user's endpoint + matching uid
- Change endpoint to `/profile/api.php/profile/2` **and** set `"uid": 2` (to dodge the mismatch check).
- **Result:** `uuid mismatch`.
- **Why:** Back-end also checks that the **`uuid` in the request matches the target user's actual `uuid`**. Since we only know our own `uuid`, this fails — a **second** control layer.

### 3.3 Attempt: Create a new user (POST)
- Change method to **POST**, target a new `uid`.
- **Result:** `Creating new employees is for admins only`.

### 3.4 Attempt: Delete a user (DELETE)
- **Result:** `Deleting employees is for admins only`.
- **Likely mechanism:** Authorization checked via the **`role=employee` cookie** — seemingly the **only** authorization signal in play.

### 3.5 Attempt: Escalate own role
- Try setting `"role": "admin"` (or similar) directly.
- **Result:** `Invalid role` — role doesn't update.
- **Why:** Without knowing a **valid role name** recognized by the back-end, this fails outright.

---

## 4. Where This Leaves Us

- All **direct Insecure Function Call** attempts failed due to back-end checks:
  - `uid` must match the endpoint.
  - `uuid` must match the target user's real `uuid`.
  - Admin-only actions blocked (role cookie check).
  - Role escalation blocked (invalid/unknown role name).
- **Conclusion so far:** The **PUT/POST/DELETE (function call)** side looks reasonably defended — but that's **not the whole API**.
- **Untested so far: the GET request** (reading another user's profile data).
  - If **GET** has **no access control**, it could leak:
    - Another user's **real `uuid`** → defeats the uuid-mismatch check in §3.2
    - A **valid role name** (e.g. seeing an admin account's `role` field) → defeats the invalid-role check in §3.5
  - This is the classic **IDOR chaining pattern**: use an **Information Disclosure IDOR** to gather the exact values (`uuid`, valid `role` string) needed to defeat the **Function Call IDOR**'s checks.

---

## 5. Key Takeaways

- **Hidden/extra JSON parameters** (`uid`, `uuid`, `role`) sent from client → server are a major red flag — always inspect the **full request body**, not just the fields visible in the UI form.
- **Client-controlled authorization** (role in a cookie or JSON body) is inherently risky unless the back-end **independently re-verifies** it server-side against a trusted source (e.g. session/DB), not just trusts what the client sends.
- Back-end checks that **block direct exploitation** (uid-vs-endpoint match, uuid match, role validation) don't mean the app is secure overall — **always test every HTTP method** (GET especially) on the same endpoint.
- **IDOR Information Disclosure + IDOR Insecure Function Calls chain together**: data leaked via one can supply exactly the missing piece (uuid, valid role name) to defeat the other.

---

## 6. Methodology Checklist (reusable)

1. Use a feature's normal UI flow once, then **intercept the request** (Burp) to see the real API call.
2. Identify **HTTP method** used (GET/POST/PUT/DELETE) and what that implies (read/create/update/delete).
3. List **every parameter** in the request body — including ones **not shown in the UI form**.
4. Check for **client-side-controlled authorization** (cookies like `role=`, hidden JSON fields like `role`, `is_admin`).
5. Systematically test each "offensive" idea:
   - Change your own `uid`/`uuid` to someone else's.
   - Target another user's endpoint.
   - Try other HTTP methods on the same endpoint (POST to create, DELETE to remove).
   - Try privilege escalation (role/permission fields).
6. Note **exactly which check blocked each attempt** (error message is often very descriptive — "uid mismatch" vs "uuid mismatch" vs "Invalid role" each reveal a different validation layer).
7. **Don't stop at failure** — test the **read (GET)** side of the same API for Information Disclosure, since leaked data can defeat the write-side checks.

---

## 7. Things to Revisit / Work On

- [ ] **Do the exercise:** test the GET request on `/profile/api.php/profile/<uid>` for Information Disclosure IDOR
- [ ] If GET leaks other users' `uuid` → retry the "change another user's details" attack from §3.2 with the correct uuid
- [ ] If GET leaks an admin account's `role` string → retry the role escalation attack from §3.5 with that exact value
- [ ] Map out all four API verbs (GET/POST/PUT/DELETE) on this endpoint and document which are protected vs not
- [ ] Review how `role` cookies/JWTs should actually be validated server-side (session lookup vs. trusting client input)
- [ ] Next section: likely continuation — full exploitation chain (Info Disclosure → Function Call) or IDOR Prevention
- [ ] Skills assessment for IDOR

---

## 8. My Notes

<!-- Add your own requests, responses, and findings as you work through the GET-request exercise below -->

Question 1
Try to read the details of the user with 'uid=5'. What is their 'uuid' value?

 Hint

Simply send a get request to the API endpoint ending with /5

### I change the request method to Get from POST, then and change to /5

REQUEST:

GET /profile/api.php/profile/5 HTTP/1.1
Host: 154.57.164.80:37208
User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:158.0) Gecko/20100101 Firefox/158.0
Accept: */*
Accept-Language: en-US,en;q=0.9
Accept-Encoding: gzip, deflate, br
Referer: http://154.57.164.80:37208/profile/index.php
Origin: http://154.57.164.80:37208
Connection: keep-alive
Cookie: role=employee
Priority: u=0

RESPONSE:
HTTP/1.1 200 OK
Date: Mon, 23 Nov 2026 16:31:25 GMT
Server: Apache/2.4.41 (Ubuntu)
Vary: Accept-Encoding
Content-Length: 177
Keep-Alive: timeout=5, max=100
Connection: Keep-Alive
Content-Type: text/html; charset=UTF-8

{"uid":"5","uuid":"eb4fe264c10eb7a528b047aa983a4829","role":"employee","full_name":"Callahan Woodhams","email":"c_woodhams@employees.htb","about":"I don't like quoting others!"}

Answer : eb4fe264c10eb7a528b047aa983a4829