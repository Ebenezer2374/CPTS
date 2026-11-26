# Introduction to Web Attacks

> **Module:** Web Attacks (HTB Academy, CPTS path)
> **Section:** Introduction
> **Status:** Read ✅ | Labs / practice: ⬜

---

## 1. Why Web Attacks Matter

- Web apps are used by almost every business, so protecting them is a top IT priority.
- As apps get more complex, the attack types against them get more advanced.
- This creates a **vast attack surface**, which is why web attacks are the **most common type of attack against companies**.
- Compromising an **external-facing web app** can lead to:
  - Compromise of the **internal network**
  - **Stolen assets**
  - **Disrupted services**
  - **Financial damage** to the company
- Even companies with **no external-facing web apps** are still exposed through:
  - **Internal web applications**
  - **External-facing API endpoints**
  - Both are vulnerable to the same attacks and can be used to reach the same goals.

---

## 2. Module Scope

Three web attacks that can be found in **any** web application and may lead to compromise. For each one the module covers:

1. How to **detect** it
2. How to **exploit** it
3. How to **prevent** it

---

## 3. The Three Attacks

### 3.1 HTTP Verb Tampering

- **What:** Exploits web servers that accept many HTTP verbs/methods (GET, POST, PUT, DELETE, HEAD, OPTIONS, etc.).
- **How:** Send malicious requests using **unexpected methods**.
- **Impact:**
  - Bypass the app's **authorization mechanism**
  - Bypass **security controls** meant to stop other web attacks
- **Context:** One of many HTTP attacks that abuse web server configuration through crafted HTTP requests.
- **Reference:** [OWASP - Testing for HTTP Verb Tampering](https://owasp.org/www-project-web-security-testing-guide/v41/4-Web_Application_Security_Testing/07-Input_Validation_Testing/03-Testing_for_HTTP_Verb_Tampering)

### 3.2 Insecure Direct Object References (IDOR)

- **What:** Access to data that should not be accessible to the attacker.
- **Root cause:** **Lack of a solid access control system on the back-end.**
- **Why it's so common:**
  - Apps store users' files and info and identify each item with **sequential numbers or user IDs**.
  - If there's no robust access control and the app **exposes direct references** to files/resources, attackers can access other users' data by **guessing or calculating IDs**.
- **Impact:** Unauthorized access to other users' files and information.
- **Reference:** [OWASP - Testing for IDOR](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References)

### 3.3 XML External Entity (XXE) Injection

- **What:** Abuses apps that process **XML data** from the front-end user.
- **Root cause:** **Outdated XML libraries** that parse input unsafely.
- **How:** Send **malicious XML** to disclose local files on the back-end server.
- **Impact:**
  - Disclosure of **config files** (may contain passwords/sensitive info)
  - Disclosure of the web app's **source code**, which enables a **whitebox pentest** to find more vulnerabilities
  - **Stealing the hosting server's credentials**, which can compromise the whole server
  - Potential **remote code execution (RCE)**
- **Reference:** [OWASP - XXE Processing](https://owasp.org/www-community/vulnerabilities/XML_External_Entity_(XXE)_Processing)

---

## 4. Quick Comparison

| Attack | Root Cause | Main Impact |
|---|---|---|
| HTTP Verb Tampering | Server accepts many HTTP methods; auth/security checks tied to specific verbs | Auth bypass, security control bypass |
| IDOR | Weak/missing back-end access control + exposed direct references | Access to other users' data/files |
| XXE Injection | Outdated/unsafe XML parsing | Local file disclosure, credential theft, possible RCE |

---

## 5. Key Takeaways

- Web attacks = **most common** attack type against companies.
- Internal apps and API endpoints are **just as vulnerable** as external apps.
- Two of the three attacks (**Verb Tampering** and **IDOR**) come down to **broken authorization / access control**.
- **XXE** comes down to **unsafe XML parsing**.
- Source code disclosure via XXE can enable a **whitebox** follow-up test.

---

## 6. Things to Revisit / Work On

- [ ] Section 1: HTTP Verb Tampering (detect, exploit, prevent)
- [ ] Section 2: IDOR (detect, exploit, prevent)
- [ ] Section 3: XXE Injection (detect, exploit, prevent)
- [ ] Skills assessment
- [ ] Add a short entry to resume once the module is done

---

## 7. My Notes

<!-- Add your own observations, commands, payloads, and lab findings below -->