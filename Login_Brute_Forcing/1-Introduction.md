# Brute Forcing: Study Notes

> Source: HTB Academy, Login Brute Forcing (Introduction)
> Status: first pass. See the "To Work On" section at the bottom.

---

## 1. What is Brute Forcing?

- A **trial-and-error** method used to crack passwords, login credentials, or encryption keys.
- Systematically tries combinations until the correct one is found.
- **Analogy:** a thief trying every key on a giant keyring until one opens the chest.

### Success depends on
| Factor | Why it matters |
|---|---|
| **Password/key complexity** | Longer passwords mixing upper/lowercase, numbers and symbols are exponentially harder to crack |
| **Computational power** | Modern and specialized hardware can try billions of combinations per second |
| **Security measures** | Account lockouts, CAPTCHAs, etc. can slow or stop attempts |

---

## 2. How It Works (Process Flow)

1. **Start**: attacker launches the process, usually with specialized software.
2. **Generate combination**: software builds a candidate based on parameters (character set, length).
3. **Apply combination**: candidate is tried against the target (login form, encrypted file, etc.).
4. **Check success**: if it matches the stored password/key, access is granted. If not, loop continues.
5. **Access granted**: attacker gains unauthorized access to the system or data.
6. **End**: the loop repeats until the correct combination is found or the attacker gives up.

```
Start -> Generate -> Apply -> Check --(fail)--> Generate ...
                               |
                           (success)
                               v
                        Access Granted
```

---

## 3. Types of Brute Forcing

| Method | Description | Example | Best used when... |
|---|---|---|---|
| **Simple Brute Force** | Tries all combinations within a defined character set and length range | All lowercase `a-z` for lengths 4-6 | No prior info about the password; plenty of compute |
| **Dictionary Attack** | Uses a pre-compiled list of common words/phrases/passwords | Trying `rockyou.txt` against a login form | Target likely uses a weak or guessable password |
| **Hybrid Attack** | Dictionary words plus appended/prepended characters | Adding numbers/symbols to the end of dictionary words | Target may use a slightly modified common password |
| **Credential Stuffing** | Uses leaked credentials from one service against other services | Breach list of user/pass pairs tried on other sites | Large leaked set available; target suspected of password reuse |
| **Password Spraying** | A small set of common passwords against many usernames | `password123`, `qwerty` against every user in an org | Lockout policies exist; attacker wants to avoid detection |
| **Rainbow Table Attack** | Pre-computed hash tables used to reverse hashes quickly | Match captured hashes against a table for a given length/charset | Many hashes to crack; storage for tables is available |
| **Reverse Brute Force** | One password against many usernames | A leaked password tried across many accounts | Strong suspicion a password is reused across accounts |
| **Distributed Brute Force** | Workload split across multiple machines | Cluster of computers cracking in parallel | Password/key is highly complex; one machine is too slow |

### Quick distinctions to remember
- **Password spraying**: *few passwords, many users* (evades lockouts).
- **Reverse brute force**: *one password, many usernames*.
- **Credential stuffing**: *known leaked user:pass pairs, many services*.
- **Dictionary vs. Hybrid**: hybrid = dictionary + mutations.
- **Rainbow tables** target *hashes*, not live login forms.

---

## 4. Role in Penetration Testing

- Pen testing = simulating real-world attacks to find and fix vulnerabilities before malicious actors exploit them.
- Brute forcing is especially useful for **assessing password-based authentication**.

### Brute forcing is strategically used when
- **Other avenues are exhausted**: exploits and social engineering failed.
- **Password policies are weak**: lax policies make weak passwords likely.
- **Specific accounts are targeted**: e.g. privileged accounts.

> Only run these against systems you are **explicitly authorized** to test (scope and rules of engagement).

---

## 5. Defender's View (Countermeasures)

- Account lockout policies
- CAPTCHAs
- Strong password policies (length and complexity)
- Rate limiting and monitoring (detect spraying/stuffing patterns)
- Unique passwords per service (counters credential stuffing)

---

## 6. Key Terms (Glossary)

- **Brute force**: exhaustive trial of combinations
- **Character set**: pool of characters used to generate guesses
- **Wordlist / dictionary**: pre-built list of likely passwords (e.g. `rockyou.txt`)
- **Hash**: one-way transformed password representation
- **Rainbow table**: pre-computed hash-to-plaintext lookup table
- **Lockout policy**: blocks an account after N failed attempts

---

## 7. To Work On

- [ ] Hands-on: run a dictionary attack against a lab target (HTB lab)
- [ ] Compare spraying vs. stuffing in practice
- [ ] Learn the tools used in the module and note their syntax
- [ ] Add examples of lockout / rate-limit bypass considerations
- [ ] Write my own one-line summary of each attack type from memory

## 8. My Notes

-