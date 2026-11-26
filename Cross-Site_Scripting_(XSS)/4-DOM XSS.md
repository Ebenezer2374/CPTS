# DOM-based XSS

> Section notes: what DOM XSS is, how Source and Sink work, why `<script>` fails, and how to target a victim.

---

## 1. Overview

- DOM XSS is the **third and final** type of XSS.
- It is another **Non-Persistent** type (like Reflected).
- **Key difference from Reflected:**
  - Reflected: input is sent to the **back-end server** via HTTP requests.
  - DOM XSS: input is **processed entirely client-side** through JavaScript.
- It occurs when JavaScript changes the page source through the **Document Object Model (DOM)**.

---

## 2. Comparison: Stored vs. Reflected vs. DOM

| Aspect | Stored | Reflected | DOM-based |
|---|---|---|---|
| Persistent? | Yes | No | No |
| Reaches back-end? | Yes (saved in DB) | Yes (returned by server) | **No** |
| Processed where? | Server + browser | Server + browser | **Browser only (JavaScript)** |
| Affects | Any visitor | Targeted user | Targeted user |
| Delivery | Visit page | Crafted URL | Crafted URL |

---

## 3. Practice Target

- A **To-Do List** app, similar to the earlier labs.
- Add a `test` item and it appears as **Next Task: test**.

---

## 4. Identifying DOM XSS

### Check 1: Network tab shows no HTTP requests
- Open Firefox **Developer Tools → Network** tab.
- Re-add the `test` item.
- **No HTTP requests** are made.

### Check 2: URL uses a hashtag `#`
- The input parameter appears after `#` in the URL (e.g., `#task=test`).
- `#` marks a **client-side parameter**, processed fully in the browser.
- So the input is handled by JavaScript and **never reaches the back-end**.

### Check 3: Input is missing from page source (`CTRL+U`)
- The `test` string is **nowhere to be found** in View Source.
- **Why:** JavaScript updates the page **after** the browser has retrieved the page source.
- The base source doesn't contain the input, and a refresh **won't retain it** (Non-Persistent).

### Viewing the rendered DOM instead
- Use the **Web Inspector**: `CTRL+SHIFT+C`.
- It shows the updated DOM, including `Next Task: test`.

> **Tip:** View Source = original HTML from the server. Inspector = current DOM after JavaScript runs.

---

## 5. Source & Sink

### Source
- The **JavaScript object that takes the user input**.
- Can be any input parameter: a **URL parameter** or an **input field**.

### Sink
- The **function that writes the user input to a DOM object** on the page.
- If the Sink does **not sanitize** input, it is vulnerable to XSS.

### Common Sink functions

| Library | Functions |
|---|---|
| **JavaScript** | `document.write()`, `DOM.innerHTML`, `DOM.outerHTML` |
| **jQuery** | `add()`, `after()`, `append()` |

- If a Sink writes the **exact input with no sanitization** and nothing else sanitizes it, the page should be vulnerable.

---

## 6. Code Analysis (`script.js`)

### Source: taken from the `task=` parameter

```javascript
var pos = document.URL.indexOf("task=");
var task = document.URL.substring(pos + 5, document.URL.length);
```

- Finds `task=` in the URL and extracts everything after it.

### Sink: `innerHTML` writes it to the `todo` element

```javascript
document.getElementById("todo").innerHTML = "<b>Next Task:</b> " + decodeURIComponent(task);
```

- Writes the `task` value into the DOM **without sanitization**.

### Conclusion
- We **control the input** and the output is **not sanitized**, so the page should be vulnerable to DOM XSS.

---

## 7. DOM Attacks

### Why the usual payload fails
- `<script>alert(window.origin)</script>` **does not execute**.
- `innerHTML` **does not allow `<script>` tags** inside it, as a built-in security feature.

### Working payload (no `<script>` tag)

```html
<img src="" onerror=alert(window.origin)>
```

**How it works:**
- Creates a new HTML **image object**.
- The `onerror` attribute runs JavaScript when the image **fails to load**.
- With an empty image source (`""`), the image always fails, so the code **always executes**.

### Payload in the URL

```
http://SERVER_IP:PORT/#task=<img src='' onerror=alert(window.origin)>
```

- Result: the alert pops up showing the origin.

---

## 8. How to Target a Victim

1. Craft the URL containing the payload after `#task=`.
2. **Copy the URL** from the browser.
3. **Share it** with the victim.
4. When they visit it, the JavaScript **executes in their browser**.

> These are among the most **basic** XSS payloads. Different apps and browsers may need different payloads, which the next section covers.

---

## 9. Testing Workflow (Quick Reference)

1. Add a normal `test` input and watch the behavior.
2. Open **DevTools → Network**: confirm **no HTTP requests**.
3. Check the URL for a **`#` parameter**.
4. Press `CTRL+U`: confirm the input is **missing** from the source.
5. Use `CTRL+SHIFT+C` to view the **rendered DOM**.
6. Read `script.js`: identify the **Source** and the **Sink**.
7. Try `<script>` first; if it fails, check whether the Sink is `innerHTML`.
8. Use `<img src="" onerror=alert(window.origin)>`.
9. Copy the URL for delivery.

---

## 10. Key Takeaways

- DOM XSS = **client-side only**: input never reaches the server.
- Telltale signs: **no network requests**, a **`#` in the URL**, input **absent from View Source**.
- **Source** = where the input comes from. **Sink** = where it gets written.
- Dangerous Sinks: `innerHTML`, `outerHTML`, `document.write()`, and jQuery's `add()`, `after()`, `append()`.
- `innerHTML` blocks `<script>`, so use event-based payloads like `<img onerror>`.
- Delivery works through a **crafted URL**, as with Reflected XSS.

---

## 11. Quick Recall (self-test)

- [ ] How does DOM XSS differ from Reflected XSS?
- [ ] What three signs show it's DOM-based and not Reflected?
- [ ] What is a Source? What is a Sink?
- [ ] Name three JavaScript Sinks and three jQuery Sinks.
- [ ] Why doesn't `<script>alert(1)</script>` work here?
- [ ] How does the `<img src="" onerror=...>` payload work?
- [ ] Why is the input missing from `CTRL+U` but visible in the Inspector?

---

## 12. To Revisit / Work On

- [ ] Redo the DOM lab and confirm each of the three signs yourself
- [ ] Read `script.js` in DevTools and locate the Source and Sink
- [ ] Try other Sinks (`outerHTML`, `document.write()`) and see how `<script>` behaves
- [ ] Look into other non-`<script>` payloads (the next section covers these)
- [ ] Compare View Source vs. Inspector output side by side
- [ ] Add screenshots of the Network tab, Inspector, and alert below

---

## 13. My Notes

<!-- Add your own observations, payloads tried, lab results, questions -->

Question 1
To get the flag, use the same payload we used above, but change its JavaScript code to show the cookie instead of showing the url.

at the input box on the browser
I input " <img src="" onerror=alert(document.cookie)>"

OR

http://154.57.164.68:39737/?#task=%20%3Cimg%20src=%22%22%20onerror=alert(document.cookie)%3E
Answer : HTB{pur3ly_cl13n7_51d3}