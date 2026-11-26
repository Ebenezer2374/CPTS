# Stored (Persistent) XSS

> Section notes: what Stored XSS is, why it's the most critical type, and how to test for it.

---

## 1. Overview

- Stored XSS is the **first and most critical** type of XSS.
- Also called **Persistent XSS**.
- The injected payload is **stored in the back-end database** and retrieved whenever the page is visited.
- The attack is therefore **persistent**: it can hit **any user** who visits the page.

### Why it's the most critical
- It affects a **much wider audience**, since every visitor becomes a victim.
- It's **not easily removable**: the payload may need to be removed **from the back-end database**.

---

## 2. Practice Target

- A simple **To-Do List** app where you can add items.
- Test flow: type `test`, press Enter, and see how the page handles the input.
- Observation: the input is **displayed on the page**.
- If **no sanitization or filtering** is applied, the page might be vulnerable to XSS.

---

## 3. XSS Testing Payloads

### Basic test payload

```html
<script>alert(window.origin)</script>
```

**Why this payload:**
- Easy to spot when it executes.
- If the page doesn't sanitize input, the alert pops up **right after submitting** or **on page refresh**.
- It shows the **URL it's executing on**.

### Why `window.origin` instead of a static value like `1`
- Many modern apps use **cross-domain IFrames** to handle user input.
- The form may be vulnerable even if the **main app isn't**.
- `window.origin` reveals **which origin/URL** the payload ran on, so you can tell which form is the vulnerable one.

### Alternative payloads (when `alert()` is blocked)
Some modern browsers block `alert()` in certain locations.

| Payload | Behavior |
|---|---|
| `<plaintext>` | Stops rendering the HTML after it and shows the rest as **plain text** |
| `<script>print()</script>` | Opens the **browser print dialog**, unlikely to be blocked |

- Try each one to see how it behaves.
- Use the app's **reset button** to clear existing payloads.

---

## 4. Confirming the Vulnerability

### Step 1: Confirm execution
- The alert appears with the page URL, so the payload **executed successfully**.

### Step 2: Check the page source
- Press `CTRL+U` or right-click → **View Page Source**.
- The payload should appear **unsanitized** in the HTML:

```html
<div></div><ul class="list-unstyled" id="todo"><ul><script>alert(window.origin)</script>
</ul></ul>
```

### Step 3: Confirm persistence (Stored vs. Reflected)
- **Refresh the page** and see if the alert fires again.
- If it fires on every refresh, the payload is **stored in the back-end**, so it's **Stored/Persistent XSS**.
- This isn't unique to you: **any user** who visits the page triggers the same payload.

---

## 5. Testing Workflow (Quick Reference)

1. Submit normal input (`test`) and see where and how it's displayed.
2. Submit `<script>alert(window.origin)</script>`.
3. Check for the alert (immediately or after refresh).
4. Verify with **View Page Source** (`CTRL+U`).
5. If `alert()` is blocked, try `<plaintext>` or `<script>print()</script>`.
6. **Refresh** the page. If the payload still fires, it's **Stored XSS**.
7. Use **Reset** to clear payloads between tests.

---

## 6. Key Takeaways

- Stored XSS = payload **saved in the database** and served to **every visitor**.
- Most critical type because of **wide impact** and **hard-to-remove** persistence.
- Standard test: `<script>alert(window.origin)</script>`.
- Use `window.origin` to identify the **vulnerable frame/origin** (IFrame cases).
- Fallback payloads: `<plaintext>`, `<script>print()</script>`.
- **Persistence check:** refresh the page and see if the alert returns.

---

## 7. Quick Recall (self-test)

- [ ] Why is Stored XSS considered the most critical type?
- [ ] Why use `window.origin` instead of `alert(1)`?
- [ ] What two alternative payloads can you use if `alert()` is blocked?
- [ ] How do you confirm the XSS is stored rather than reflected?
- [ ] Why is Stored XSS hard to remediate?

---

## 8. To Revisit / Work On

- [ ] Redo the To-Do List exercise and try all three payloads
- [ ] Compare page source before and after injection
- [ ] Note which payloads get filtered in other labs
- [ ] Move on to Reflected XSS and compare behavior
- [ ] Add screenshots of alerts and page source below

---

## 9. My Notes

<!-- Add your own observations, payloads tried, lab results, questions -->
Question1 
To get the flag, use the same payload we used above, but change its JavaScript code to show the cookie instead of showing the url.

in the browser . in the input box type
<script>alert(document.cookie)</script>
then enter

Answer : HTB{570r3d_f0r_3v3ry0n3_70_533}