# Intro to IDOR (Insecure Direct Object References)

> **Module:** Web Attacks (HTB Academy, CPTS path)
> **Section:** Intro to IDOR
> **Status:** Read ✅ | Labs / practice: ⬜

---

## 1. Core Concept

- **IDOR** = one of the **most common** web vulnerabilities, with potentially **significant impact**.
- Occurs when a web app exposes a **direct reference to an object** (file, DB record, etc.) that the user can **directly control** to access **other similar objects**.
- If **any** user can access **any** resource due to a **lack of solid access control**, the system is vulnerable.
- **Why it's so pervasive:**
  - Building a solid access control system is **very challenging**.
  - **Automating detection** of access control weaknesses is also difficult → vulnerabilities often reach production unnoticed.

### Classic Example
- A user downloads their file: `download.php?file_id=123`
- Try: `download.php?file_id=124`
- If there's **no proper back-end access control**, you can access **any file** by changing the ID.
- IDs are often **easily guessable** (sequential), making mass enumeration possible.

---

## 2. What Actually Makes It a Vulnerability

- **Exposing a direct reference alone is NOT a vulnerability.**
- It becomes exploitable when combined with a **weak/missing access control system**.
- Many apps restrict access by **hiding pages/functions/APIs** from the UI — but if a user obtains the link/endpoint (shared, guessed, leaked), does the **back-end** still check if they're allowed to access that specific resource?
  - If there's **no back-end check comparing user identity to the resource's access list** → yes, they can access it.
- Solid mitigation approach mentioned: **Role-Based Access Control (RBAC)**.
- **Key takeaway:** IDOR exists mainly because of **missing back-end access control**, not just because of the reference itself.

### Common Failure Pattern
- No back-end access control at all → **any authenticated user can access any other user's data**.
- The only thing "protecting" data is the **front-end UI** (which only *displays* the user's own data).
- Manually crafting/modifying HTTP requests can reveal **full access to all users' data**.

### Why Even Big Companies Have This
- A **basic** access control system is hard enough to build.
- A **comprehensive** one that covers the whole app without breaking functionality is even harder.
- This is why IDOR/Access Control bugs have been found even in apps like **Facebook, Instagram, Twitter**.

---

## 3. Impact of IDOR Vulnerabilities

| Type | Description |
|---|---|
| **IDOR Information Disclosure** | Accessing private files/resources of other users (personal files, credit card data, etc.) |
| **Data Modification / Deletion** | Depending on the reference, may allow editing or deleting other users' data → possible **account takeover** |
| **IDOR Insecure Function Calls** | Calling **admin-only functions/APIs** (hidden in front-end only) as a standard user → privilege escalation if back-end doesn't explicitly block non-admins |

- Typical attacker workflow:
  1. Identify direct references (DB IDs, URL params).
  2. Test patterns against them (increment, guess, enumerate).
  3. Determine whether data can be **read, modified, or deleted** for arbitrary users.
- Worst case: **Insecure Function Calls** → calling admin APIs as a normal user → changing passwords, granting roles → **full application takeover**.

---

## 4. Key Takeaways

- IDOR's root cause = **lack of back-end access control**, not the reference itself.
- **Front-end hiding ≠ security.** If the back-end doesn't verify ownership/permissions, hidden links/params are still exploitable.
- Impact ranges from **info disclosure** → **data tampering** → **privilege escalation / full takeover**.
- Found even in massive, well-resourced applications — a reminder that **comprehensive access control is genuinely hard** to get right.

---

## 5. Things to Revisit / Work On

- [ ] Next section: likely IDOR identification/exploitation