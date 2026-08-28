# YuvaIntern Cyber Security Analyst Internship – Week 6 Project
## Enterprise Cybersecurity Audit Plan

![Scope](https://img.shields.io/badge/Scope-Ethical%20%26%20Defensive%20Audit-blue.svg)
![Domain](https://img.shields.io/badge/Domain-Information%20Security%20Audit%20%26%20Governance-navy.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

---

## 📌 Project Overview

This repository contains the **Week 6 Research & Operational Deliverable** for the **YuvaIntern Cyber Security Analyst Internship Program**.

The project delivers a comprehensive, executive-grade **Cybersecurity Audit Plan** for a hypothetical corporate organization, **Apex Corporate Systems**. The audit plan is aligned with authoritative defensive frameworks:
* **NIST SP 800-53A Rev. 5** (*Assessing Security and Privacy Controls*)
* **ISO/IEC 27001:2022** (*Clause 9.2 Internal Audit & Annex A Controls*)
* **NIST Cybersecurity Framework (CSF 2.0)** (*Govern, Identify, Protect, Detect, Respond, Recover*)
* **CIS Controls v8** (*Critical Security Controls*)
* **OWASP Top 10:2021** (*Web Application Security Audit*)

---

## 📁 Repository Structure

```
Cybersecurity-Audit-Plan-Week6/
├── README.md                              # Main project documentation & execution guide
├── build_docx.py                          # Automated python DOCX generator script
├── Week6_Cybersecurity_Audit_Plan.docx    # Primary Word DOCX deliverable for YuvaIntern submission
├── report/
│   ├── Week6_Cybersecurity_Audit_Plan.md  # Full markdown Cybersecurity Audit Plan report
│   └── Week6_Cybersecurity_Audit_Plan.docx# Report folder copy of DOCX deliverable
├── research/
│   └── sources.md                         # Authoritative standards index, URLs, & specifications
└── data/
    └── cybersecurity_audit_plan.csv       # Machine-readable CSV dataset of audit schedule & controls
```

---

## 🔑 Key Features & Deliverables

1. **Comprehensive Audit Plan Report ([Week6_Cybersecurity_Audit_Plan.md](report/Week6_Cybersecurity_Audit_Plan.md))**:
   - Cover Page & Executive Summary
   - Audit Objectives, Scope, & IT Environment Profile (Apex Corporate Systems)
   - NIST SP 800-53A 3-Stage Assessment Methodology (*Examine, Interview, Test*)
   - **13 Detailed Control Domain Audits:**
     - Governance & Security Policies
     - Identity & Access Management (Zero Trust RBAC)
     - Password & MFA Controls (NIST SP 800-63B & FIDO2 MFA)
     - Network Security (Micro-segmentation & TLS)
     - Endpoint Security (EDR Health & 14-day KEV SLA)
     - Web Application Security (OWASP Top 10 Audit)
     - Data Protection & Privacy (AES-256 & Enterprise DLP)
     - Backup & Disaster Recovery (3-2-1 Immutable Backups & RTO <4h)
     - Logging, Monitoring & Incident Response (SIEM 1-year retention & CISA CIRCIA)
     - Vulnerability & Patch Management
     - Cloud Security Review (CIS AWS/Azure Benchmarks)
     - Third-Party / Vendor Risk Management (SOC 2 Audits)
     - Security Awareness & Training
   - Qualitative Audit Risk Scoring Matrix
   - 12-Month Audit Schedule & Frequency Calendar
   - Evidence Collection Plan & Chain-of-Custody WORM Vault
   - Corrective Action Plan (CAP) Remediation Tracking Workflow

2. **Machine-Readable Audit Dataset ([cybersecurity_audit_plan.csv](data/cybersecurity_audit_plan.csv))**:
   - Structured CSV dataset detailing all 13 audit domains with headers: `Audit_Area,Control_Objective,Audit_Activity,Evidence_Required,Responsible_Role,Frequency,Priority,Risk_Level,Expected_Outcome`.

3. **Executive DOCX Submission ([Week6_Cybersecurity_Audit_Plan.docx](Week6_Cybersecurity_Audit_Plan.docx))**:
   - Formatted Word report featuring an executive title card, intern author metadata (**Parameshwaran**), `Page X of Y` footers, Deep Navy (`#1B365D`) headers, styled tables, and ASCII callout boxes.

---

## 🛡️ Ethical Disclaimer

* **Hypothetical Case Study:** The target environment ("Apex Corporate Systems") and all control testing scenarios represent simulated scenario data created for defensive learning and professional evaluation.
* **Zero Active Scanning:** No live scanning, port probing, credential brute-forcing, or target exploitation was conducted against any real-world systems.

---

## 🚀 Submission Instructions

1. **For YuvaIntern Document Submission:**
   - Upload `Week6_Cybersecurity_Audit_Plan.docx` located in the root or `report/` folder.

2. **For GitHub Codebase Submission:**
   - Synchronized with GitHub repository: `https://github.com/cyberparamesh/Cybersecurity-Audit-Plan-Week6.git`.
