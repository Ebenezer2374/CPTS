# Command Injection: Bypassing Other Blacklisted Characters

> HTB Academy / CPTS: Command Injections module, Bypassing Other Blacklisted Characters section

---

## 1. Core Idea

- Beyond operators and spaces, **slash (`/`) and backslash (`\`)** are very commonly blacklisted.
- Reason: they're **necessary for specifying directories** in both Linux and Windows, so filters often target them.
- Goal: produce any needed character **without typing it directly** in the payload.

---

## 2. Linux Techniques

### 2.1 Environment Variable Substring Extraction

- There's no `${IFS}`-style dedicated variable for `/` or `;`, but we can **extract a single character from an existing variable's value** using substring syntax: `${VAR:START:LENGTH}`.

#### Example: getting `/` from `$PATH`

```shellsession
cybercheckmate@htb[/htb]$ echo ${PATH}

/usr/local/bin:/usr/bin:/bin:/usr/games
```

```shellsession
cybercheckmate@htb[/htb]$ echo ${PATH:0:1}

/
```

- Start at position `0`, take `1` character → isolates `/`.
- ⚠️ **Note:** `echo` is only used here to **display** the result — in an actual payload, don't include `echo`, just use `${PATH:0:1}` directly.
- Same technique works with `$HOME`, `$PWD`, etc.

#### Example: getting `;` from `$LS_COLORS`

```shellsession
cybercheckmate@htb[/htb]$ echo ${LS_COLORS:10:1}

;
```

**Exercise (to try myself):**
- Understand *why* position 10 of `$LS_COLORS` is `;`
- Use `printenv` to list all environment variables and search for useful characters in their values
- Reduce the string with `:START:LENGTH` to isolate the character I need

### 2.2 Combining Bypasses in One Payload

- **Payload:** `127.0.0.1${LS_COLORS:10:1}${IFS}`
  - `${LS_COLORS:10:1}` → produces `;` (injection operator, no literal `;` typed)
  - `${IFS}` → produces a space (from earlier section)
- Result: **filter bypassed successfully** — full injection built using **zero blacklisted characters**.

---

## 3. Windows Techniques

### 3.1 CMD — Substring Extraction from Variables

- Same concept as Linux, different syntax: `%VAR:~START,LENGTH%` (note: Windows uses **length as a negative offset from the end**, not always a plain count).

#### Example: getting `\` from `%HOMEPATH%`

```cmd
C:\htb> echo %HOMEPATH:~6,-11%

\
```

**How it's built:**
- `%HOMEPATH%` → `\Users\htb-student`
- `~6` → start at position 6 → `\htb-student`
- `-11` → negative end offset equal to length of `htb-student` (11 chars) → trims it back down to just `\`

### 3.2 PowerShell — Array Indexing

- In PowerShell, a string/word is treated as a **character array** — access by index.

```powershell
PS C:\htb> $env:HOMEPATH[0]

\
```

```powershell
PS C:\htb> $env:PROGRAMFILES[10]
PS C:\htb>
```

- Since we only need **one character**, no need to specify a range — just the index.
- **`Get-ChildItem Env:`** → lists all environment variables in PowerShell, useful for hunting down characters the same way `printenv` is used on Linux.

> 💡 General approach (both OSes): **be creative** — enumerate environment variables, then isolate the character you need from whichever variable happens to contain it.

---

## 4. Character Shifting (ASCII-Based Technique)

- Alternative to variable extraction: **shift a character by a fixed offset** using `tr`.
- Logic: find the character **just before** the target character in the **ASCII table**, then shift the whole range by 1 so the **last printed character is the one needed**.

### Example: producing `\` (ASCII 92)

```shellsession
cybercheckmate@htb[/htb]$ man ascii     # \ is on 92, before it is [ on 91
cybercheckmate@htb[/htb]$ echo $(tr '!-}' '"-~'<<<[)

\
```

- `man ascii` → used to look up character codes
- `[` (ASCII 91) is the character immediately before `\` (ASCII 92)
- `tr '!-}' '"-~'` shifts the entire range `!` through `}` **up by one** character
- Feeding `[` in produces `\` out

**Exercise (to try myself):**
- Use the same shifting technique to produce `;`
- Step 1: find the ASCII character immediately **before** `;` in the ASCII table (`man ascii`)
- Step 2: plug that character into the `tr` command above in place of `[`

> Note: PowerShell equivalents exist for character shifting on Windows but tend to be **longer/more verbose** than the Linux one-liner.

---

## 5. Key Takeaways

- `/` and `\` are blacklisted often because they're **structurally necessary** for paths — filters assume blocking them limits damage.
- **Three main bypass categories learned so far:**
  1. **Environment variable substring extraction** (`${VAR:START:LEN}` on Linux, `%VAR:~START,LEN%` on CMD, `$env:VAR[index]` on PowerShell)
  2. **Character shifting** via ASCII offset + `tr`
  3. (Earlier section) **Tab / `${IFS}` / brace expansion** for spaces specifically
- These techniques **combine** — e.g. `${LS_COLORS:10:1}` for `;` + `${IFS}` for space, in a single payload.
- `echo` is a **debugging/demo aid only** — never include it in the actual injected payload unless the goal is literally to print something.
- General bypass mindset: **enumerate what's available** (`printenv`, `Get-ChildItem Env:`) rather than memorizing fixed payloads — targets differ, so the specific variable/offset will too.

---

## 6. Quick Reference: Character-Production Techniques

| Technique | Linux | Windows (CMD) | Windows (PowerShell) |
|---|---|---|---|
| Env var substring | `${VAR:START:LEN}` | `%VAR:~START,LEN%` | `$env:VAR[index]` |
| List all env vars | `printenv` | `set` | `Get-ChildItem Env:` |
| Character shifting | `tr '!-}' '"-~'<<<CHAR` | — | longer PS equivalent exists |

---

## 7. Quick Checklist: Producing a Blacklisted Character

- [ ] Identify the exact character needed (e.g. `/`, `\`, `;`)
- [ ] Enumerate environment variables (`printenv` / `set` / `Get-ChildItem Env:`)
- [ ] Find a variable whose value contains that character
- [ ] Calculate the correct start/length (or index) to isolate just that character
- [ ] Test extraction standalone with `echo` (remove `echo` before using in real payload)
- [ ] If no suitable variable exists, try **ASCII character shifting** instead
- [ ] Combine with other bypasses (space bypass, operator bypass) into one final payload
- [ ] Test the combined payload against the target

---

## 8. Notes / Things To Revisit

- [ ] **Do the two exercises myself:**
  - [ ] Explain why `${LS_COLORS:10:1}` equals `;`
  - [ ] Use character shifting to produce `;` (find the ASCII char before it, plug into the `tr` command)
- [ ] Run `printenv` on my own Kali VM and build a personal list of "variable → useful character" mappings
- [ ] Practice the Windows CMD substring technique and the PowerShell array-indexing technique in a VM
- [ ] Build my own cheat sheet: character needed → best bypass method → example payload
- [ ] Next section likely covers: bypassing **blacklisted commands/keywords** (not just characters) — keep as 08
- [ ] My own notes:
  -
  -

Question 1
Use what you learned in this section to find name of the user in the '/home' folder. What user did you find?

this is the payload on the burp suite
ip=127.0.0.1%0als${IFS}${PATH:0:1}home

Answer : 1nj3c70r