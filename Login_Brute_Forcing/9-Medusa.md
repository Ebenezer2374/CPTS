# Medusa: Study Notes

> Source: HTB Academy, Login Brute Forcing (Medusa)
> Status: first pass. See the "To Work On" section at the bottom.

---

## 1. What Is Medusa?

- A **fast, massively parallel, modular login brute-forcer**.
- Goal: support a wide range of services with remote authentication, so pentesters can assess login system resilience against brute force.
- Positioned as a **Hydra alternative** — similar purpose, different syntax/design.

---

## 2. Installation

```bash
# Check if already installed
medusa -h

# Install if missing (Debian/Ubuntu-based)
sudo apt-get -y update
sudo apt-get -y install medusa
```

> Usually **pre-installed** on pentesting distros, same as Hydra.

---

## 3. Basic Syntax

```bash
medusa [target_options] [credential_options] -M module [module_options]
```

### Core flags

| Flag | Meaning | Example |
|---|---|---|
| `-h HOST` / `-H FILE` | Single target / file of targets | `-h 192.168.1.10` or `-H targets.txt` |
| `-u USERNAME` / `-U FILE` | Single username / file of usernames | `-u admin` or `-U usernames.txt` |
| `-p PASSWORD` / `-P FILE` | Single password / file of passwords | `-p password123` or `-P passwords.txt` |
| `-M MODULE` | Service module to use | `-M ssh` |
| `-m "MODULE_OPTION"` | Extra module-specific parameters (quoted) | `-m "POST /login.php HTTP/1.1\r\n...username=^USER^&password=^PASS^"` |
| `-t TASKS` | Parallel login attempts | `-t 4` |
| `-f` / `-F` | Fast mode: stop after first success — on **current host** (`-f`) or **any host** (`-F`) | `-f` / `-F` |
| `-n PORT` | Non-default port | `-n 2222` |
| `-v LEVEL` | Verbosity (1–6, higher = more detail) | `-v 4` |

**Pattern to remember (same convention as Hydra):**
- Lowercase flag (`-h`, `-u`, `-p`) = **single value**
- Uppercase flag (`-H`, `-U`, `-P`) = **file of values**

---

## 4. Medusa vs. Hydra: Flag Comparison

| Purpose | Hydra | Medusa |
|---|---|---|
| Target host | `(no flag, positional)` or `-M targets.txt` | `-h` / `-H` |
| Username | `-l` / `-L` | `-u` / `-U` |
| Password | `-p` / `-P` | `-p` / `-P` (same) |
| Module/service | `service://server` (positional) | `-M MODULE` |
| Non-default port | `-s` | `-n` |
| Stop after first success | `-f` | `-f` (current host) / `-F` (any host) |
| Verbose | `-v` / `-V` | `-v LEVEL` (1–6) |

> **Key distinction:** Hydra's "stop after first success" is a single flag (`-f`); Medusa splits it into **per-host** (`-f`) vs. **global** (`-F`) stopping behavior — useful when attacking multiple targets at once.

---

## 5. Medusa Modules

| Module | Service/Protocol | Description | Example |
|---|---|---|---|
| `ftp` | File Transfer Protocol | Brute-force FTP logins | `medusa -M ftp -h 192.168.1.100 -u admin -P passwords.txt` |
| `http` | HTTP (GET/POST) | Brute-force web login forms | `medusa -M http -h www.example.com -U users.txt -P passwords.txt -m DIR:/login.php -m FORM:username=^USER^&password=^PASS^` |
| `imap` | IMAP | Brute-force email access logins | `medusa -M imap -h mail.example.com -U users.txt -P passwords.txt` |
| `mysql` | MySQL DB | Brute-force MySQL credentials | `medusa -M mysql -h 192.168.1.100 -u root -P passwords.txt` |
| `pop3` | POP3 | Brute-force email retrieval logins | `medusa -M pop3 -h mail.example.com -U users.txt -P passwords.txt` |
| `rdp` | Remote Desktop Protocol | Brute-force RDP logins | `medusa -M rdp -h 192.168.1.100 -u admin -P passwords.txt` |
| `ssh` (SSHv2) | Secure Shell | Brute-force SSH logins | `medusa -M ssh -h 192.168.1.100 -u root -P passwords.txt` |
| `svn` | Subversion (version control) | Brute-force SVN repository credentials | `medusa -M svn -h 192.168.1.100 -u admin -P passwords.txt` |
| `telnet` | Telnet | Brute-force Telnet logins (older systems) | `medusa -M telnet -h 192.168.1.100 -u admin -P passwords.txt` |
| `vnc` | VNC | Brute-force remote desktop credentials | `medusa -M vnc -h 192.168.1.100 -P passwords.txt` |
| `web-form` | Web Login Forms | Brute-force HTTP POST login forms | `medusa -M web-form -h www.example.com -U users.txt -P passwords.txt -m FORM:"username=^USER^&password=^PASS^:F=Invalid"` |

> Note the overlap with Hydra's `http-post-form` module (previous section) — Medusa's `web-form`/`http` modules serve the same purpose, with `F=` failure-condition syntax carried over.

---

## 6. Worked Examples

### 6.1 Targeting an SSH Server
```bash
medusa -h 192.168.0.100 -U usernames.txt -P passwords.txt -M ssh
```
- Target: `192.168.0.100`
- Usernames from `usernames.txt`, passwords from `passwords.txt`
- Module: `ssh`

### 6.2 Targeting Multiple Web Servers (Basic HTTP Auth)
```bash
medusa -H web_servers.txt -U usernames.txt -P passwords.txt -M http -m GET
```
- `-H web_servers.txt` → list of multiple target web servers (file, not single host)
- `-M http -m GET` → HTTP module using GET requests
- Multiple threads check each server efficiently for weak credentials

### 6.3 Testing for Empty or Default Passwords
```bash
medusa -h 10.0.0.5 -U usernames.txt -e ns -M service_name
```
- `-e n` → also try an **empty password**
- `-e s` → also try password **matching the username** (default-credential pattern)
- `-e ns` → combines both checks in one run
- `service_name` → placeholder, replace with the actual module (e.g. `ssh`, `ftp`)

> **New flag to remember: `-e [n|s]`** — not in the core flag table above, but useful for quickly catching default/empty-password accounts without building a dedicated wordlist.

---

## 7. Connecting to Earlier Sections

- Same core brute-force logic as **Hydra** — different CLI syntax, same underlying attack strategy.
- `F=` failure-condition syntax in `web-form`/`http` module echoes Hydra's `http-post-form` condition string (previous section).
- `-e ns` directly relates to the **Default Credentials** section (Password Security Fundamentals) — automates testing for default/empty passwords instead of manually trying a credentials table.

---

## 8. Key Terms (Glossary)

- **Module (`-M`)**: Medusa's protocol-specific plugin (ssh, ftp, http, etc.) — equivalent to Hydra's service
- **Module options (`-m`)**: extra parameters a specific module needs (form fields, HTTP method, failure string, etc.)
- **Fast mode (`-f` / `-F`)**: stop scanning after first valid credential found — per host or globally
- **`-e n` / `-e s`**: additional checks for empty passwords / username-as-password

---

## 9. To Work On

- [ ] Install/verify Medusa in my lab environment
- [ ] Run the SSH example against a test target and compare speed/output format to Hydra
- [ ] Build a Medusa `web-form` command for the same login form used in the Hydra `http-post-form` section — compare syntax directly
- [ ] Practice the `-e ns` empty/default-password check against a lab host
- [ ] Read Medusa's full `-h` output and note any modules/flags not covered here
- [ ] Write a personal cheat sheet comparing Hydra vs. Medusa flag-for-flag

## 10. My Notes