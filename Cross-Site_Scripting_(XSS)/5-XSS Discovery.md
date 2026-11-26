# XSS Discovery

> Section notes: how to detect XSS vulnerabilities using automated tools, manual payload testing, and code review.

---

## 1. Overview

- Detecting a vulnerability can be **as difficult as exploiting it**.
- XSS is widespread, so **many tools** exist to help find it.
- Three discovery approaches:
  1. **Automated discovery** (scanners and open-source tools)
  2. **Manual discovery** (payload testing)
  3. **Code review** (most reliable)

---

## 2. Automated Discovery

### Web Application Vulnerability Scanners
- Examples: **Nessus, Burp Pro, ZAP**.
- Can detect **all three types** of XSS.
- Two scan types:

| Scan Type | What it does |
|---|---|
| **Passive Scan** | Reviews **client-side code** for potential **DOM-based** vulnerabilities |
| **Active Scan** | Sends **various payloads** to try to trigger XSS through injection into the page source |

### Paid vs. Open-Source Tools
- **Paid tools:** usually more accurate, especially when **security bypasses** are required.
- **Open-source tools** still help identify potential XSS.
- How they typically work:
  1. Identify **input fields** on pages.
  2. Send various **XSS payloads**.
  3. **Compare the rendered page source** to see if the payload appears in it.
- **Caveat:** a payload appearing in the source doesn't guarantee execution, so **always manually verify**.

### Common open-source tools
- **XSStrike**
- **Brute XSS**
- **XSSer**

---

## 3. Using XSStrike

### Setup

```shell
git clone https://github.com/s0md3v/XSStrike.git
cd XSStrike
pip install -r requirements.txt
python xsstrike.py
```

### Run against a URL parameter (`-u`)

```shell
python xsstrike.py -u "http://SERVER_IP:PORT/index.php?task=test"
```

### Sample output (key lines)

```
[~] Checking for DOM vulnerabilities
[+] WAF Status: Offline
[!] Testing parameter: task
[!] Reflections found: 1
[~] Analysing reflections
[~] Generating payloads
[!] Payloads generated: 3072
------------------------------------------------------------
[+] Payload: <HtMl%09onPoIntERENTER+=+confirm()>
[!] Efficiency: 100
[!] Confidence: 10
[?] Would you like to continue scanning? [y/N]
```

### Reading the output

| Output | Meaning |
|---|---|
| `WAF Status` | Whether a Web Application Firewall was detected |
| `Testing parameter: task` | The parameter being tested |
| `Reflections found: 1` | The input is **reflected** in the response once |
| `Payloads generated` | Number of candidate payloads created |
| `Efficiency` / `Confidence` | How well the payload is expected to work |

- The tool flagged the `task` parameter as vulnerable from the **first payload**.
- **Exercise:** verify that payload manually on the earlier labs, and try the other tools on the same exercises.

---

## 4. Manual Discovery

- Difficulty depends on the app's **security level**.
- **Basic XSS:** found by testing various payloads.
- **Advanced XSS:** requires **advanced code review skills**.

### 4.1 XSS Payloads
- Most basic method: manually test payloads against an **input field**.
- Payload lists:
  - **PayloadsAllTheThings**
  - **Payload-Box**
- Process: copy each payload, add it to the form, and see if an **alert box** pops up.

> **Note:** XSS can be injected into **any input in the HTML page**, not just input fields.
> It can also be in **HTTP headers** like `Cookie` or `User-Agent` (when their values are displayed on the page).

### Why most payloads fail on the practice apps
- Payloads are written for a **wide variety of injection points** (e.g., injecting after a single quote).
- Some are designed to **evade security measures** (e.g., sanitization filters).
- They use different **injection vectors**:
  - Basic `<script>` tags
  - Other HTML attributes (e.g., `<img>`)
  - Even **CSS style attributes**
- So many payloads won't work in every case, since they target **specific injection types**.

### Why copy/paste is inefficient
- Even if the app is vulnerable, finding it may take a long time, especially with **many input fields**.
- **Better approach:** write your own **Python script** to:
  - Automate sending payloads
  - Compare the page source to see **how payloads were rendered**
- Benefits: useful where tools struggle, and you can **customize it to the target**.
- This is **advanced** and **out of scope** for this module.

### 4.2 Code Review
- The **most reliable** method of detecting XSS.
- Should cover **both back-end and front-end** code.
- If you know exactly how input is handled until it reaches the browser, you can write a **custom payload that works with high confidence**.
- Previous example: the **Source and Sink** analysis in DOM XSS (a basic front-end code review).

**Why code review matters for common apps:**
- Payload lists and tools are **unlikely** to find XSS in popular web apps.
- Their developers likely ran **vulnerability assessment tools** and patched issues before release.
- **Manual code review** can reveal undetected XSS that survived public releases.
- These are **advanced** techniques, **out of scope** here.

**Further learning (HTB Academy):**
- *Secure Coding 101: JavaScript*
- *Whitebox Pentesting 101: Command Injection*

---

## 5. Comparison of Discovery Methods

| Method | Speed | Accuracy | Skill needed | Best for |
|---|---|---|---|---|
| **Scanners (paid)** | Fast | High | Low | Broad coverage, bypass cases |
| **Open-source tools** | Fast | Medium | Low | Quick checks on parameters |
| **Manual payloads** | Slow | Medium | Low to medium | Basic vulnerabilities |
| **Custom script** | Medium | Medium to high | Medium to high | Custom targets, many inputs |
| **Code review** | Slow | **Highest** | High | Hardened, popular apps |

---

## 6. Discovery Workflow (Quick Reference)

1. Run a **scanner** (Burp, ZAP, Nessus) or **XSStrike** against target parameters.
2. Note any **reflections** and candidate payloads.
3. **Manually verify** every finding in the browser.
4. Test inputs **beyond forms**: URL parameters, headers (`Cookie`, `User-Agent`).
5. Try payloads from **PayloadsAllTheThings / Payload-Box**.
6. If automated and manual testing fail, move to **code review** (front-end and back-end).
7. Craft a **custom payload** once you understand how input is handled.

---

## 7. Key Takeaways

- Scanners do **passive** (DOM code review) and **active** (payload injection) scans.
- Paid tools are more accurate, but **open-source tools** (XSStrike, Brute XSS, XSSer) are useful.
- Tool results are **not always accurate**, so **always verify manually**.
- XSS can live in **any input**, including HTTP headers.
- Generic payloads often fail because of **injection context** and **filters**.
- **Code review is the most reliable** method, and it's what finds XSS in hardened apps.

---

## 8. Quick Recall (self-test)

- [ ] What's the difference between a passive and an active scan?
- [ ] How do automated XSS tools typically detect a vulnerability?
- [ ] Why must tool findings always be manually verified?
- [ ] Name three open-source XSS tools.
- [ ] What flag gives XSStrike a target URL?
- [ ] Why do most payloads from public lists fail on the practice apps?
- [ ] Besides form fields, where else can XSS be injected?
- [ ] Why is code review the most reliable method?

---

## 9. To Revisit / Work On

- [ ] Install XSStrike and run it against the **Reflected XSS** lab
- [ ] Manually verify the payload `<HtMl%09onPoIntERENTER+=+confirm()>`
- [ ] Try **Brute XSS** and **XSSer** on the same labs and compare results
- [ ] Browse **PayloadsAllTheThings** and test payloads against the labs
- [ ] Test XSS in headers (`Cookie`, `User-Agent`) in a lab environment
- [ ] Experiment with a simple Python script to send payloads and compare responses
- [ ] Look into the *Secure Coding 101: JavaScript* module for code review practice
- [ ] Add screenshots of the XSStrike output below

---

## 10. My Notes

<!-- Add your own observations, payloads tried, lab results, questions -->

Question 1
Utilize some of the techniques mentioned in this section to identify the vulnerable input parameter found in the above server. What is the name of the vulnerable parameter?

> git clone https://github.com/s0md3v/XSStrike.git
> cd XSStrike/
> python3 -m venv venv
> source venv/bin/activate
> pip install -r requirements.txt
i copy my url to the command
> python xsstrike.py -u "http://154.57.164.78:36443/?fullname=DFBH&username=JXCB&password=MVD+KC&email=DZNBVKD%40gmail.com"
[!] Testing parameter: email 
[!] Reflections found: 1 
[~] Analysing reflections 
[~] Generating payloads 
[!] Payloads generated: 3072 
------------------------------------------------------------
[+] Payload: <D3v%0aONPoInterEnter%0a=%0a[8].find(confirm)>v3dm0s 
[!] Efficiency: 100 
[!] Confidence: 10 

Answer : email

Question 2
What type of XSS was found on the above server? "name only"

After testing the payload on the browser, then it doesn't appear on the page on new refresh but it was process by the back end

Answer : Reflected