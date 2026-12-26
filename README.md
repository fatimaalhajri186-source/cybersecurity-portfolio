[README (2).md](https://github.com/user-attachments/files/36861995/README.2.md)
# Fatima Alhajri — Cybersecurity Portfolio

> B.Sc. in Information Security | Hands-on training documentation across offensive security, defensive security, networking, and web application vulnerability research.

![Status](https://img.shields.io/badge/status-educational-blue) ![Scope](https://img.shields.io/badge/scope-authorized%20labs%20only-green)

---

## 👋 About Me

I'm **Fatima Alhajri**, a graduate with a **Bachelor's degree in Information Security**. This repository documents my self-paced, hands-on cybersecurity training — combining theoretical foundations with practical labs across both **offensive** and **defensive** security disciplines, plus independent vulnerability research on real-world web application security labs.

The work here spans TryHackMe's **Cyber Security 101** learning path (3 parts) and standalone research on **PortSwigger's Web Security Academy**.

---

## ⚠️ Disclaimer

All content in this repository was produced in **authorized, isolated lab environments** (TryHackMe AttackBox, PortSwigger Web Security Academy, or local VMs). None of the techniques, scripts, or commands here were used against systems without explicit permission. This repository is for **educational purposes only** — do not use any of this against systems you do not own or do not have written authorization to test.

Flags and lab-specific identifiers have been redacted/omitted where relevant, in line with platform content policies.

---

## 🗂️ Repository Structure

```
├── 01-cybersecurity-fundamentals/   # Part 1: Linux, Windows/AD, networking, cryptography
├── 02-offensive-security/           # Part 2: Exploitation, Metasploit, web hacking, OWASP Top 10
├── 03-defensive-security/           # Part 3: SOC, DFIR, incident response, SIEM, career paths
└── 04-xss-vulnerability-research/   # PortSwigger: Reflected / Stored / DOM-based XSS
```

---

## 📘 Part 1 — Cybersecurity Fundamentals
*(TryHackMe — Cyber Security 101)*

The foundational module covering the building blocks of cybersecurity:

- **Intro to Offensive & Defensive Security** — Red Team vs. Blue Team mindsets, first guided web attack, SOC/DFIR/SIEM overview
- **Linux Fundamentals (3 parts)** — Navigation, SSH, filesystem permissions, process management, crontab, package management, system logs
- **Windows & Active Directory Fundamentals** — NTFS permissions, UAC, Control Panel, Registry, BitLocker, Windows Defender, AD objects/OUs/GPOs, Trees/Forests/Trusts, Kerberos vs. NetNTLM
- **Command Line & Shells** — Windows CMD, PowerShell (object-based pipelines, cmdlets), Linux shells
- **Networking** — OSI/TCP-IP models, subnetting, DHCP, routing, ARP, TLS/SSH/VPN, Wireshark, Tcpdump, Nmap
- **Cryptography** — Symmetric/asymmetric encryption, RSA, hashing, password cracking with John the Ripper

---

## 🗡️ Part 2 — Offensive Security
*(TryHackMe — Cyber Security 101)*

Hands-on exploitation and red-team tooling:

- **CVE-2024-21413 (MonikerLink)** — Outlook exploitation, YARA detection, Wireshark analysis, remediation
- **Metasploit Framework** — Modules, Meterpreter post-exploitation, EternalBlue (MS17-010), the "Blue" box walkthrough
- **Web Hacking** — HTTP fundamentals, JavaScript security, SQL, Burp Suite, **OWASP Top 10 (2021)** full walkthrough (IDOR, SSRF, Broken Auth, Injection, and more)
- **Offensive Tooling** — Hydra, Gobuster, reverse/bind/web shells, SQLMap

---

## 🛡️ Part 3 — Defensive Security
*(TryHackMe — Cyber Security 101)*

Blue-team operations and career foundations:

- **SOC Fundamentals** — Analyst tiers, telemetry, detection engineering, IR lifecycle, metrics (MTTD/MTTR)
- **Digital Forensics** — NIST methodology, chain of custody, Windows imaging, FTK Imager, Autopsy, Volatility
- **Incident Response** — SANS (PICERL) & NIST frameworks, playbooks/runbooks, phishing incident lab
- **Logs & SIEM** — Windows Event IDs, web server log analysis, SIEM ingestion & correlation
- **Security Solutions** — Firewalls (stateless/stateful/NGFW), IDS (Snort), vulnerability scanning
- **Defensive Tooling** — CyberChef, CAPA, REMnux, FLARE VM
- **Security Principles & Career Path** — CIA Triad, Bell-LaPadula, Biba, Zero Trust, cybersecurity career domains (SOC Analyst, IR, Forensics, Malware Analyst, Pentester, Red Team)

---

## 🕸️ Project — XSS Vulnerability Research
*(PortSwigger Web Security Academy)*

An independent deep-dive into Cross-Site Scripting (XSS), the foundational client-side web vulnerability:

| Lab | Type | Status |
|---|---|---|
| Reflected XSS into HTML context with nothing encoded | Reflected XSS | ✅ Solved |
| Stored XSS into HTML context with nothing encoded | Stored XSS | ✅ Solved |
| DOM XSS in `document.write()` sink using `location.search` as source | DOM-based XSS | 🟡 Attempted — documented analysis & planned next steps |

Covers methodology, payloads, security implications, and — notably — an honest write-up of the DOM-based XSS lab that wasn't fully solved, including root-cause analysis of why the payloads failed and a concrete plan to revisit it (source/sink tracing, breakpoints, payload re-encoding).

---

## 🛠️ Tools & Technologies

`Linux` · `Windows / Active Directory` · `PowerShell` · `Metasploit` · `Meterpreter` · `Burp Suite` · `Wireshark` · `Tcpdump` · `Nmap` · `Hydra` · `Gobuster` · `SQLMap` · `YARA` · `Volatility` · `Autopsy` · `Snort` · `CyberChef` · `John the Ripper`

---

## 🎯 Skills Demonstrated

- End-to-end offensive security workflow: reconnaissance → exploitation → post-exploitation → reporting
- Defensive operations: SOC triage, digital forensics, incident response, log/SIEM analysis
- Web application security (OWASP Top 10, XSS variants, SQL injection)
- Networking fundamentals and packet-level traffic analysis
- Cryptography, hashing, and password security
- Clear, structured technical documentation and reporting

---

## 🙏 Acknowledgements

Training content based on TryHackMe's **Cyber Security 101** learning path and **PortSwigger's Web Security Academy**, supplemented with community write-ups credited inline where applicable (e.g., Z3pH7, IritT, CyferNest Sec, Jawstar).

---

## 📄 License

This documentation is shared for educational purposes. Commands and payloads are illustrative examples from sanctioned lab environments — adapt responsibly and only within authorized scope.

