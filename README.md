# FinSecure GmbH — ISMS Implementation Project

![ISO 27001](https://img.shields.io/badge/ISO%2027001-2022-blue)
![GDPR](https://img.shields.io/badge/GDPR-Compliant-green)
![NIS2](https://img.shields.io/badge/NIS2-Aligned-orange)
![DORA](https://img.shields.io/badge/DORA-2025-red)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📋 Project Overview

This repository contains a **complete Information Security Management System (ISMS)** implementation for **FinSecure GmbH** — a fictional B2B payment processing company based in Frankfurt am Main, Germany.

The project simulates real-world GRC work performed by a **Junior GRC Analyst**, covering the full ISO 27001:2022 implementation lifecycle — from scope definition to incident response.

> **For recruiters:** This project demonstrates hands-on GRC competency across ISO 27001, GDPR, NIS2, and DORA frameworks. Every document mirrors deliverables produced in real financial sector GRC roles.

---

## 🏢 Company Profile — FinSecure GmbH

| Attribute | Detail |
|---|---|
| **Legal Form** | GmbH — Frankfurt am Main, Germany |
| **Business** | B2B Payment Processing Platform for EU SMEs |
| **Employees** | 80 full-time |
| **Revenue** | €12,000,000 annually |
| **Clients** | 500+ EU-based SMEs across DE, FR, NL, BE, AT |
| **Cloud** | AWS Frankfurt (eu-central-1) |
| **NIS2 Status** | Important Entity — Financial Sector |
| **DORA Status** | In scope — Payment Institution |

---

## 📁 Documents Delivered

| ID | Document | Framework | Description |
|---|---|---|---|
| ISMS-001 | Scope Document | ISO 27001 Clause 4.3 | Defines ISMS boundaries, context, and exclusions |
| ISMS-002 | Asset Inventory | ISO 27001 Clause 8.1 | 20 assets with CIA scoring and GDPR relevance |
| ISMS-003 | Risk Register | ISO 27001 Clause 6.1.2 | 18 risks scored by Likelihood × Impact |
| ISMS-004 | Risk Treatment Plan | ISO 27001 Clause 6.1.3 | Treatment decisions with owners and deadlines |
| ISMS-005 | Statement of Applicability | ISO 27001 Clause 6.1.3(d) | All 93 Annex A controls documented |
| ISMS-006 | DPIA | GDPR Article 35 | Impact assessment for Automated Fraud Scoring |
| ISMS-007 | Gap Analysis | ISO 27001 All Clauses | Current state vs. ISO 27001 — 61% maturity |
| ISMS-008 | Incident Response Checklist | Annex A 5.26 / GDPR Art.33 | Live incident INC-2026-001 — credential stuffing |
| Assessment | HR Assessment Report | All frameworks | Full project evaluation for recruiters and HR |

---

## 🎯 Key Metrics

```
📊 18 Risks Identified        →  8 CRITICAL / 10 HIGH
🔐 93 Annex A Controls        →  92 applicable, 1 excluded with justification
📈 ISMS Maturity Score        →  61% current → 80% target Q4 2026
⏱️  72h GDPR Clock Tracked    →  INC-2026-001 notified within deadline
🏆 Overall Project Score      →  90% — Outstanding
```

---

## 🚨 Featured: Live Incident Response — INC-2026-001

**Incident Type:** Credential Stuffing — Unauthorized API Access  
**Detection:** 20.03.2026 — 09:23:47 CET (AWS GuardDuty)  
**Severity:** HIGH — 3 customer accounts potentially compromised  
**GDPR Clock:** 72h deadline → 23.03.2026 09:23:47 CET  
**Authority:** HBDI (Hessischer Beauftragter für Datenschutz)

**Response Phases:**
```
DETECT → CONTAIN → ERADICATE → RECOVER → REPORT → LESSONS LEARNED
```

**Key Actions Taken:**
- 3 affected accounts locked immediately
- Suspicious IPs blocked at AWS WAF level
- MFA enforced on all API endpoints (emergency change)
- HBDI notified within 72h — GDPR Art.33 compliance met
- 3 affected customers notified — GDPR Art.34 compliance met

---

## 🛡️ Frameworks & Standards Applied

| Framework | Application |
|---|---|
| **ISO 27001:2022** | Full ISMS implementation — all 10 clauses |
| **ISO 27002:2022** | Control guidance and implementation details |
| **GDPR / DSGVO** | Art. 5, 6, 32, 33, 34, 35 — full compliance integration |
| **NIS2 Directive** | Important Entity obligations — incident reporting |
| **DORA (2025)** | ICT risk management for payment institution |
| **BSI IT-Grundschutz** | German national standard — SoA mapping included |
| **NIST CSF** | Identify-Protect-Detect-Respond-Recover alignment |

---

## 🔧 Technical Environment

```
Cloud:          AWS eu-central-1 (Frankfurt)
Services:       EC2, RDS, S3, IAM, VPC, GuardDuty, CloudTrail, WAF
Database:       PostgreSQL via AWS RDS
Monitoring:     SIEM, AWS GuardDuty, CloudTrail
Identity:       AWS IAM, Microsoft 365
Ticketing:      Jira (incident management)
```

---

## 👤 Project Author

**Serge Patrick Dima**  
Junior GRC Analyst | International Lawyer | CompTIA Security+  

- 🌐 [Portfolio](https://sergepatrickdim-lgtm.github.io)
- 💼 [LinkedIn](https://www.linkedin.com/in/serge-patrick-dima)
- 📧 sergepatrickdim@gmail.com

**Certifications:**
- CompTIA Security+ (Jan 2026)
- Information Security Risk Management — ISO 27001/27002 · Packt via Coursera (Mar 2026)
- GDPR Certification · Packt via Coursera (Feb 2026)
- IBM Cybersecurity Compliance Framework (Feb 2026)
- Google Cybersecurity Professional Certificate (Dec 2025)

---

## 📌 Skills Demonstrated

```
GRC & Risk Management        ISO 27001 Implementation     GDPR Compliance
Risk Assessment & Scoring    Statement of Applicability   DPIA Execution
Incident Response            Breach Notification (72h)    Gap Analysis
NIS2 & DORA Obligations      BSI IT-Grundschutz           AWS Security
```

---

*FinSecure GmbH is a fictional company created for portfolio demonstration purposes.*  
*All scenarios, incidents, and data are simulated.*

---

**⭐ If this project helped you — feel free to star the repository !**
