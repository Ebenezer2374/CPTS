# Password Security Fundamentals: Study Notes

> Source: HTB Academy, Login Brute Forcing (Password Security Fundamentals)
> Status: first pass. See the "To Work On" section at the bottom.

---

## 1. Why It Matters

- Brute-force success depends on the **strength of the target passwords**.
- Passwords are the **first line of defense** for sensitive info and systems.
- The longer and more complex a password is, the more combinations an attacker must try, so time and resources grow **exponentially**.

---

## 2. Anatomy of a Strong Password (NIST Guidelines)

| Trait | Key points |
|---|---|
| **Length** | Minimum **12 characters**, longer is better. Each extra character multiplies the possible combinations |
| **Complexity** | Mixing character types expands the pool per position. NIST now emphasizes **length and passphrases** over strict complexity rules, but complexity still matters against brute force |
| **Uniqueness** | Never reuse passwords. One breach shouldn't compromise other accounts (compartmentalizes damage) |
| **Randomness** | Avoid dictionary words, personal info, and common phrases. Random passwords are less likely to appear in wordlists |

### The math (worth remembering)
- Lowercase only: **26** possibilities per character.
- Upper + lowercase: **52** possibilities per character.
- 6 chars, lowercase only: 26^6 = about **300 million** combinations.
- 8 chars, lowercase only: 26^8 = about **200 billion** combinations.
- Formula: `possibilities = (character set size) ^ (password length)`

---

## 3. Common Password Weaknesses

| Weakness | Why it's exploitable |
|---|---|
| **Short passwords** (under 8 chars) | Small search space, so brute force is fast |
| **Common words/phrases** | Vulnerable to dictionary attacks |
| **Personal information** | Birthdates, pet names, and addresses are often public on social media |
| **Reused passwords** | One compromised account exposes all the others (credential stuffing) |
| **Predictable patterns** | `qwerty`, `123456`, simple substitutions like `p@ssw0rd` are well known to attackers |

---

## 4. Password Policies

Typical requirements:
- **Minimum length**
- **Complexity** (upper, lower, numbers, symbols)
- **Expiration** (how often passwords must be changed)
- **History** (number of previous passwords that can't be reused)

**Trade-off:** policies can frustrate users and cause bad habits, such as writing passwords down or making slight variations of the same password. Good policy design balances **security and usability**.

---

## 5. Default Credentials

- Pre-set passwords shipped with devices, software, and services.
- Usually **simple and easily guessable**, so they are low-hanging fruit.
- Attackers use lists of common defaults, which **shrinks the search space**.
- Sometimes no brute force is needed: a few default guesses can give access.
- Can lead to data breaches and unauthorized access to systems and networks.

### Example default credentials (from the module)

| Device / Manufacturer | Username | Password | Device type |
|---|---|---|---|
| Linksys Router | admin | admin | Wireless Router |
| D-Link Router | admin | admin | Wireless Router |
| Netgear Router | admin | password | Wireless Router |
| TP-Link Router | admin | admin | Wireless Router |
| Cisco Router | cisco | cisco | Network Router |
| Asus Router | admin | admin | Wireless Router |
| Belkin Router | admin | password | Wireless Router |
| Zyxel Router | admin | 1234 | Wireless Router |
| Samsung SmartCam | admin | 4321 | IP Camera |
| Hikvision DVR | admin | 12345 | DVR |
| Axis IP Camera | root | pass | IP Camera |
| Ubiquiti UniFi AP | ubnt | ubnt | Wireless Access Point |
| Canon Printer | admin | admin | Network Printer |
| Honeywell Thermostat | admin | 1234 | Smart Thermostat |
| Panasonic DVR | admin | 12345 | DVR |

> Attackers compile much larger lists of these and use them in automated attacks.

### Default usernames
- Common ones: `admin`, `root`, `user`.
- Widely published in documentation and online.
- **SecLists** maintains a list: `top-usernames-shortlist.txt`
- Knowing the username is **half the battle**: only the password is left to crack.
- Even if the default password is changed, keeping the default username **narrows the attack surface**.

---

## 6. Brute Forcing and Password Security (Pentester's View)

Password strength is the attacker's **primary obstacle**. A weak password is a flimsy lock, and a strong one is a fortified vault.

| Area | What it means for a pentester |
|---|---|
| **Evaluating system vulnerability** | Password policies (or their absence) and likely weak user passwords inform the odds of success |
| **Strategic tool selection** | Weak passwords may fall to a simple dictionary attack. Stronger ones may need a hybrid approach |
| **Resource allocation** | Time and compute needed scale with password complexity, so plan accordingly |
| **Exploiting weak points** | Default credentials are often the system's Achilles' heel and give a quick way in |

> This knowledge is a **double-edged sword**: it guides attackers, but it also shows why defenders need robust password practices.
> Only test systems you are **explicitly authorized** to assess.

---

## 7. Defender Takeaways

- Enforce **length** (12+) and encourage **passphrases**.
- Require **unique** passwords per account (password manager helps).
- **Change default credentials and usernames** on every device at deployment.
- Block known-weak and common passwords.
- Balance policy strictness with usability to avoid workarounds.

---

## 8. Key Terms (Glossary)

- **Search space**: total number of possible passwords an attacker must cover
- **Passphrase**: long password made of multiple words
- **Default credentials**: factory-set username and password
- **Attack surface**: the set of points an attacker can target
- **Password policy**: organizational rules for creating and managing passwords
- **SecLists**: collection of wordlists (usernames, passwords, etc.) used in security testing

---

## 9. To Work On

- [ ] Calculate combinations for different lengths and character sets (practice the formula)
- [ ] Explore SecLists: locate `top-usernames-shortlist.txt` and default-credential lists
- [ ] Research how to find default creds for a specific device (docs, vendor manuals)
- [ ] Review the current NIST guidance (SP 800-63B) in more detail
- [ ] Write my own summary of "why default usernames are risky" from memory

## 10. My Notes
