# NETWORKWALKS--GISELLE-B084-WK4-CYBERSECURITY-FINAL-PROJECT
Cybersecurity final project
# Black-Box Web Application Penetration Test — Mediroza General Hospital

> **Disclaimer:** This assessment was conducted as part of the **NetworkWalks Cybersecurity & Ethical Hacking Internship (Batch B084)** against a designated training target (`https://medirozahospital.com`) under written authorization and strict rules of engagement for educational purposes only. Sensitive/PII data should be redacted prior to public publication.

## 📌 Engagement Overview

| Attribute | Details |
| :--- | :--- |
| **Prepared By** | Giselle Coutinho |
| **Batch / Track** | Batch B084 — Cybersecurity & Ethical Hacking Internship |
| **Program / Coordinator** | NetworkWalks |
| **Target** | `https://medirozahospital.com` |
| **Assessment Type** | Authorized Black-Box Web Application Penetration Test |
| **Duration** | 5 Days (Week 4) |
| **Overall Risk Rating** | **Critical** |

---

## 🧭 Methodology

Testing followed a five-phase black-box methodology within scope (no social engineering, no denial-of-service, no out-of-scope testing):

1. **Reconnaissance:** Passive WHOIS and DNS enumeration to map domain registration, hosting, mail, and service records.
2. **Fingerprinting:** HTTP response header inspection and Web Application Firewall (WAF) identification.
3. **Enumeration:** Directory and file discovery to identify hidden, legacy, or misconfigured paths.
4. **Exploitation:** Authentication input testing on the patient portal and verification of access controls on downloadable reports.
5. **Post-Exploitation Analysis:** Hash extraction, password strength evaluation on encrypted PDFs, and impact analysis of exposed backup artifacts.

---

## 🛠️ Tools Used

- `whois` — Domain registration and registrar lookup
- `nslookup` & `dnsrecon` — DNS resolution and record enumeration (`A`, `AAAA`, `NS`, `MX`, `TXT`, `SRV`)
- `curl` — HTTP status, redirect, and response header inspection
- `wafw00f` — Web Application Firewall fingerprinting
- `dirsearch` — Directory and file enumeration
- Manual authentication & input-handling testing
- **NetworkWalks PDF Hash Calculator** — Hash extraction (`pdf2john` / `hashcat`-compatible format)
- **NetworkWalks Hash Cracking Tool** — Dictionary and targeted brute-force password recovery

---

## 🚨 Summary of Findings

| # | Finding | Severity | Summary of Impact |
| :- | :--- | :---: | :--- |
| **1** | Exposed Legacy Backup Directory (`/old/`) with Directory Listing | **Critical** | Publicly browsable directory exposing a database backup file (`mediroza_db_backup_2019.sql`). |
| **2** | SQL Injection in Patient Portal Login | **Critical** | Authentication form accepted SQL injection input without proper sanitization/parameterization, risking auth bypass and database exposure. |
| **3** | Patient PDF Reports Retrievable Without Proper Access Control | **High** | Confidential pathology PDFs (`patient_report_1.pdf` – `patient_report_3.pdf`) could be retrieved in breach of intended patient-only access controls. |
| **4** | Weak PDF Encryption with Guessable Passwords | **High** | Revision 3 / 128-bit RC4 encrypted PDFs used weak/guessable passwords (`123456`, `password`, and a symbol-based password), rendering file encryption ineffective. |
| **5** | Internal Staff and Shareholder Data Exposed via Backup File | **Critical** | Exposed SQL dump contained sensitive HR/payroll records (`staff` table) and ownership/cap-table data (`shareholders` table). |
| **6** | `robots.txt` Disclosure | **Low** | Publicly accessible `robots.txt` aided reconnaissance by revealing path structure. |

---

## 🛡️ Key Recommendations

### Immediate (Critical / High)
- **Remove Exposed Backups & Disable Directory Listing:** Move backups outside the web root/off-server and disable directory indexing (`Options -Indexes` or server equivalent).
- **Fix SQL Injection:** Use parameterized queries / prepared statements exclusively, validate input server-side, and tune WAF rules.
- **Enforce Server-Side Authorization:** Tie document downloads strictly to authenticated, authorized user sessions rather than direct or predictable access.
- **Incident & Credential Response:** Treat exposed backup records as compromised, rotate exposed credentials/secrets, and follow applicable breach notification procedures.

### Short-Term & Ongoing
- **Stronger File Protection:** Enforce randomly generated passwords (12+ characters) and upgrade PDF encryption to stronger modern standards (e.g., AES-256) where supported.
- **Harden `robots.txt`:** Avoid relying on obscurity to hide sensitive or administrative paths.
- **Continuous Hygiene:** Run scheduled vulnerability/configuration checks, audit backup storage regularly, and reinforce secure coding practices.

---
