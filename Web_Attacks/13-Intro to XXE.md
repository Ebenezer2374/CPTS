# Intro to XXE (XML External Entity Injection)

> **Module:** Web Attacks (HTB Academy, CPTS path)
> **Section:** Intro to XXE
> **Status:** Read ✅ | Labs / practice: ⬜

---

## 1. What is XXE

- **XXE** = occurs when **user-controlled XML input** is parsed **without proper sanitization/safe parsing**, allowing abuse of **XML features** for malicious purposes.
- **Impact range:** from **sensitive file disclosure** up to **shutting down the back-end server**.
- Listed in **OWASP Top 10 Web Security Risks**.

---

## 2. XML Basics

- XML = markup language (like HTML/SGML) for **storing and transferring data/documents**.
- Focused on **data structure**, not display.
- Formed as **element trees**: a **root element** + **child elements**.

### 2.1 Example XML Document

```xml
<?xml version="1.0" encoding="UTF-8"?>
<email>
  <date>01-01-2022</date>
  <time>10:00 am UTC</time>
  <sender>john@inlanefreight.com</sender>
  <recipients>
    <to>HR@inlanefreight.com</to>
    <cc>
        <to>billing@inlanefreight.com</to>
        <to>payslips@inlanefreight.com</to>
    </cc>
  </recipients>
  <body>
  Hello,
      Kindly share with me the invoice for the payment made on January 1, 2022.
  Regards,
  John
  </body> 
</email>
```

### 2.2 Key XML Terminology

| Key | Definition | Example |
|---|---|---|
| **Tag** | Keys of an XML doc, wrapped in `< >` | `<date>` |
| **Entity** | XML "variables," wrapped in `& ;` | `&lt;` |
| **Element** | Root or child element; value sits between start-tag and end-tag | `<date>01-01-2022</date>` |
| **Attribute** | Optional spec stored inside a tag, used by the parser | `version="1.0"` / `encoding="UTF-8"` |
| **Declaration** | First line of the doc; defines version/encoding | `<?xml version="1.0" encoding="UTF-8"?>` |

### 2.3 Reserved Characters → Entity References

| Character | Entity |
|---|---|
| `<` | `&lt;` |
| `>` | `&gt;` |
| `&` | `&amp;` |
| `"` | `&quot;` |

- Comments: `<!-- comment -->` (same style as HTML).

---

## 3. XML DTD (Document Type Definition)

- **DTD** = validates an XML document against a **pre-defined structure**.
- Can be **inline** (in the document) or **external** (separate file).

### 3.1 Example Inline DTD

```xml
<!DOCTYPE email [
  <!ELEMENT email (date, time, sender, recipients, body)>
  <!ELEMENT recipients (to, cc?)>
  <!ELEMENT cc (to*)>
  <!ELEMENT date (#PCDATA)>
  <!ELEMENT time (#PCDATA)>
  <!ELEMENT sender (#PCDATA)>
  <!ELEMENT to  (#PCDATA)>
  <!ELEMENT body (#PCDATA)>
]>
```

- `ELEMENT` declares the structure; `#PCDATA` = raw parsed character data (leaf/text content, no further children).
- Placed **right after the XML declaration**.

### 3.2 External DTD via File

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE email SYSTEM "email.dtd">
```

### 3.3 External DTD via URL

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE email SYSTEM "http://inlanefreight.com/email.dtd">
```

> Comparable to how HTML references external JS/CSS files.

---

## 4. XML Entities (The Core of XXE)

- Custom **entities** (variables) can be defined in the DTD with `ENTITY`, useful for reducing repeated data.

### 4.1 Internal Entity Example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE email [
  <!ENTITY company "Inlane Freight">
]>
```

- Reference it as `&company;` → parser substitutes the defined value wherever it's used.

### 4.2 External Entities — the Dangerous Part

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE email [
  <!ENTITY company SYSTEM "http://localhost/company.txt">
  <!ENTITY signature SYSTEM "file:///var/www/html/signature.txt">
]>
```

- `SYSTEM` keyword → points the entity at an **external resource** (URL or local file path).
- `PUBLIC` keyword is an alternative, typically used for **publicly declared standards** (e.g. a language code) — `SYSTEM` is what this module focuses on, but either can work in most cases.
- When referenced (e.g. `&signature;`), the parser **replaces it with the content of the external resource**.

### 4.3 Why This Is Dangerous

- If this XML is parsed **server-side** (e.g. SOAP/XML APIs, web forms that accept XML), an entity can reference a **file on the back-end server**.
- When the entity is referenced/rendered back to the user, it can **disclose the contents of that server-side file** — this is the foundation of **XXE file disclosure** attacks (covered in the next section).

---

## 5. Key Takeaways

- XXE exploits the **external entity** feature of XML parsers — a legitimate feature (reusing external data) turned malicious when **input isn't sanitized/restricted**.
- The attack surface requires: (1) **user-controlled XML input**, (2) a parser that **resolves external entities**, and (3) that input being parsed **server-side**.
- `SYSTEM "file:///path"` and `SYSTEM "http://..."` are the key injection primitives to watch for.
- Understanding **DTDs and ENTITY declarations** is a prerequisite for actually crafting XXE payloads in the next sections.

---

## 6. Things to Revisit / Work On

- [ ] Get comfortable writing basic XML + DTD + ENTITY blocks from scratch (practice, don't just read)
- [ ] Memorize the entity references for `< > & "` 
- [ ] Understand the difference between `SYSTEM` and `PUBLIC` external entity declarations
- [ ] Next section: likely exploiting XXE for local file disclosure (`file://`, etc.)
- [ ] Review which back-end technologies commonly parse user-supplied XML (SOAP APIs, file uploads like DOCX/XLSX/SVG, web forms)
- [ ] Skills assessment for XXE (later in module)

---

## 7. My Notes

<!-- Add your own XML/DTD practice snippets and findings below -->