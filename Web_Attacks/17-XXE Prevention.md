# XXE Prevention

> **Module:** Web Attacks (HTB Academy, CPTS path)
> **Section:** XXE Prevention
> **Status:** Read ✅ | Labs / practice: ⬜

---

## 1. Overview

- XXE is generally **easier to prevent** than other web vulnerabilities, because it's mostly caused by **outdated XML libraries**, not custom code logic.
- Two main prevention layers:
  1. **Avoid outdated components** (the real fix)
  2. **Safe XML configurations** (hardening / defense-in-depth)

---

## 2. Avoiding Outdated Components

- Unlike XSS, IDOR, SQLi, OS Injection — which need **secure coding practices** — XML is usually parsed by **built-in XML libraries**, not hand-written parsing logic.
- → If an app is vulnerable to XXE, it's very likely due to an **outdated/unsafe XML library**.

### 2.1 Example — PHP's `libxml_disable_entity_loader()`
- **Deprecated as of PHP 8.0.0** — PHP's own docs state:

> *"This function has been DEPRECATED as of PHP 8.0.0. Relying on this function is highly discouraged."*

- Modern code editors (e.g. **VSCode**) will flag this function as deprecated directly in the editor.
- **Reference:** OWASP's **XXE Prevention Cheat Sheet** has a detailed list of vulnerable XML libraries + safe alternatives/update guidance.

### 2.2 Beyond Core XML Libraries — What Else to Update
- **API libraries** that parse XML (e.g. **SOAP**)
- **Document/file processors** that parse XML internally:
  - **SVG image processors**
  - **PDF document processors**
- General principle: **any component that touches XML parsing** is a potential XXE vector, not just the "main" XML library.
- This isn't XML-specific — same logic applies to **all outdated dependencies** (e.g. outdated Node modules). Package managers (npm, etc.) and modern editors typically warn about outdated/vulnerable components.

> **Core takeaway:** Keeping XML libraries and related components **up to date** is the single biggest lever for reducing XXE risk.

---

## 3. Using Safe XML Configurations (Defense-in-Depth)

Recommended parser configuration hardening:

- [ ] **Disable** referencing custom **DTDs**
- [ ] **Disable** referencing **External XML Entities**
- [ ] **Disable Parameter Entity** processing
- [ ] **Disable support for XInclude**
- [ ] **Prevent Entity Reference Loops** (mitigates the "billion laughs" DoS style attack from earlier sections)

### 3.1 Error Handling
- Since **Error-Based XXE** (earlier section) relies on leaking file content through **unhandled runtime errors**:
  - Implement **proper exception handling**.
  - **Disable displaying runtime errors** in production web servers.

### 3.2 Important Caveat
- These configurations are a **secondary safety net** for cases where a vulnerable library wasn't updated — **not a substitute** for updating the library itself.
- Relying only on config hardening while keeping a vulnerable library = **workaround, not a fix**.

---

## 4. Additional Mitigations

### 4.1 Avoid XML Where Possible
- Consider alternative data formats: **JSON** or **YAML** instead of XML.
- Avoid XML-based API standards (e.g. **SOAP**) in favor of **JSON-based APIs** (e.g. **REST**).
- Fewer XML parsing surfaces = fewer opportunities for XXE.

### 4.2 Web Application Firewalls (WAFs)
- WAFs add **another protection layer** against XXE exploitation attempts.
- **Never rely on a WAF alone** — WAFs can be **bypassed**, and the underlying vulnerability still needs to be fixed at the library/code level.

---

## 5. Key Takeaways

- **Root cause of XXE = outdated/unsafe XML libraries**, not typically a logic bug a developer wrote — update first.
- Check **every XML-touching component**: core libraries, SOAP/API libraries, SVG/PDF processors — not just the "obvious" one.
- **Parser hardening** (disable DTDs, external entities, parameter entities, XInclude, entity loops) is good defense-in-depth, but doesn't replace patching.
- **Hide runtime errors** in production — this closes off Error-Based XXE as an exfiltration channel.
- Where feasible, **prefer JSON/YAML + REST over XML/SOAP** to shrink the attack surface entirely.
- **WAFs are a layer, not a solution** — same principle as with other web vulnerability classes.

---

## 6. XXE Prevention Checklist (Module Summary)

- [ ] Keep XML parsing libraries (and anything that parses XML: SOAP, SVG, PDF processors) **up to date**
- [ ] Check OWASP's **XXE Prevention Cheat Sheet** for library-specific guidance
- [ ] Disable: custom DTDs, external entities, parameter entity processing, XInclude
- [ ] Enable protections against **entity reference loops** (DoS)
- [ ] Implement proper **exception handling**; disable displaying runtime errors in production
- [ ] Where practical, migrate from **XML/SOAP → JSON/REST**
- [ ] Use a **WAF** as an additional layer — never as the only control

---

## 7. Things to Revisit / Work On

- [ ] Read through OWASP's **XXE Prevention Cheat Sheet** in full
- [ ] Look up the **safe-by-default** XML parsing configuration for whatever language/framework I'm using most (PHP, Python `lxml`, Java `DocumentBuilderFactory`, etc.)
- [ ] Practice disabling external entity loading in a small PHP/Python test script to see the vulnerable vs. safe configs side by side
- [ ] Review how SVG/PDF upload features in real apps could introduce XXE indirectly (upload-triggered parsing)
- [ ] **This wraps up XXE** — and the whole Web Attacks module (HTTP Verb Tampering → IDOR → XXE)
- [ ] Final: complete the **Skills Assessment** for the full module
- [ ] Add a short "Web Attacks module (HTB CPTS)" entry/summary to resume once Skills Assessment is done

---

## 8. My Notes

<!-- Add your own notes, cheat sheet highlights, and lab findings below -->