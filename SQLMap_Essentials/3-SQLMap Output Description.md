# SQLMap Output Description

> HTB Academy – CPTS path | Module: SQLMap Essentials | Section: SQLMap Output Description

## 1. Why This Matters

- The scan output guides you through the **automated SQLi process**
- It shows **exactly which vulnerabilities SQLMap is exploiting**, so you can report the **injection type**
- It's useful for **manual exploitation** later, since you already know the injection type and vulnerable parameter

## 2. Quick Reference: Log Messages

| # | Log message | What it means |
|---|---|---|
| 1 | `target URL content is stable` | Identical requests give consistent responses |
| 2 | `GET parameter 'id' appears to be dynamic` | Changing the value changes the response |
| 3 | `heuristic (basic) test shows ... might be injectable (possible DBMS: 'MySQL')` | DBMS error triggered by an invalid value; **not proof** |
| 4 | `heuristic (XSS) test shows ... might be vulnerable to XSS` | Quick bonus XSS check |
| 5 | `it looks like the back-end DBMS is 'MySQL'. Skip other DBMS payloads? [Y/n]` | Narrow tests to one DBMS |
| 6 | `include all tests for 'MySQL' extending level (1) and risk (1)? [Y/n]` | Run **all** payloads for that DBMS |
| 7 | `reflective value(s) found and filtering out` | Payload echoed in response; SQLMap filters it |
| 8 | `appears to be '...' injectable (with --string="luther")` | Likely injectable; may still be a false positive |
| 9 | `time-based comparison requires a larger statistical model` | Calibrating normal response times |
| 10 | `automatically extending ranges for UNION query ...` | More UNION tests because another technique was found |
| 11 | `'ORDER BY' technique appears to be usable` | Faster column-count discovery |
| 12 | `GET parameter 'id' is vulnerable. Keep testing the others? [y/N]` | **Key message**: parameter confirmed vulnerable |
| 13 | `sqlmap identified the following injection point(s) with a total of N HTTP(s) requests` | Final proof, list of injection points |
| 14 | `fetched data logged to text files under '...'` | Session and output storage location |

## 3. Detailed Explanations

### 3.1 URL content is stable

```
target URL content is stable
```

- No major changes between responses to **continuous identical requests**
- Matters for automation: with stable responses, it's **easier to spot differences caused by SQLi attempts**
- Stability is not required: SQLMap can **automatically remove "noise"** from unstable targets

### 3.2 Parameter appears to be dynamic

```
GET parameter 'id' appears to be dynamic
```

- **Dynamic is desired**: changing the value changes the response, so the parameter may be linked to a **database**
- If **static** (no change), the value may **not be processed** by the target, at least in the current context

### 3.3 Parameter might be injectable

```
heuristic (basic) test shows that GET parameter 'id' might be injectable (possible DBMS: 'MySQL')
```

- SQLMap sends an **intentionally invalid value** (e.g. `?id=1",)..).))'`)
- A **DBMS error** in response suggests possible SQLi **and** hints at the DBMS
- ⚠️ This is **only an indication, not proof**. It must be confirmed in subsequent tests

### 3.4 Parameter might be vulnerable to XSS

```
heuristic (XSS) test shows that GET parameter 'id' might be vulnerable to cross-site scripting (XSS) attacks
```

- Not SQLMap's main purpose, but it runs a **quick heuristic XSS check**
- Handy in **large-scale tests** with many parameters, especially if **no SQLi** is found

### 3.5 Back-end DBMS is '...'

```
it looks like the back-end DBMS is 'MySQL'. Do you want to skip test payloads specific for other DBMSes? [Y/n]
```

- Normally SQLMap tests **all supported DBMSes**
- With a clear DBMS indication, you can **narrow payloads to that DBMS only** (faster)

### 3.6 Level / risk values

```
for the remaining tests, do you want to include all tests for 'MySQL' extending provided level (1) and risk (1) values? [Y/n]
```

- With a known DBMS, SQLMap can **extend tests beyond the regular ones**
- It then runs **all SQLi payloads for that DBMS**
- If **no DBMS is detected**, only the **top payloads** are tested

### 3.7 Reflective values found

```
reflective value(s) found and filtering out
```

- Parts of the payload are **echoed back in the response**
- This is "junk" that can confuse automation
- SQLMap **filters it out** before comparing against the original page

### 3.8 Parameter appears to be injectable

```
GET parameter 'id' appears to be 'AND boolean-based blind - WHERE or HAVING clause' injectable (with --string="luther")
```

- Appears injectable, but **false positives are still possible**
- For **boolean-based and time-based blind**, false positives are more likely, so at the end of the run SQLMap performs **extensive logic checks** to remove them
- **`--string="luther"`**:
  - SQLMap found a **constant string** (`luther`) in the response and uses it to tell **TRUE from FALSE**
  - This is a **strong finding**: it avoids advanced mechanisms (dynamicity/reflection removal, fuzzy comparison), so it's **not considered a false positive**

### 3.9 Time-based comparison statistical model

```
time-based comparison requires a larger statistical model, please wait........... (done)
```

- SQLMap collects **enough normal response times** to build a statistical model
- This lets it detect **deliberate delays** (e.g. `SLEEP`) even on **high-latency networks**

### 3.10 Extending UNION query tests

```
automatically extending ranges for UNION query injection technique tests as there is at least one other (potential) technique found
```

- UNION checks need **many more requests** than other types
- To save time, requests are **capped at a constant value (about 10)** by default
- If another technique has already been found, the target is **likely vulnerable**, so SQLMap **extends the range**

### 3.11 ORDER BY technique usable

```
'ORDER BY' technique appears to be usable. This should reduce the time needed to find the right number of query columns. Automatically extending the range for current UNION query injection technique test
```

- A heuristic check done **before** the real UNION payloads
- If usable, SQLMap finds the **number of UNION columns** quickly using **binary search**
- Depends on the **affected table** in the vulnerable query

### 3.12 Parameter is vulnerable

```
GET parameter 'id' is vulnerable. Do you want to keep testing the others (if any)? [y/N]
```

- **One of the most important messages**: the parameter is **confirmed vulnerable**
- Default **N** = stop after the first injection point (fine if you need just one)
- Choose **y** for **extensive testing** where you want to report **all** vulnerable parameters

### 3.13 SQLMap identified injection points

```
sqlmap identified the following injection point(s) with a total of 46 HTTP(s) requests:
```

- Followed by every injection point with **type, title, and payload**
- This is the **final proof** of successful detection and exploitation
- Lists **only provably exploitable** findings

### 3.14 Data logged to text files

```
fetched data logged to text files under '/home/user/.sqlmap/output/www.example.com'
```

- The local directory holding **logs, sessions, and output** for that target
- After the first successful detection, details are stored in **session files**
- Future runs **reuse session data** to **reduce requests** to the target

## 4. Key Takeaways

- **Heuristic findings are not proof**; wait for the confirmed "is vulnerable" and the final injection point list
- **Stable and dynamic** targets make automated detection easier
- **Narrowing to the detected DBMS** speeds up testing, and the level/risk extension runs the full payload set for it
- A constant `--string` is a **reliable TRUE/FALSE indicator**
- Blind techniques (boolean and time-based) get **extra false-positive checks** at the end
- The injection summary is **evidence for your report** and a **starting point for manual exploitation**
- **Session files** make repeat runs faster, so remember them if results seem cached or stale

## 5. Reading a Scan (Mental Checklist)

1. Is the page **stable**? Is the parameter **dynamic**?
2. Did heuristics flag a **possible DBMS** or **XSS**?
3. Which **techniques** were found injectable?
4. Did SQLMap use `--string` or other comparison mechanisms?
5. Was the **UNION column count** found?
6. Does the final **injection point list** match what you'd report?
7. Where are the **session and output files** stored?

## 6. To Revisit / Practice

- [ ] Run a scan with `-v 3` and map each log line to the table above
- [ ] Open the output directory (`~/.sqlmap/output/<target>`) and read the session and log files
- [ ] Re-run the same scan and compare request counts (session reuse)
- [ ] Test a target where the parameter is **static** and see how SQLMap behaves
- [ ] Look up how `--string` and `--code` influence boolean-based detection
- [ ] Understand how **binary search** finds the UNION column count
- [ ] Try answering `y` to "keep testing the others" on a page with multiple parameters