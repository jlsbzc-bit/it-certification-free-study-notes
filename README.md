# Free IT & Cloud Certification Study Notes (2026)

Concise, blueprint-aligned open study notes for **CompTIA Security+ (SY0-701)** and **AWS Certified Cloud Practitioner (CLF-C02)**—built for fast review before exam day.

> **Interactive Practice & Searchable Tables:** [exam.0ub.com](https://exam.0ub.com/)
> **Free Private Exam & Passport Photo Resizer (20KB–50KB / 2x2" / 35x45mm, zero uploads):** [resize.0ub.com](https://resize.0ub.com/)

---

## 1. CompTIA Security+ (SY0-701) Quick Reference

- **Free Interactive SY0-701 Practice Quiz:** [https://exam.0ub.com/security-plus/](https://exam.0ub.com/security-plus/)
- **Full Searchable Ports & Protocols Table:** [https://exam.0ub.com/security-plus/ports-cheat-sheet/](https://exam.0ub.com/security-plus/ports-cheat-sheet/)
- **Must-Know SY0-701 Acronyms:** [https://exam.0ub.com/security-plus/acronyms-cheat-sheet/](https://exam.0ub.com/security-plus/acronyms-cheat-sheet/)

### High-Frequency Ports & Secure Replacements

| Plaintext Protocol (Port) | Secure Replacement (Port) | Key Exam Note |
| :--- | :--- | :--- |
| FTP (20/21) | **SFTP (22)** / **FTPS (990)** | Encrypted file transfer |
| Telnet (23) | **SSH (22)** | Encrypted remote CLI administration |
| HTTP (80) | **HTTPS (443)** | Web traffic over TLS |
| LDAP (389) | **LDAPS (636)** | Encrypted Active Directory queries |
| SNMPv1/v2 (161/162) | **SNMPv3 (161/162)** | Adds authentication + encryption |
| Syslog (514 UDP) | **Syslog over TLS (6514 TCP)** | Tamper-resistant centralized logging |

### Quantitative Risk Formulas
- `SLE = Asset Value × Exposure Factor (EF)`
- `ALE = SLE × Annualized Rate of Occurrence (ARO)`
- **RPO** = Max acceptable data loss | **RTO** = Max acceptable downtime

---

## 2. AWS Certified Cloud Practitioner (CLF-C02) Quick Reference

- **Free Interactive AWS CLF-C02 Practice Quiz:** [https://exam.0ub.com/aws-clf-c02/](https://exam.0ub.com/aws-clf-c02/)
- **AWS Core Services Comparison Table:** [https://exam.0ub.com/aws-clf-c02/services-cheat-sheet/](https://exam.0ub.com/aws-clf-c02/services-cheat-sheet/)

### Lookalike AWS Services Decoded

| Pair | Difference to Remember |
| :--- | :--- |
| **CloudWatch vs CloudTrail** | **CloudWatch** monitors performance metrics/alarms; **CloudTrail** audits API calls ("who did what and when"). |
| **EBS vs EFS vs S3** | **EBS** = block storage for 1 EC2; **EFS** = shared Linux NFS across AZs; **S3** = unlimited object storage (11 9s durability). |
| **AWS Budgets vs Cost Explorer** | **Budgets** sends threshold alerts; **Cost Explorer** visualizes historical & forecasted spend. |
| **Shield vs WAF** | **Shield** = DDoS protection (Standard is free); **WAF** = Layer 7 web attack firewall (SQLi/XSS). |

---

## 3. Useful Free Exam Registration Tools

Registering for international exams, visas, or testing portals (IELTS, TOEFL, UPSC, SSC, Pearson VUE, US Visa)? Many portals strictly reject photos over 20KB, 50KB, or 240KB.

- **Compress Image to Exact 20KB / 50KB / 100KB (100% Local Browser Processing):** [https://resize.0ub.com/](https://resize.0ub.com/)
- **Exam Application Photo Resizer (20KB–50KB):** [https://resize.0ub.com/exam-photo-20kb-50kb/](https://resize.0ub.com/exam-photo-20kb-50kb/)
- **2x2 Inch Passport & Visa Photo (600x600 px):** [https://resize.0ub.com/2x2-inch-passport-photo/](https://resize.0ub.com/2x2-inch-passport-photo/)
- **35x45mm Visa Photo Resizer (413x531 px):** [https://resize.0ub.com/35x45mm-photo-resizer/](https://resize.0ub.com/35x45mm-photo-resizer/)

---

*If these free notes helped your exam prep, feel free to star this repository!*
