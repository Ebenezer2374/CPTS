# Command Injection: Identifying Filters

> HTB Academy / CPTS: Command Injections module, Identifying Filters section

---

## 1. Core Idea

- Even a **securely coded** app can add **extra mitigations** on top of good coding:
  1. **Blacklisted characters/words** — back-end checks the request for these and denies it if found
  2. **Web Application Firewalls (WAFs)** — broader scope, detect/block many attack types (command injection, SQLi, XSS, etc.)
- This section focuses on: **how filters/WAFs block injections**, and **how to identify what exactly is being blocked**.

---

## 2. The Mitigated Host Checker

- Same **Host Checker** app as before, but now has **mitigations in place**.
- Trying previous working payloads (`;`, `&&`, `||`) now returns: **"invalid input"**.

### What the error tells us

| Where the error appears | What it likely means |
|---|---|
| **In the same output field** (same page/app response) | Blocked by the **PHP app itself** |
| **Different page**, showing info like our IP/request | Likely blocked by a **WAF** |

> ✅ **Key diagnostic tip:** where/how the error is displayed hints at **what layer blocked us** (app-level filter vs. WAF).

---

## 3. Breaking Down the Blocked Payload

**Payload sent:**

```bash
127.0.0.1; whoami
```

**Components (excluding the known-good IP):**
1. Semi-colon character `;`
2. A space character
3. The `whoami` command

**Conclusion:** the app may have:
- Blacklisted a **character**, or
- Blacklisted a **command/word**, or
- **Both**

→ Need to isolate and bypass each independently.

---

## 4. Blacklisted Characters

### Example vulnerable/defensive PHP logic

```php
$blacklist = ['&', '|', ';', ...SNIP...];
foreach ($blacklist as $character) {
    if (strpos($_POST['ip'], $character) !== false) {
        echo "Invalid input";
    }
}
```

- Loops through a list of **blacklisted characters**.
- If **any** blacklisted character is found anywhere in the input → request denied.

---

## 5. Identifying the Blacklisted Character — Method

**Approach: isolate one character at a time, starting from a known-good baseline.**

1. Confirm baseline works: `127.0.0.1` → ✅ works
2. Add one character at a time: `127.0.0.1;` → ❌ "invalid input"
   - **Conclusion: `;` is blacklisted**
3. Repeat this process for each operator from the earlier operators table (`&&`, `||`, `&`, `|`, newline, backticks, `$()`, etc.) to map out **which specific characters are blocked**.

> 🔑 **Technique takeaway:** don't guess the whole filter list — **binary-test characters incrementally** against a known-working baseline payload to isolate exactly what trips the filter.

---

## 6. Key Takeaways

- Layered defenses: **secure coding → blacklists → WAFs** — each is a separate thing to test for.
- **Error display location/format** is a clue to **which layer** blocked the request (app vs WAF).
- When a payload is blocked, **decompose it into its parts** (chars, keywords, spaces) before assuming which part caused it.
- **Test characters one at a time**, building up from a known-good input, to precisely identify blacklisted characters.
- This is a **prerequisite step before attempting any filter bypass** — know exactly what's blocked first.

---

## 7. Quick Checklist: Filter/WAF Identification Workflow

- [ ] Try known-working payload operators (`;`, `&&`, `||`) against the new target
- [ ] Note exact error message and **where/how** it's displayed
- [ ] Determine: app-level filter vs WAF (based on error page/format)
- [ ] Break suspicious payload into individual components (chars, spaces, keywords)
- [ ] Re-test with **one added character at a time** from a known-good baseline
- [ ] Record which character(s) trigger "invalid input"
- [ ] Repeat for all operators in the injection operators table
- [ ] Once characters are mapped, test if **specific commands/words** (e.g. `whoami`) are also blacklisted

---

## 8. Notes / Things To Revisit

- [ ] Continue testing: which of `&&`, `||`, `&`, `|`, `\n`, `` ` ``, `$()` are blacklisted on this lab
- [ ] Next section likely covers: **bypassing** blacklisted characters (encoding, alternate operators, whitespace tricks, etc.) — keep as 06
- [ ] Also test if `whoami` itself (the **command/word**) is blacklisted, separate from the character test
- [ ] Try to identify a WAF vs plain PHP filter using the "different page" indicator on a real target
- [ ] Build a personal table: character tested → blocked? (Y/N) — reusable per target
- [ ] My own notes:
  -
  -

Question 1
Try all other injection operators to see if any of them is not blacklisted. Which of (new-line, &, |) is not blacklisted by the web application?

this works "127.0.0.1%0a" i.e \n for new-line
Answer : new-line 