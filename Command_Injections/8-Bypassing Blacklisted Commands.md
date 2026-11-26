# Command Injection: Bypassing Blacklisted Commands

> HTB Academy / CPTS: Command Injections module, Bypassing Blacklisted Commands section

---

## 1. Core Idea

- Character filters and **command/word filters** are **different problems** requiring different bypass methods.
- A command blacklist = a list of **blocked words** (e.g. `whoami`, `cat`).
- Bypass strategy: **obfuscate the command** so it no longer matches the blacklisted string, while still **executing identically** when run by the shell.
- This section covers **basic manual obfuscation**; more advanced/automated obfuscation tools are covered later.

---

## 2. Rediscovering the Command Blacklist

- Even after bypassing **character filters** (space, `;`, etc. from previous sections), re-adding `whoami` still triggers **"Invalid input"**.
- This points to a **separate filter layer**: a **command blacklist**, independent of the character blacklist.

### Example PHP command blacklist

```php
$blacklist = ['whoami', 'cat', ...SNIP...];
foreach ($blacklist as $word) {
    if (strpos('$_POST['ip']', $word) !== false) {
        echo "Invalid input";
    }
}
```

- Checks user input against a list of **exact blacklisted words**.
- **Key weakness:** it looks for an **exact string match**. Sending a **slightly different but functionally identical** command can slip past it.

---

## 3. Obfuscation Technique: Quotes (Linux & Windows)

- Shells (Bash, PowerShell) **ignore certain characters** inserted mid-command and still execute it correctly.
- **Quotes** (`'` single, `"` double) are the easiest and work on **both Linux and Windows**.

### Example — single quotes

```shellsession
21y4d@htb[/htb]$ w'h'o'am'i

21y4d
```

### Example — double quotes

```shellsession
21y4d@htb[/htb]$ w"h"o"am"i

21y4d
```

### Rules for quote obfuscation

- ❌ **Cannot mix** quote types (`'` and `"` together)
- ✅ **Number of quotes must be even**

### Applied to the full payload

- **Payload:** `127.0.0.1%0aw'h'o'am'i`
- **Result:** request succeeds, ping + `whoami` output returned.
- ✅ **Quote obfuscation bypasses the command blacklist.**

---

## 4. Obfuscation Technique: Linux-Only Characters

- Characters ignored by **Bash specifically** (not quotes):
  - **Backslash** `\`
  - **Positional parameter** `$@`
- **Difference from quotes:** the count does **NOT** need to be even — a **single** character can be inserted and it still works.

### Examples

```bash
who$@ami
w\ho\am\i
```

**Exercise (to try myself):**
- Test both examples in the actual payload
- If either **fails**, it likely means a **character** used in the obfuscation (e.g. `\` or `$`/`@`) is itself **blacklisted**
- If so: apply the **character bypass techniques** from the previous section (env var substring extraction, ASCII shifting) to smuggle in the obfuscation character too

---

## 5. Obfuscation Technique: Windows-Only Characters

- **Caret (`^`)** is ignored mid-command in **Windows CMD**.

### Example

```cmd
C:\htb> who^ami

21y4d
```

---

## 6. Key Takeaways

- **Two distinct filter layers** to defeat separately: **character blacklist** vs **command/word blacklist**.
- Command blacklists are often **exact-string-match** based → trivially bypassed by **inserting shell-ignored characters** mid-word.
- **Cross-platform option:** quotes (`'` or `"`) — easy, but must be **even in count** and **not mixed**.
- **Linux-only options:** `\` and `$@` — **no even-count requirement**, can insert just one.
- **Windows-only option:** `^` (CMD).
- If an obfuscation character itself gets blocked, **combine techniques**: use last section's character-bypass methods to produce the obfuscation character without typing it directly.
- This is **manual/basic obfuscation** — next step up is **dedicated obfuscation tools** for more complex/automated evasion.

---

## 7. Quick Reference: Command Obfuscation Cheat Sheet

| Technique | Platform | Count Requirement | Example |
|---|---|---|---|
| Single quotes `'` | Linux & Windows | Even number | `w'h'o'am'i` |
| Double quotes `"` | Linux & Windows | Even number | `w"h"o"am"i` |
| Backslash `\` | Linux only | Any number (even 1) | `w\ho\am\i` |
| Positional parameter `$@` | Linux only | Any number (even 1) | `who$@ami` |
| Caret `^` | Windows CMD only | Any number | `who^ami` |

---

## 8. Quick Checklist: Command Blacklist Bypass Workflow

- [ ] Confirm character filters are already bypassed (from previous section)
- [ ] Re-test known command (e.g. `whoami`) — if blocked, suspect a **command blacklist**
- [ ] Try quote obfuscation first (works cross-platform): insert `'` or `"` between letters, even count, no mixing
- [ ] If on Linux, also try `\` or `$@` insertion (odd counts OK)
- [ ] If on Windows CMD, try `^` insertion
- [ ] If obfuscation itself gets blocked, apply character-bypass techniques to the obfuscation character
- [ ] Confirm final payload executes and returns expected output

---

## 9. Notes / Things To Revisit

- [ ] **Do the exercise:** test `$@` and `\` obfuscation against the lab; debug via character-bypass techniques if blocked
- [ ] Practice building one payload combining: operator bypass + space bypass + command obfuscation, all in one go
- [ ] Next section: **advanced command obfuscation techniques / tools** — keep as 09
- [ ] Look into automated obfuscation tools (mentioned but not yet covered) once reached
- [ ] Build a personal "full bypass payload" template combining everything learned 01–08
- [ ] My own notes:
  -
  -

Question 1
Use what you learned in this section find the content of flag.txt in the home folder of the user you previously found.

I used this payload for listing the files i the users directory:
ip=127.0.0.1%0als${IFS}${PATH:0:1}home${PATH:0:1}1nj3c70r

Then this for seeing the file content:
ip=127.0.0.1%0ac'a't${IFS}${PATH:0:1}home${PATH:0:1}1nj3c70r${PATH:0:1}flag.txt

Answer : HTB{b451c_f1l73r5_w0n7_570p_m3}