# Command Injection: Detection

> HTB Academy / CPTS: Command Injections module, Detection section

---

## 1. Core Idea

- For **basic** OS command injection, **detecting and exploiting are the same process**.
- We **append our own command** to the intended one using various injection methods.
- **If the output changes from the usual result, the injection worked.**
- **Advanced** cases are different: they may need **fuzzing** or **code review** to find potential injection points, then we **gradually build the payload** until we get command injection.
- This module focuses on **basic command injection**: user input goes **directly into a system command function with no sanitization**.

---

## 2. Lab Scenario: Host Checker

- The web app has a **Host Checker** utility.
- It asks for an **IP address** to check whether the host is alive.
- Input `127.0.0.1` returns **ping output**, so localhost is alive.

### Reasoning about the back-end

- We have **no source code access**, but the output suggests the input goes into a `ping` command.
- The result shows **a single packet transmitted**, so the command is probably:

```bash
ping -c 1 OUR_INPUT
```

- If `OUR_INPUT` is **not sanitized or escaped**, we may be able to inject another arbitrary command.

---

## 3. Injection Operators

Write the expected input (e.g. an IP), then the **operator**, then the **new command**.

| Operator | Character | URL-Encoded | Executed Command |
|---|---|---|---|
| Semicolon | `;` | `%3b` | Both |
| New Line | `\n` | `%0a` | Both |
| Background | `&` | `%26` | Both (second output generally shown first) |
| Pipe | `\|` | `%7c` | Both (only second output is shown) |
| AND | `&&` | `%26%26` | Both (only if first succeeds) |
| OR | `\|\|` | `%7c%7c` | Second (only if first fails) |
| Sub-Shell | \`\` | `%60%60` | Both (Linux-only) |
| Sub-Shell | `$()` | `%24%28%29` | Both (Linux-only) |

### Operator behavior (quick mental model)

- `;` / `\n` → run the first command, **then** the second (both execute)
- `&` → first command runs in the **background**, the second runs right away (so the second's output often appears first)
- `|` → output of the first is **piped into** the second; we mostly see **only the second's output**
- `&&` → second runs **only if the first succeeds**
- `||` → second runs **only if the first fails**
- Backticks / `$()` → command is **substituted** and executed inside a sub-shell (**Linux only**)

### Example payload shape

```text
127.0.0.1; whoami
127.0.0.1 && whoami
127.0.0.1 | whoami
```

---

## 4. Key Takeaways

- For **basic** command injection, **all of these operators work regardless of language, framework, or back-end server**:
  - PHP on Linux
  - .NET on Windows
  - NodeJS on macOS
- **Exception:** the semicolon `;`
  - **Does NOT work** in Windows **Command Line (CMD)**
  - **Still works** in Windows **PowerShell**
- When sending payloads through the browser's URL or an HTTP request, use the **URL-encoded** version of the operator.

---

## 5. Quick Checklist: Testing a Suspected Injection Point

- [ ] Identify a feature that probably calls the OS (ping, lookup, file ops, converters)
- [ ] Submit a **normal** input first and note the usual output
- [ ] Guess the back-end command from the output (e.g. `ping -c 1 INPUT`)
- [ ] Try each operator with a simple command (e.g. `whoami`)
- [ ] Check whether the **output changes** from the usual result
- [ ] If it fails, try the **URL-encoded** form and other operators

---

## 6. Notes / Things To Revisit

- [ ] Next section: **exploiting** the Host Checker with these operators (new file)
- [ ] Practice each operator against the lab and note which ones work and which get filtered
- [ ] Try `;` vs `&&` vs `||` and note exactly how the output differs
- [ ] Revisit fuzzing / code review approaches for **advanced** cases
- [ ] My own notes:
  -
  -

Question 1
Try adding any of the injection operators after the ip in IP field. What did the error message say (in English)?

in the input box i wrote : 127.0.0.1; whoami
Answer : Please match the requested format