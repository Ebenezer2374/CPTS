# Command Injection: Bypassing Space Filters

> HTB Academy / CPTS: Command Injections module, Bypassing Space Filters section

---

## 1. Core Idea

- Many injection operators get blacklisted, but **bypasses exist for most filters**.
- This module demonstrates bypass concepts on **Linux**, with the idea that once the logic is understood, it can be applied to research **other bypass types** and also to **mitigate** them.

---

## 2. Bypassing Blacklisted Operators — New-Line Character

- Most injection operators (`;`, `&&`, `||`, etc.) end up **blacklisted**.
- The **new-line character** (`%0a`) is **usually NOT blacklisted**:
  - It may be genuinely needed elsewhere in legitimate input.
  - It works as a command separator on **both Linux and Windows**.

### Test

- **Payload:** `127.0.0.1%0a`
- **Result:** request **not denied**, ping output returned.
- ✅ **New-line (`%0a`) confirmed usable as the injection operator** on this target.

---

## 3. Bypassing Blacklisted Spaces

### First attempt with the new operator

- **Payload:** `127.0.0.1%0a whoami` (i.e. `127.0.0.1%0a+whoami` URL-encoded)
- **Result:** still **"Invalid input"** → something else is still being filtered.

### Isolating the cause — same incremental method as before

- Add just the next character (**space**) and test.
- **Result:** still blocked.
- ✅ **Conclusion: the space character is blacklisted.**

> Space is a very commonly blacklisted character, especially where input is expected to have none (e.g. an IP field).

---

## 4. Space Bypass Techniques

### 4.1 Using Tabs (`%09`)

- Both **Linux and Windows** treat **tabs between arguments** the same as spaces.
- **Payload:** `127.0.0.1%0a%09whoami`
- **Result:** request **accepted**, ping output returned.
- ✅ **Tab bypasses the space filter.**

### 4.2 Using `$IFS` (Internal Field Separator)

- `$IFS` is a **Linux environment variable**.
- **Default value:** space + tab — exactly what's needed between command arguments.
- Use `${IFS}` wherever a space is needed; the shell expands it to a space (or tab).
- **Payload:** `127.0.0.1%0a${IFS}whoami`
- **Result:** request **not denied** → space filter bypassed again.

### 4.3 Using Bash Brace Expansion

- **Brace expansion** automatically inserts spaces between comma-separated arguments inside `{}`.

```shellsession
cybercheckmate@htb[/htb]$ {ls,-la}

total 0
drwxr-xr-x 1 21y4d 21y4d   0 Jul 13 07:37 .
drwxr-xr-x 1 21y4d 21y4d   0 Jul 13 13:01 ..
```

- Command executes successfully **with zero literal spaces** in the input.
- **Applied to injection:** `127.0.0.1%0a{ls,-la}`

### Further reading

- **PayloadsAllTheThings** — page on writing commands without spaces (more bypass methods beyond these four).

---

## 5. Key Takeaways

- **New-line (`%0a`)** is often overlooked by blacklists and makes a solid fallback injection operator.
- **Space** is one of the most commonly filtered characters — always have bypasses ready.
- Four space-bypass techniques learned here:
  1. **Tab** → `%09`
  2. **`${IFS}`** environment variable
  3. **Brace expansion** → `{cmd,arg1,arg2}`
  4. (External resource: PayloadsAllTheThings has more)
- Same **incremental, one-character-at-a-time** method from the "Identifying Filters" section is reused here to pinpoint exactly what's blocked.
- Bypass research mindset: understand **why** a technique works (shell-level behavior), not just memorize the payload — makes it easier to find/adapt new bypasses later.

---

## 6. Quick Reference: Space Bypass Cheat Sheet

| Method | Syntax Example | Notes |
|---|---|---|
| Tab | `%09` (URL-encoded tab) | Works on Linux & Windows |
| `$IFS` | `${IFS}` | Linux only; default = space + tab |
| Brace Expansion | `{ls,-la}` | Bash feature; no literal space needed |
| New-line (as operator, not space fix) | `%0a` | Often not blacklisted; separates commands |

---

## 7. Quick Checklist: Space Filter Bypass Workflow

- [ ] Confirm which operator bypasses the operator blacklist (try `%0a` first)
- [ ] Re-test full payload with injected command — check if still blocked
- [ ] Incrementally isolate: is it the **space** causing the block?
- [ ] Try tab (`%09`) in place of space
- [ ] Try `${IFS}` in place of space
- [ ] Try brace expansion for the injected command (`{cmd,arg}`)
- [ ] Check PayloadsAllTheThings for additional techniques if all above fail

---

## 8. Notes / Things To Revisit

- [ ] Look up **PayloadsAllTheThings – commands without spaces** page and save extra techniques
- [ ] Test all 4 methods against the actual lab exercise, not just read about them
- [ ] Next section likely covers: bypassing **blacklisted commands/keywords** (e.g. `whoami` itself being blocked) — keep as 07
- [ ] Explore Windows-equivalent space bypasses (since this section focused on Linux)
- [ ] My own notes:
  -

Question 1
Use what you learned in this section to execute the command 'ls -la'. What is the size of the 'index.php' file?

I used this payload in the request : ip=127.0.0.1%0a{ls,-la}
Answer : 1613