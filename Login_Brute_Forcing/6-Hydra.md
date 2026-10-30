# Hydra: Study Notes

> Source: HTB Academy, Login Brute Forcing (Hydra)
> Status: first pass. See the "To Work On" section at the bottom.

---

## 1. What Is Hydra?

- A **fast network login cracker** supporting many attack protocols.
- Can brute-force a wide range of services: web apps, SSH, FTP, databases, and more.

### Why it's popular
| Strength | Why it matters |
|---|---|
| **Speed/Efficiency** | Uses **parallel connections** to try multiple logins simultaneously |
| **Flexibility** | Supports many protocols/services — adaptable to different attack scenarios |
| **Ease of use** | Clear CLI syntax despite its power |

---

## 2. Installation

```bash
# Check if already installed
hydra -h

# Install if missing (Debian/Ubuntu-based)
sudo apt-get -y update
sudo apt-get -y install hydra
```

> Usually **pre-installed** on pentesting distros (Kali, ParrotSec).

---

## 3. Basic Syntax

```bash
hydra [login_options] [password_options] [attack_options] [service_options]
```

### Core flags

| Flag | Meaning | Example |
|---|---|---|
| `-l LOGIN` / `-L FILE` | Single username / file of usernames | `-l admin` or `-L usernames.txt` |
| `-p PASS` / `-P FILE` | Single password / file of passwords | `-p password123` or `-P passwords.txt` |
| `-t TASKS` | Number of parallel threads | `-t 4` |
| `-f` | **Fast mode**: stop after first successful login found | `-f` |
| `-s PORT` | Target a non-default port | `-s 2222` |
| `-v` / `-V` | Verbose output (V = more verbose) | `-v` / `-V` |
| `service://server` | Target service + address | `hydra ssh://192.168.1.100` |
| `/OPT` | Service-specific options | `-m "POST:user=^USER^&pass=^PASS^"` |

**Pattern to remember:**
- Lowercase flag (`-l`, `-p`) = **single value**
- Uppercase flag (`-L`, `-P`) = **file of values**

---

## 4. Hydra Service Modules

| Service | Protocol | Description | Example |
|---|---|---|---|
| `ftp` | File Transfer Protocol | Brute-force FTP logins | `hydra -l admin -P pw.txt ftp://192.168.1.100` |
| `ssh` | Secure Shell | Brute-force SSH logins | `hydra -l root -P pw.txt ssh://192.168.1.100` |
| `http-get` / `http-post` | HTTP web forms | Brute-force web login forms (GET or POST) | `hydra -l admin -P pw.txt http://192.168.1.100 http-post-form "/login.php:user=^USER^&pass=^PASS^:F=incorrect"` |
| `smtp` | Mail sending | Brute-force SMTP credentials | `hydra -l admin -P pw.txt smtp://mail.server.com` |
| `pop3` | Mail retrieval | Brute-force POP3 credentials | `hydra -l user@example.com -P pw.txt pop3://mail.server.com` |
| `imap` | Mail access | Brute-force IMAP credentials | `hydra -l user@example.com -P pw.txt imap://mail.server.com` |
| `mysql` | MySQL DB | Brute-force MySQL logins | `hydra -l root -P pw.txt mysql://192.168.1.100` |
| `mssql` | MS SQL Server | Brute-force SQL Server logins | `hydra -l sa -P pw.txt mssql://192.168.1.100` |
| `vnc` | Remote desktop | Brute-force VNC access | `hydra -P pw.txt vnc://192.168.1.100` |
| `rdp` | Remote Desktop Protocol | Brute-force RDP logins | `hydra -l admin -P pw.txt rdp://192.168.1.100` |

---

## 5. Worked Examples

### 5.1 Brute-forcing HTTP Basic Authentication
```bash
hydra -L usernames.txt -P passwords.txt www.example.com http-get
```
- Uses `usernames.txt` + `passwords.txt`.
- Targets `www.example.com`.
- Uses the `http-get` module for HTTP Basic Auth.

### 5.2 Targeting Multiple SSH Servers at Once
```bash
hydra -l root -p toor -M targets.txt ssh
```
- Single username (`root`) + single password (`toor`).
- `-M targets.txt` → list of target IPs to attack **in parallel**.
- Uses the `ssh` module.

> New flag here: **`-M FILE`** = list of target servers (not seen in the basic flag table above — worth adding to my own cheat sheet).

### 5.3 FTP on a Non-Standard Port
```bash
hydra -L usernames.txt -P passwords.txt -s 2121 -V ftp.example.com ftp
```
- `-s 2121` → non-default port.
- `-V` → verbose output for detailed monitoring.
- Uses the `ftp` module.

### 5.4 Brute-Forcing a Web Login Form (POST)
```bash
hydra -l admin -P passwords.txt www.example.com http-post-form "/login:user=^USER^&pass=^PASS^:S=302"
```
- Known username: `admin`.
- Form fields templated with `^USER^` and `^PASS^` placeholders.
- `S=302` → defines **success condition** (HTTP redirect status code 302 = successful login).
- Contrast: `F=incorrect` (seen in the service table) defines a **failure condition** by matching a string in the response instead.

### 5.5 Advanced RDP Brute-Forcing (Character-Set Generation)
```bash
hydra -l administrator -x 6:8:abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789 192.168.1.100 rdp
```
- `-x MIN:MAX:CHARSET` → **generates passwords on the fly** instead of using a wordlist.
  - `6:8` = length range (6 to 8 characters).
  - Character set = lowercase + uppercase + digits.
- Known username: `administrator`.
- Uses the `rdp` module.

> New flag here: **`-x MIN:MAX:CHARSET`** = pure brute-force generation mode (as opposed to `-P wordlist.txt` dictionary mode). Useful when no wordlist fits but you know length/charset constraints.

---

## 6. Flags Seen Across Examples (Consolidated)

| Flag | Meaning |
|---|---|
| `-l` / `-L` | Single username / username file |
| `-p` / `-P` | Single password / password file |
| `-t` | Number of parallel tasks/threads |
| `-f` | Stop after first success |
| `-s` | Non-default port |
| `-v` / `-V` | Verbose / more verbose |
| `-M` | File of multiple target hosts |
| `-x MIN:MAX:CHARSET` | Generate passwords on the fly (brute-force mode) |
| `S=` (in form string) | Success condition (e.g. status code) |
| `F=` (in form string) | Failure condition (e.g. string match) |

---

## 7. Key Terms (Glossary)

- **Parallel connections / threads (`-t`)**: multiple login attempts run simultaneously to speed up an attack
- **Service module**: Hydra's protocol-specific plugin (ssh, ftp, http-post-form, etc.)
- **`^USER^` / `^PASS^`**: placeholders Hydra substitutes with candidate username/password in form-based attacks
- **Success/failure condition (`S=` / `F=`)**: how Hydra decides whether a login attempt worked, for protocols without a clean built-in signal (like web forms)
- **On-the-fly generation (`-x`)**: brute-force mode where Hydra builds candidates from a length range + character set, instead of reading a wordlist

---

## 8. To Work On

- [ ] Install/verify Hydra in my own lab environment
- [ ] Run the HTTP Basic Auth example against a test target
- [ ] Run the SSH `-M targets.txt` example against multiple lab VMs
- [ ] Practice crafting `http-post-form` strings for a real login form (inspect form fields first)
- [ ] Understand how to find the right `S=` / `F=` condition for a target (check response codes/content manually first)
- [ ] Try the `-x` character-set generation mode and compare timing vs. a wordlist approach
- [ ] Read Hydra's full `-h` output and note any flags not covered in this module

## 9. My Notes
