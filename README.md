# DVWA Penetration Testing with SIEM-Correlated Detection Analysis

**Author:** Harold Tacastacas — SOC Analyst, Radenta Technologies Inc. | CompTIA Security+
[Portfolio](https://haroldtacastacas.vercel.app/) · [GitHub](https://github.com/RoldTech)

> A full offensive-to-defensive exercise: exploit a deliberately vulnerable web app end-to-end, then pivot to the blue-team side and prove each attack left a fingerprint in the SIEM. This project demonstrates both penetration testing methodology and SOC-style detection validation in one lab.

---

## Why this project

Most student pentest write-ups stop at "I found the vulnerability." This one goes further: every offensive action in this lab is **cross-referenced against Suricata IDS alerts ingested into an ELK (Elasticsearch/Kibana) stack**, closing the loop between attacker activity and defender visibility — the exact skill set a SOC analyst role requires.

---

## Lab Architecture

| Host | Role | IP | Notes |
|---|---|---|---|
| Kali Linux | Attacker | `10.10.1.10` | ZAP, SQLmap, Hydra, Metasploit, netcat |
| Metasploitable2 | Target | `10.10.1.20` | Hosts DVWA on Apache/PHP/MySQL |
| SIEM (Ubuntu) | Detection | `10.0.2.3` | Suricata IDS + Elasticsearch + Kibana |

**Network design:** the SIEM is dual-homed — one NIC on a NAT Network for management/Kibana access, and a second NIC in **promiscuous mode on an internal lab segment** purely to passively capture attacker↔target traffic, mirroring how a real network tap/SPAN port feeds an IDS sensor.

```
┌─────────────┐        Internal Network "labnet"        ┌──────────────────┐
│ Kali Linux  │ ───────────────────────────────────────▶│  Metasploitable2 │
│ 10.10.1.10  │                                          │   10.10.1.20     │
└──────┬──────┘                                          └────────┬─────────┘
       │                                                           │
       │                 (mirrored/promiscuous)                   │
       └──────────────────────┐             ┌──────────────────────┘
                               ▼             ▼
                        ┌────────────────────────┐
                        │   SIEM (Suricata IDS)   │
                        │  + Elasticsearch/Kibana │
                        │      10.0.2.3:5601      │
                        └────────────────────────┘
```

---

## Methodology (Phases)

### Phase 1-2 — Reconnaissance & Vulnerability Scanning
- Directory/content discovery with **Gobuster** and **Nikto** against the DVWA host.
- **OWASP ZAP** spidering and scoped active scan against DVWA, identifying missing security headers, CSRF weaknesses, cookie flags, and information disclosure issues.

### Phase 3 — SQL Injection Exploitation
- Captured a vulnerable request from `/dvwa/vulnerabilities/sqli/` via ZAP and fed it to **SQLmap**.
- Enumerated **7 databases**, identified 2 tables in the `dvwa` schema, and performed a full dump of the `users` table — recovering and cracking all 5 account password hashes (MD5, dictionary-based).
- **SIEM correlation:** confirmed Suricata alerts time-aligned with the injection traffic in Kibana.

### Phase 4 — Authentication Brute Forcing
- Captured the DVWA login POST structure and failure string via ZAP.
- Used **Hydra** (`http-post-form` module) to brute-force the `admin` account, confirming the credential `admin:password` matched the SQLmap-recovered hash.
- **SIEM correlation:** 6 Suricata alerts clustered exactly within the Hydra attack window.

### Phase 5 — Command Injection & Reverse Shell (Manual + Metasploit)
- Confirmed OS command injection on `/dvwa/vulnerabilities/exec/` (`127.0.0.1; id` → `uid=33(www-data)`).
- **Manual exploitation:** netcat listener + injected `nc -e /bin/bash` payload → verified live shell (`whoami`, `pwd`, `/etc/passwd`).
- **Advanced exploitation:** generated a PHP Meterpreter payload with `msfvenom`, served it via a Python HTTP server, triggered it through the same injection point, and caught a full **Meterpreter session** in Metasploit's `multi/handler`.
- **Post-exploitation:** ran `sysinfo`, `ps`, and a privilege-escalation check (`sudo -l`, SUID binary enumeration) from inside the Meterpreter shell.
- **SIEM correlation:** validated that Suricata flagged anomalous HTTP traffic at the same timestamps as the exploitation attempts.

### Phase 6-7 — Cross-Tool Correlation & Cleanup
- Reviewed the full attack timeline in Kibana end-to-end across all phases.
- Properly terminated all shells/sessions, shut down lab VMs, and organized evidence for reporting.

---

## Key Findings

| # | Vulnerability | Phase | Severity | Evidence |
|---|---|---|---|---|
| 1 | SQL Injection (GET `id` parameter) | 3 | **Critical** | Full DB dump, cracked credentials |
| 2 | Weak/default credentials, no account lockout | 4 | **High** | Hydra successful brute force |
| 3 | OS Command Injection | 5 | **Critical** | Remote shell + Meterpreter session |
| 4 | Missing anti-CSRF tokens (systemic) | 2 | Medium | ZAP passive alerts |
| 5 | Missing security headers (CSP, X-Content-Type-Options, anti-clickjacking) | 2 | Medium | ZAP passive alerts |
| 6 | Cookies without `HttpOnly`/`SameSite` | 2 | Medium | ZAP passive alerts |
| 7 | Information disclosure (`X-Powered-By`, `Server` headers, `phpinfo.php`) | 2 | Low-Medium | ZAP passive alerts |

## Remediation Recommendations

1. **Parameterize all SQL queries** / use prepared statements — eliminates the injection class entirely.
2. **Never pass user input to a shell** (`exec`, `shell_exec`, `system`) — use safe APIs or strict allow-list input validation.
3. Enforce **account lockout / rate limiting** on login endpoints and require strong, unique credentials.
4. Add standard **security headers** (CSP, `X-Content-Type-Options`, `X-Frame-Options`) and set `HttpOnly` + `SameSite` on all cookies.
5. Remove debug/info-disclosure endpoints (`phpinfo.php`) and suppress version banners in production.
6. Feed IDS/IPS alerts (Suricata) into a SIEM with **alert-to-asset correlation** and tune detection rules beyond generic anomaly signatures toward attack-specific signatures (e.g., SQLi/command-injection patterns), since this lab's default ruleset only flagged generic "HTTP excessive header repetition" rather than named attack signatures.

---

## Tools Used

`Kali Linux` · `OWASP ZAP` · `SQLmap` · `Hydra` · `Metasploit Framework` (`msfvenom`, `multi/handler`, Meterpreter) · `netcat` · `Gobuster` · `Nikto` · `Suricata IDS` · `Elasticsearch` · `Kibana`

---

## Evidence Gallery

| | |
|---|---|
| ![Metasploit console](screenshots/01-metasploit-console-launch.png) Metasploit Framework console launch | ![Payload setup](screenshots/02-exploit-multi-handler.png) Configuring `multi/handler` with PHP Meterpreter payload |
| ![msfvenom](screenshots/03-msfvenom-payload-generated.png) Generating the reverse shell payload with `msfvenom` | ![HTTP server](screenshots/04-python-http-server.png) Serving the payload via Python HTTP server |
| ![Injection](screenshots/05-dvwa-payload-injection.png) Injecting the payload through DVWA's command execution flaw | ![Session opened](screenshots/06-meterpreter-session-opened.png) Meterpreter session successfully opened |
| ![getuid/sysinfo](screenshots/07-meterpreter-getuid-sysinfo.png) Confirming target identity (`www-data`, Metasploitable 2.6.24) | ![Process list](screenshots/08-meterpreter-process-list.png) Enumerating running processes on the target |
| ![Sudo check](screenshots/09-privesc-sudo-check.png) Privilege escalation check — `sudo -l` | ![SUID binaries](screenshots/10-privesc-suid-binaries.png) Enumerating SUID binaries for privesc paths |
| ![Download log](screenshots/11-payload-download-log.png) Server log confirming payload downloaded to target | ![Shell verified](screenshots/12-command-injection-shell-verified.png) Manual reverse shell — target `/etc/passwd` confirms real access |
| ![ls dvwa exec](screenshots/13-reverse-shell-ls-dvwa-exec.png) Shell access confirmed inside DVWA's own web root | ![Kibana correlation](screenshots/14-kibana-suricata-alerts-correlation.png) Kibana: Suricata alerts time-correlated with attack traffic |
| ![Alert signatures](screenshots/15-kibana-alert-signatures.png) Suricata alert signatures observed during exploitation | |

---

## Disclaimer

This assessment was performed exclusively in an **isolated, offline VirtualBox lab environment** against intentionally vulnerable software (DVWA on Metasploitable2) for educational purposes. No production systems or third-party networks were targeted. All techniques described here should only be used in environments you own or are explicitly authorized to test.
