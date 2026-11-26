# Identifying IDORs

> **Module:** Web Attacks (HTB Academy, CPTS path)
> **Section:** Identifying IDORs
> **Status:** Read ✅ | Labs / practice: ⬜

---

## 1. URL Parameters & APIs

- First step: find **Direct Object References** in HTTP requests whenever a resource/file is retrieved.
- Look for params like `?uid=1` or `?filename=file_1.pdf`.
- Can appear in: **URL parameters, APIs, and HTTP headers (e.g. cookies)**.
- **Basic test:** increment/change the value — `?uid=2`, `?filename=file_2.pdf`.
- Can also **fuzz** thousands of variations to find hits.
- **Any successful access to data that isn't yours = IDOR.**

---

## 2. AJAX Calls (Front-End Recon)

- Some apps insecurely place **all function calls** (including admin-only ones) in front-end JS, just **hiding/disabling** them based on role.
- Even without an admin account, you may find **admin functions sitting in the JS source**.
- Review front-end JavaScript for **AJAX calls** containing direct object references.

### Example

```javascript
function changeUserPassword() {
    $.ajax({
        url:"change_password.php",
        type: "post",
        dataType: "json",
        data: {uid: user.uid, password: user.password, is_admin: is_admin},
        success:function(result){
            //
        }
    });
}
```

- This function might **never trigger** in the UI for a non-admin — but if it's visible in the JS, you can **call it manually** and test whether the back-end actually enforces the `is_admin` check.
- Same approach applies to **back-end source code** if available (e.g. open-source apps).

---

## 3. Understanding Hashing/Encoding of References

Not all object references are plain sequential numbers — some are **encoded** or **hashed**. Both can still be exploitable **if there's no back-end access control**.

### 3.1 Encoded References

- Example: `?filename=ZmlsZV8xMjMucGRm` → recognizable as **Base64** by its character set.
- Decode → `file_123.pdf`
- Modify → `file_124.pdf` → re-encode → `?filename=ZmlsZV8xMjQucGRm`
- If this returns data → **IDOR confirmed**.

### 3.2 Hashed References

- Example: `download.php?filename=c81e728d9d4c2f636f067f89cc14862c` — looks secure at first glance.
- **Check the source code** for what's being hashed:

```javascript
$.ajax({
    url:"download.php",
    type: "post",
    dataType: "json",
    data: {filename: CryptoJS.MD5('file_1.pdf').toString()},
    success:function(result){
        //
    }
});
```

- If the **hashing logic is visible** (e.g. in front-end JS), you can **calculate hashes for other filenames** yourself (e.g. `MD5('file_2.pdf')`).
- If the algorithm isn't obvious, use a **hash identifier tool** to determine it, then try to reproduce hashes for guessed object names.
- If you can calculate valid hashes for files that aren't yours and download them → **IDOR confirmed**.

> **Key point:** Encoding/hashing an object reference is **not the same as securing it**. It only adds obscurity, not access control.

---

## 4. Compare User Roles (Advanced IDOR Testing)

- For deeper testing, **register multiple user accounts** and compare their requests/object references side by side.
- Goal: understand **how identifiers are structured/calculated**, then try computing/guessing them for other users.

### Example

User1's API call to view their salary:

```json
{
  "attributes" : 
    {
      "type" : "salary",
      "url" : "/services/data/salaries/users/1"
    },
  "Id" : "1",
  "Name" : "User1"
}
```

- User2 doesn't naturally have these parameters — but if you **replay the same call while logged in as User2**, and the app only checks for a **valid session** (not ownership), it may return User1's data anyway.
- **This is IDOR** if the back-end has no comparison between "who is calling" and "whose data is being requested."
- Even if you **can't calculate** another user's exact parameters, finding this behavior still reveals a **back-end access control weakness** worth exploring further.

---

## 5. Key Takeaways

- IDOR hunting = **systematically searching for object references** across URL params, APIs, headers/cookies, and front-end JS.
- **Obscurity (encoding/hashing) ≠ security** — if you can reverse or recompute the reference, and there's no access control, it's still exploitable.
- **Front-end-only restrictions are not real restrictions** — always test hidden/disabled functions directly against the back-end.
- Using **multiple test accounts** is one of the most powerful techniques: compare requests to reverse-engineer identifier logic and test cross-account access.
- Even a "failed" IDOR attempt (can't calculate the ID) can reveal that **access control itself is broken**, worth escalating investigation.

---

## 6. Methodology Checklist (reusable)

1. Capture/intercept requests for **every resource**, note object references.
2. Try **increment/fuzz** on numeric/sequential IDs.
3. Review **front-end JS** for hidden AJAX calls / admin endpoints.
4. If reference looks encoded → **decode, identify pattern, re-encode modified values**.
5. If reference looks hashed → **check source for hashing logic**, or use a **hash identifier tool**, then attempt to recompute for other targets.
6. Register **2+ accounts**, compare their requests, and attempt **cross-account replay**.
7. Flag any case where a request succeeds using **only a valid session** (no ownership check) as an access control weakness, even if full exploitation isn't achieved yet.

---

## 7. Things to Revisit / Work On

- [ ] Practice spotting object references in Burp traffic (Proxy/HTTP history)
- [ ] Practice identifying Base64 vs hex vs other encodings by character set
- [ ] Try a hash-identifier tool (e.g. `hashid`, `hash-identifier`) on a sample hash
- [ ] Build a small script to brute-force/calculate MD5 hashes for guessed filenames
- [ ] Set up two test accounts in a lab app and compare their API calls
- [ ] Next section: likely IDOR exploitation techniques / prevention
- [ ] Skills assessment for IDOR

---

## 8. My Notes

<!-- Add your own notes, example endpoints, and lab findings below -->