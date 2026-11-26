# Reflected XSS

> Section notes: what Reflected XSS is, how it differs from Stored, how to test for it, and how a victim gets targeted.

---

## 1. Overview

- Reflected XSS is one of two types of **Non-Persistent XSS**:
  - **Reflected XSS:** input is **processed by the back-end server** and returned.
  - **DOM-based XSS:** processed **entirely client-side**, never reaching the back-end.
- Unlike Stored XSS, Non-Persistent XSS is **temporary** and does **not survive page refreshes**.
- Attacks only affect the **targeted user**, not everyone who visits the page.

### How it occurs
- Input reaches the back-end and is **returned without filtering or sanitization**.
- Common cases where input is echoed back: **error messages**, **confirmation messages**.
- These messages are temporary: once you leave the page, the payload **doesn't execute again**, hence **Non-Persistent**.

---

## 2. Stored vs. Reflected (Comparison)

| Aspect | Stored XSS | Reflected XSS |
|---|---|---|
| Saved in back-end DB? | Yes | No |
| Survives page refresh? | Yes | No |
| Who is affected? | **Any user** visiting the page | **Only the targeted user** |
| Typical location | Posts, comments, to-do items | Error/confirmation messages, search results |
| Delivery | Just visit the page | Victim must open a **crafted URL** |

---

## 3. Practice Target

- A **To-Do List** app, similar to the Stored XSS lab.
- Test flow: add the string `test`.
- Observation: the response is `Task 'test' could not be added.`
- Our input is **included in the error message**, so if it isn't sanitized, the page might be vulnerable.

---

## 4. Testing the Vulnerability

### Payload (same as the Stored XSS section)

```html
<script>alert(window.origin)</script>
```

### What happens
1. Enter the payload and click **Add**.
2. The **alert pops up**.
3. The error message now reads: `Task '' could not be added.`
   - The empty quotes `''` appear because the `<script>` tag is **not rendered** by the browser.

### Confirm via page source (`CTRL+U`)

```html
<div></div><ul class="list-unstyled" id="todo"><div style="padding-left:25px">Task '<script>alert(window.origin)</script>' could not be added.</div></ul>
```

- The single quotes contain the payload: `'<script>alert(window.origin)</script>'`.

### Confirm it's Non-Persistent
- **Revisit the page**: the error message is gone and the payload **doesn't execute**.
- This confirms the vulnerability is **Non-Persistent (Reflected)**.

---

## 5. How to Target a Victim

> **Question:** If it's Non-Persistent, how do we target victims?
> **Answer:** It depends on the **HTTP request method** used to send the input.

### Step 1: Identify the request type
- Open Firefox **Developer Tools**: `CTRL+Shift+I` → **Network** tab.
- Submit the `test` input again and click **Add**.
- Look at the **first row** to see the request method.
- In this lab it's a **GET** request.

### Step 2: Understand why GET matters
- **GET requests send parameters and data as part of the URL**.
- So the payload lives in the URL itself.

### Step 3: Get the payload URL
Two ways:
- Copy it from the **Firefox URL bar** after submitting the payload.
- In the **Network** tab: right-click the GET request → **Copy → Copy URL**.

### Step 4: Deliver it
- **Send the crafted URL to the victim.**
- When the victim visits it, the XSS payload **executes in their browser**.

### Example URL structure

```
http://SERVER_IP:PORT/index.php?task=<script>alert(window.origin)</script>
```

- Parameter name: `task`
- Parameter value: the XSS payload

---

## 6. Testing Workflow (Quick Reference)

1. Submit normal input (`test`) and see if it's **reflected** in a message.
2. Submit `<script>alert(window.origin)</script>`.
3. Check for the **alert**.
4. Verify via **View Page Source** (`CTRL+U`).
5. Revisit the page to confirm it **doesn't persist**.
6. Open **DevTools → Network** and check the request method (**GET** or POST).
7. If GET, copy the **URL** containing the payload for delivery.

---

## 7. Key Takeaways

- Reflected XSS = input goes **to the server and straight back** unsanitized.
- **Non-Persistent:** it disappears on refresh or navigation.
- Affects **only the user who triggers it**, so delivery relies on getting them to visit a **crafted link**.
- With **GET requests**, the payload sits in the **URL**, making it shareable.
- Error and confirmation messages are common reflection points.
- Empty quotes `''` in the rendered message hint that a script tag was injected but not displayed.

---

## 8. Quick Recall (self-test)

- [ ] What are the two types of Non-Persistent XSS?
- [ ] Why is Reflected XSS "Non-Persistent"?
- [ ] Why did the error message show `Task '' could not be added.` after the payload?
- [ ] How do you check whether the request is GET or POST?
- [ ] Why does a GET request make targeting a victim possible?
- [ ] What's the key difference between Stored and Reflected in who gets affected?

---

## 9. To Revisit / Work On

- [ ] Redo the Reflected lab and inspect the request in the **Network** tab
- [ ] Practice copying the payload URL both waysQues
- [ ] Find out what changes if the form uses **POST** instead of GET
- [ ] Compare behavior against the Stored lab side by side
- [ ] Move on to DOM-based XSS and note how it differs from Reflected
- [ ] Add screenshots of the alert, error message, and Network tab below

---

## 10. My Notes

<!-- Add your own observations, payloads tried, lab results, questions -->

Question 1
To get the flag, use the same payload we used above, but change its JavaScript code to show the cookie instead of showing the url.

in th brower

http://154.57.164.64:42835/index.php?task=%3Cscript%3Ealert(document.cookie)%3C%2Fscript%3E
Answer : HTB{r3fl3c73d_b4ck_2_m3}