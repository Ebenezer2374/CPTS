# Command Injection: Other Injection Operators

> HTB Academy / CPTS: Command Injections module, Other Injection Operators section

---

## 1. Core Idea

- Test other operators beyond `;` against the Host Checker app and compare behavior.
- Covers: **AND (`&&`)** and **OR (`||`)** operators.
- **Always test the raw command on a local Linux VM first**, then replicate via Burp/proxy.

---

## 2. AND Operator (`&&`)

- **Payload:** `127.0.0.1 && whoami`
- **Resulting command:**

```bash
ping -c 1 127.0.0.1 && whoami
```

### Local VM test

```shellsession
21y4d@htb[/htb]$ ping -c 1 127.0.0.1 && whoami

PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=1.03 ms

--- 127.0.0.1 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 1.034/1.034/1.034/0.000 ms
21y4d
```

- Both commands run, same as `;` in this case — because the first command (`ping`) **succeeds**.

### Key behavior to remember

- `&&` only runs the second command **if the first one succeeds** (exit code `0`).
- ⚠️ **Question to test myself:** if I skip the IP and start directly with `&&`, would it still work? (Check: does `&&` need a valid preceding command, unlike `;`?)

### Via Burp Suite

- Payload sent URL-encoded: `127.0.0.1+%26%26+whoami`
- Response contains **both** the ping output and `whoami` output → injection confirmed.

---

## 3. OR Operator (`||`)

- **Behavior:** second command runs **only if the first command fails** (non-zero exit code).
- Useful when: my injection might **break** the original command and I don't have a clean way to keep both working — `||` guarantees my command fires if the original fails.

### Attempt 1 — normal IP + `||` (first command succeeds)

- **Payload:** `127.0.0.1 || whoami`

```shellsession
21y4d@htb[/htb]$ ping -c 1 127.0.0.1 || whoami

PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.635 ms

--- 127.0.0.1 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.635/0.635/0.635/0.000 ms
```

- **Only the ping output shows** — `whoami` never runs.
- **Why:** `ping` returns exit code `0` (success) → bash stops, never tries the `||` branch.

### Attempt 2 — intentionally break the first command

- **Payload:** `|| whoami` (no IP supplied at all)

```shellsession
21y4d@htb[/htb]$ ping -c 1 || whoami

ping: usage error: Destination address required
21y4d
```

- `ping` fails (missing destination) → exit code `1` → `whoami` **does** execute.

### Via Burp Suite

- Payload: `| whoami` (sent in place of the IP)
- Response contains **only the `whoami` output** — clean result, simpler payload.
- ✅ Takeaway: breaking the original command on purpose + `||` gives a **cleaner, simpler injection** than trying to keep the original command alive.

---

## 4. Operators Aren't Just for Command Injection

These same kinds of operators/characters show up across many injection types:

| Injection Type | Operators |
|---|---|
| SQL Injection | `'` `,` `;` `--` `/* */` |
| Command Injection | `;` `&&` |
| LDAP Injection | `*` `(` `)` `&` `\|` |
| XPath Injection | `'` `or` `and` `not` `substring` `concat` `count` |
| OS Command Injection | `;` `&` `\|` |
| Code Injection | `'` `;` `--` `/* */` `$()` `${}` `#{}` `%{}` `^` |
| Directory/Path Traversal | `../` `..\` `%00` |
| Object Injection | `;` `&` `\|` |
| XQuery Injection | `'` `;` `--` `/* */` |
| Shellcode Injection | `\x` `\u` `%u` `%n` |
| Header Injection | `\n` `\r\n` `\t` `%0d` `%0a` `%09` |

> ⚠️ Table is **not exhaustive** — more operators/options exist depending on the environment.

---

## 5. Scope Note (Important for Context)

- This module = **direct command injection**: input goes straight into the system command, and we see the command's output directly.
- **Not covered here:**
  - **Indirect injection**
  - **Blind injection**
- Reference for advanced stuff: **Whitebox Pentesting 101: Command Injection** module.

---

## 6. Key Takeaways

- `&&` → both run, **only if first succeeds**.
- `||` → second runs **only if first fails** — intentionally breaking the first command is a valid technique to force execution.
- Breaking the original command (e.g. omitting the IP) can produce a **simpler and cleaner payload/response**.
- Injection **operators overlap across injection types** (SQLi, LDAP, XPath, etc.) — recognizing these characters is useful beyond command injection.
- This module ends at **direct/basic** command injection; indirect & blind injection are separate advanced topics.

---

## 7. Quick Checklist: Testing AND/OR Operators

- [ ] Test `&&` payload locally first (`ping -c 1 <ip> && whoami`)
- [ ] Confirm `&&` behavior when the first command fails (does it skip the second?)
- [ ] Test `||` payload with a **valid** first command (expect: only first runs)
- [ ] Test `||` payload with a **broken/missing** first command (expect: second runs)
- [ ] Replicate both in Burp Suite, URL-encoded
- [ ] Compare response cleanliness between `&&` (both outputs) and `||` (single output)

---

## 8. Notes / Things To Revisit

- [ ] Answer my own question above: does `&&` require a valid first command, or can I start a payload directly with `&&`?
- [ ] Test the Pipe (`|`) operator the same way (not shown fully in this section)
- [ ] Study blind and indirect command injection later (separate module: Whitebox Pentesting 101)
- [ ] Build a personal cheat sheet mapping operator → injection type → example payload
- [ ] My own notes:
  -
  -
  
Question 1
Try using the remaining three injection operators (new-line, &, |), and see how each works and how the output differs. Which of them only shows the output of the injected command?

Answer - new-line
