# Handling SQLMap Errors

> HTB Academy – CPTS path | Module: SQLMap Essentials | Section: Handling SQLMap Errors

## 1. Why This Matters

- Many setup/usage problems happen when configuring SQLMap or feeding it HTTP requests
- This section covers the **recommended diagnostic tools** for finding and fixing the cause

## 2. Quick Reference: Diagnostic Options

| Option | Purpose |
|---|---|
| `--parse-errors` | Parse and **display DBMS error messages** during the run |
| `-t FILE` | **Store all traffic** (requests + responses) to a file |
| `-v LEVEL` | Raise **verbosity** (0–6) — shows debug info and live traffic |
| `--proxy=URL` | Route all traffic through a **MITM proxy** (e.g. Burp) |

## 3. Display Errors (`--parse-errors`)

```bash
sqlmap -u "<URL>" --parse-errors
```

- Parses **DBMS error messages** (if any) and prints them **as part of the run**
- Gives **clarity on the actual issue**, so you can fix it properly

### Example output

```
[16:09:20] [INFO] testing if GET parameter 'id' is dynamic
[16:09:20] [INFO] GET parameter 'id' appears to be dynamic
[16:09:20] [WARNING] parsed DBMS error message: 'SQLSTATE[42000]: Syntax error or access violation: 1064 You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '))"',),)((' at line 1'"
[16:09:20] [INFO] heuristic (basic) test shows that GET parameter 'id' might be injectable (possible DBMS: 'MySQL')
[16:09:20] [WARNING] parsed DBMS error message: 'SQLSTATE[42000]: Syntax error or access violation: 1064 You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ''YzDZJELylInm' at line 1'
```

- Without `--parse-errors`, these DBMS errors would stay **hidden inside the raw response**, not printed in the log

## 4. Store the Traffic (`-t`)

```bash
sqlmap -u "http://www.target.com/vuln.php?id=1" --batch -t /tmp/traffic.txt
```

- Writes **all sent and received HTTP traffic** to the given file
- Lets you **manually inspect** requests/responses afterward to find where the issue occurs

### Viewing it

```bash
cat /tmp/traffic.txt
```

```http
HTTP request [#1]:
GET /?id=1 HTTP/1.1
Host: www.example.com
Cache-control: no-cache
Accept-encoding: gzip,deflate
Accept: */*
User-agent: sqlmap/1.4.9 (http://sqlmap.org)
Connection: close

HTTP response [#1] (200 OK):
Date: Thu, 24 Sep 2020 14:12:50 GMT
Server: Apache/2.4.41 (Ubuntu)
Vary: Accept-Encoding
Content-Encoding: gzip
Content-Length: 914
Connection: close
Content-Type: text/html; charset=UTF-8
URI: http://www.example.com:80/?id=1

<!DOCTYPE html>
<html lang="en">
...
```

- File contains **every request/response pair**, numbered (`[#1]`, `[#2]`, ...)
- Good for comparing what SQLMap *actually sent* vs what you expected

## 5. Verbose Output (`-v`)

```bash
sqlmap -u "http://www.target.com/vuln.php?id=1" -v 6 --batch
```

- `-v` controls verbosity level, **0 to 6** (default is 1)
- `-v 6` = **maximum detail**: prints debug steps, full outgoing/incoming traffic, in **real time**

### Example output (`-v 6`)

```
[16:17:40] [DEBUG] cleaning up configuration parameters
[16:17:40] [DEBUG] setting the HTTP timeout
[16:17:40] [DEBUG] setting the HTTP User-Agent header
[16:17:40] [DEBUG] creating HTTP requests opener object
[16:17:40] [DEBUG] resolving hostname 'www.example.com'
[16:17:40] [INFO] testing connection to the target URL
[16:17:40] [TRAFFIC OUT] HTTP request [#1]:
GET /?id=1 HTTP/1.1
Host: www.example.com
...
[16:17:40] [DEBUG] declared web page charset 'utf-8'
[16:17:40] [TRAFFIC IN] HTTP response [#1] (200 OK):
Date: Thu, 24 Sep 2020 14:17:40 GMT
...
```

| Log tag | Meaning |
|---|---|
| `[DEBUG]` | Internal setup/configuration steps |
| `[INFO]` | Normal progress info |
| `[WARNING]` | Something to pay attention to (not fatal) |
| `[TRAFFIC OUT]` | **Full outgoing HTTP request** |
| `[TRAFFIC IN]` | **Full incoming HTTP response** |

- Lets you **follow along with everything SQLMap does, live**, instead of waiting for a final summary

## 6. Using a Proxy (`--proxy`)

```bash
sqlmap -u "<URL>" --proxy=http://127.0.0.1:8080
```

- Routes **all SQLMap traffic through a MITM proxy** (e.g. Burp Suite)
- Benefits:
  - **Manually inspect** every request SQLMap sends
  - **Repeat/replay** individual requests
  - Use **all of Burp's features** (Repeater, Intruder, etc.) on SQLMap's traffic

## 7. Choosing the Right Tool

| Situation | Use |
|---|---|
| Want to see the actual **DBMS error** behind a failure | `--parse-errors` |
| Need a **saved record** of all requests/responses to review later | `-t FILE` |
| Want to watch SQLMap work **live**, step by step | `-v 6` |
| Want to **manually poke at** or replay SQLMap's requests | `--proxy` (with Burp) |

These are **not mutually exclusive** — commonly combined, e.g.:

```bash
sqlmap -u "<URL>" --batch --parse-errors -v 3 -t /tmp/traffic.txt --proxy=http://127.0.0.1:8080
```

## 8. Key Takeaways

- `--parse-errors` surfaces **DBMS errors** directly in the log, instead of leaving them buried in the HTML response
- `-t` gives a **full, reviewable traffic log** saved to disk
- `-v` (0–6) scales from quiet to **fully verbose debug + live traffic**
- `--proxy` hands SQLMap's traffic to **Burp** (or similar) for deeper manual work
- These tools are for **diagnosing why detection/exploitation isn't working** as expected
- Combine them when troubleshooting a stubborn target

## 9. Command Cheat Sheet

```bash
# Show parsed DBMS errors
sqlmap -u "<URL>" --parse-errors

# Save full traffic to a file
sqlmap -u "<URL>" --batch -t /tmp/traffic.txt

# Max verbosity (debug + live traffic)
sqlmap -u "<URL>" -v 6 --batch

# Route through Burp
sqlmap -u "<URL>" --proxy=http://127.0.0.1:8080

# Combined troubleshooting run
sqlmap -u "<URL>" --batch --parse-errors -v 3 -t /tmp/traffic.txt --proxy=http://127.0.0.1:8080
```

## 10. To Revisit / Practice

- [ ] Run a scan with `--parse-errors` against a deliberately broken/invalid parameter and read the DBMS error
- [ ] Use `-t` to save traffic, then manually review the file for anything SQLMap's summary didn't mention
- [ ] Step through `-v 0` to `-v 6` on the same target and note what changes at each level
- [ ] Set up Burp as a listening proxy and run SQLMap with `--proxy` against a lab target
- [ ] Try replaying one of SQLMap's captured requests in Burp Repeater
- [ ] Practice combining `--parse-errors`, `-v`, `-t`, and `--proxy` in one troubleshooting run