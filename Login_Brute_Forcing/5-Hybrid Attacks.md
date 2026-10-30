# Hybrid Attacks & Credential Stuffing: Study Notes

> Source: HTB Academy, Login Brute Forcing (Hybrid Attacks / Credential Stuffing)
> Status: first pass. See the "To Work On" section at the bottom.

---

## PART A: Hybrid Attacks

### 1. Why They Work

- Password-change policies (force periodic changes) **sound secure but backfire** if users aren't taught good hygiene.
- Common bad habit: minor tweaks to an existing password when forced to change it.
  - Example: `Summer2023` → `Summer2023!` → `Summer2024`
- This predictability is exactly what **hybrid attacks** exploit.

### 2. What a Hybrid Attack Is

- Combines the **strengths of dictionary attacks and brute force**.
- Not purely random (brute force) and not purely static (dictionary) — it **mutates** dictionary words.

### 3. Hybrid Attack Flow (Example)

1. **Reconnaissance**: gather info about the target org (common passwords, industry terms, employee/company info).
2. **Dictionary attack phase**: try a curated wordlist first to catch "low-hanging fruit" (weak/guessable passwords).
3. **If unsuccessful → brute-force mode**: instead of fully random guessing, **strategically modify wordlist entries**:
   - Append numbers
   - Append special characters
   - Increment years (`Summer2023` → `Summer2024`)
4. Result: a **much smaller search space** than pure brute force, but covers realistic variations users actually create.

### 4. Why Hybrid Attacks Are Powerful

- **Adaptable**: not limited to the "password change" scenario — can target any observed/suspected pattern.
- **Efficient**: narrows search space vs. pure brute force while still covering realistic human behavior.

---

### 5. Practical Example: Filtering a Wordlist Against a Password Policy

**Scenario policy:**
- Minimum length: 8 characters
- Must include: 1+ uppercase, 1+ lowercase, 1+ number

**Tooling:** `grep` + regex on Linux/Unix, chaining filters to progressively narrow a wordlist.

**Wordlist used:** `darkweb2017_top-10000.txt` (SecLists)

### Step-by-step commands

```bash
# 1. Download the wordlist
wget https://raw.githubusercontent.com/danielmiessler/SecLists/refs/heads/master/Passwords/Common-Credentials/darkweb2017_top-10000.txt

# 2. Filter: minimum length 8 characters
grep -E '^.{8,}$' darkweb2017_top-10000.txt > darkweb2017-minlength.txt

# 3. Filter: must contain at least one uppercase letter
grep -E '[A-Z]' darkweb2017-minlength.txt > darkweb2017-uppercase.txt

# 4. Filter: must contain at least one lowercase letter
grep -E '[a-z]' darkweb2017-uppercase.txt > darkweb2017-lowercase.txt

# 5. Filter: must contain at least one number
grep -E '[0-9]' darkweb2017-lowercase.txt > darkweb2017-number.txt

# 6. Count the final result
wc -l darkweb2017-number.txt
# Output: 89 darkweb2017-number.txt
```

### Regex breakdown

| Regex | Meaning |
|---|---|
| `^.{8,}$` | Line (password) is **8 or more characters** total |
| `[A-Z]` | Line contains **at least one uppercase** letter |
| `[a-z]` | Line contains **at least one lowercase** letter |
| `[0-9]` | Line contains **at least one digit** |

### Result
- Started with **10,000** passwords.
- Chained filters narrowed it to **89** passwords matching the full policy.
- **Why it matters:** a smaller, policy-compliant list = faster, more focused, more resource-efficient attack, and a higher chance of success per attempt.

> **Technique to remember:** chaining `grep -E` filters, each piping into a new file, is a reusable pattern for narrowing *any* wordlist to *any* password policy.

---

## PART B: Credential Stuffing

### 6. What It Is

- Exploits the fact that **many users reuse passwords** across multiple accounts/services.
- Driven by convenience and the difficulty of managing many unique credentials.

### 7. Attack Flow

1. **Acquire credentials**: from data breaches, phishing scams, malware — or even public lists like `rockyou.txt` / SecLists as a starting point.
2. **Identify targets**: services the victims likely use — social media, email, banking, e-commerce (high-value data).
3. **Automated testing phase**: scripts/tools systematically test stolen credentials against targets, often **mimicking normal user behavior** to avoid detection.
4. **Successful match → unauthorized access**, which can lead to:
   - Data theft
   - Identity fraud
   - Financial crimes
   - Launchpad for further attacks (malware spread, infiltrating connected systems)

### 8. The Root Cause: Password Reuse

- Reusing the same/similar password across services creates a **domino effect**: one breach compromises many accounts.
- **Mitigations**:
  - Unique, strong passwords per service
  - Multi-factor authentication (MFA)

---

## 9. Key Distinctions to Remember

| Attack Type | Core Idea |
|---|---|
| **Hybrid Attack** | Dictionary words + systematic mutations (numbers, symbols, year increments) |
| **Credential Stuffing** | Reusing *already-leaked, real* username:password pairs against *other* services |

> Hybrid attacks generate **likely variations** of passwords; credential stuffing reuses **actual leaked credentials** elsewhere. Don't conflate the two.

---

## 10. Key Terms (Glossary)

- **Password hygiene**: good practices around creating/managing passwords
- **Search space reduction**: narrowing the set of candidates to test, for efficiency
- **`grep -E`**: grep with extended regex support
- **Regex (regular expression)**: pattern-matching syntax used to filter text
- **MFA (multi-factor authentication)**: requiring a second proof of identity beyond password
- **Domino effect (credential reuse)**: one breach cascading into multiple account compromises

---

## 11. To Work On

- [ ] Run the full `grep` filtering chain myself against `darkweb2017_top-10000.txt` and confirm the 89-password result
- [ ] Try the same filter chain against a different policy (e.g. 10+ chars, symbol required) and compare counts
- [ ] Write a small script to auto-generate hybrid mutations of a base wordlist (append numbers/years/symbols)
- [ ] Research real credential-stuffing tools (e.g. Sentry MBA, OpenBullet) at a conceptual level — how they mimic normal behavior
- [ ] Review MFA bypass techniques conceptually (future topic, not now)
- [ ] Practice writing regex patterns for common policy requirements from scratch

## 12. My Notes
