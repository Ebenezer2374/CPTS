# Cross-Site Scripting (XSS): Introduction

> Section notes: what XSS is, why it matters, real-world cases, and the three types.

---

## 1. Overview

- Web apps are getting more advanced and common, so web vulnerabilities are too.
- **XSS** is among the most common web app vulnerabilities.
- **Root cause:** a flaw in **user input sanitization**.
- **Result:** attacker-controlled JavaScript is "written" into the page and **executed client-side** in another user's browser.

---

## 2. What is XSS?

**Normal flow:**
1. Back-end server sends HTML to the client.
2. The browser renders it.

**Vulnerable flow:**
1. The app does not properly sanitize user input.
2. An attacker injects JavaScript into an input field (e.g., comment, reply).
3. Another user views the same page.
4. That user's browser **unknowingly executes** the malicious JavaScript.

### Key characteristics
- Executes **only on the client side**, so it does not directly affect the back-end server.
- It can only affect the **user who runs the payload**.

---

## 3. Risk Assessment

| Factor | Rating |
|---|---|
| Impact (on back-end) | Low |
| Probability (how often found) | High |
| **Overall risk** | **Medium** |

- Formula: `low impact + high probability = medium risk`
- Risk matrix strategies (Probability vs Impact): **Reduce, Avoid, Accept, Transfer**
- For XSS the strategy is to **Reduce** risk by:
  - **Detecting**
  - **Remediating**
  - **Proactively preventing**

---

## 4. XSS Attacks

XSS can enable anything achievable through browser JavaScript.

### Example attacks
- **Session cookie theft:** the victim's browser sends their session cookie to the attacker's web server.
- **Unauthorized API calls:** e.g., changing the victim's password to one the attacker chose.
- Others: Bitcoin mining, displaying ads, and more.

### Limitations
- Limited to the **browser's JS engine** (e.g., V8 in Chrome).
- **Cannot** directly execute system-level code.
- In modern browsers, limited to the **same domain** as the vulnerable site.

### Escalation scenario
- If a researcher finds a **binary vulnerability in a browser** (e.g., a heap overflow in Chrome), XSS can deliver a JavaScript exploit for it.
- That could **break out of the browser sandbox** and execute code on the user's machine.

---

## 5. Real-World Examples

| Year | Target | What happened |
|---|---|---|
| **2005** | **MySpace: Samy Worm** | Stored XSS worm. When an infected page was viewed, it posted "Samy is my hero" on the victim's page, and the post carried the same payload to re-post itself. **1M+ users** affected within a day. Harmless payload, but it could have stolen credit card info, installed keyloggers, or exploited browser bugs. |
| **2014** | **Twitter TweetDeck** | Researcher accidentally found an XSS flaw. It was exploited to create a **self-retweeting tweet**, retweeted **38,000+ times in under 2 minutes**. Twitter temporarily shut down TweetDeck to patch it. |
| **2019** | **Google Search** | Multiple XSS flaws in the search bar over time. The most recent was in the **XML library**. |
| n/a | **Apache Server** | Reported an actively exploited XSS flaw used to **steal user passwords** at certain companies. |

**Takeaway:** even the most prominent apps have XSS flaws, so detection and prevention deserve real effort.

---

## 6. Types of XSS

| Type | Description | Example |
|---|---|---|
| **Stored (Persistent)** | **Most critical.** Input is stored in the back-end database, then displayed on retrieval. | Posts, comments |
| **Reflected (Non-Persistent)** | Input is processed by the back-end and displayed on the page, **but not stored**. | Search results, error messages |
| **DOM-based** | Non-persistent. Input is shown and processed **entirely client-side**, never reaching the back-end. | Client-side HTTP parameters, anchor tags |

---

## 7. Key Takeaways

- XSS = **unsanitized input → JavaScript executed in a victim's browser**.
- Client-side only, but **very common**, so **medium risk**.
- Impact ranges from cookie theft and account takeover to worms and (rarely) sandbox escape.
- Three types: **Stored, Reflected, DOM-based**.
- Stored is the most critical because it hits every user who views the page.

---

## 8. Quick Recall (self-test)

- [ ] Why is XSS rated medium risk despite low back-end impact?
- [ ] What are the 3 types, and which is the most critical?
- [ ] What limits what XSS can do in the browser?
- [ ] How did the Samy worm spread?
- [ ] What's the difference between Reflected and DOM-based XSS?

---

## 9. To Revisit / Work On

- [ ] Stored XSS section + exercises
- [ ] Reflected XSS section + exercises
- [ ] DOM-based XSS section + exercises
- [ ] Practice: cookie theft payload in a lab environment
- [ ] Add my own examples / screenshots below

---

## 10. My Notes

<!-- Add your own observations, payloads tried, lab results, questions -->