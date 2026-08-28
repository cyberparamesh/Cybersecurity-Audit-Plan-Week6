# Enterprise Cybersecurity Audit Plan (Week 6)
**YuvaIntern Cyber Security Analyst Internship Program**

* **Author / Analyst:** Parameshwaran
* **Role:** Cyber Security Analyst
* **Track:** Cyber Security Analyst – Internship Week 6
* **Target Environment:** Apex Corporate Systems (Hypothetical Corporate IT Environment)
* **Scope:** 13-Domain Enterprise Cybersecurity Audit, Control Verification, Risk Scoring, & Remediation Tracking
* **Framework Alignment:** NIST CSF 2.0, NIST SP 800-53 Rev. 5, NIST SP 800-53A Rev. 5, ISO/IEC 27001:2022 (Clause 9.2), CIS Controls v8, OWASP Top 10:2021
* **Classification:** Ethical & Defensive Cybersecurity Audit Plan (Hypothetical Case Study)
* **Date:** August 2026

---

## 1. Cover Page

```
========================================================================================
                         ENTERPRISE CYBERSECURITY AUDIT PLAN
========================================================================================
                          YuvaIntern Cyber Security Analyst Track
                                  Week 6 Project Deliverable

Author:           Parameshwaran
Role:             Cyber Security Analyst
Organization:     Apex Corporate Systems (Hypothetical IT Environment Profile)
Audit Type:       Internal Information Security Management System (ISMS) Audit Plan
Classification:   Confidential - Internal Audit Documentation
Date:             August 2026
Aligned Frameworks: NIST CSF 2.0 | NIST SP 800-53A Rev. 5 | ISO/IEC 27001:2022 | CIS Controls v8
========================================================================================
```

---

## 2. Executive Summary

Information security audits serve as the primary mechanism for verifying that enterprise cybersecurity controls are implemented correctly, operating as intended, and achieving organizational risk management objectives. This document details a comprehensive, risk-based **Cybersecurity Audit Plan** for a hypothetical enterprise organization, **Apex Corporate Systems**.

Aligned with **NIST SP 800-53A Rev. 5** (*Assessing Security and Privacy Controls*), **ISO/IEC 27001:2022 (Clause 9.2 Internal Audit)*, **NIST Cybersecurity Framework (CSF 2.0)**, and **CIS Controls v8**, the audit plan evaluates 13 operational security domains across on-premises Active Directory networks, cloud infrastructure (AWS/Azure), endpoints, web applications, and third-party SaaS integrations.

The plan establishes standardized control testing procedures (*Examine, Interview, Test*), an evidence collection framework, a qualitative audit risk scoring matrix, a 12-month audit frequency schedule, and a structured remediation tracking workflow to ensure identified control deficiencies are systematically resolved.

---

## 3. Audit Objectives

1. **Verify Control Operational Effectiveness:** Evaluate whether enterprise security safeguards comply with internal security policies and standards (NIST SP 800-53 / CIS Controls).
2. **Identify Technical & Procedural Gaps:** Detect unpatched vulnerabilities, misconfigured cloud storage, over-privileged accounts, and logging blind spots prior to adversary exploitation.
3. **Ensure Regulatory Compliance:** Verify compliance with data protection mandates (GDPR, CCPA, HIPAA) and industry requirements (PCI DSS v4.0, CISA CIRCIA reporting).
4. **Validate Incident Readiness:** Confirm that immutable backups, EDR agents, SIEM correlation rules, and Incident Response Playbooks operate within target SLAs.
5. **Drive Continuous Improvement:** Provide actionable audit findings and remediation tracking metrics to elevate the organization's ISO 27001 ISMS maturity.

---

## 4. Audit Scope

The audit scope covers all information technology systems, physical facilities, cloud workloads, and operational procedures managed by Apex Corporate Systems:

```
+------------------------------------------------------------------------------------+
|                                AUDIT SCOPE BOUNDARIES                              |
+------------------------------------------------------------------------------------+
| INCLUDED IN AUDIT SCOPE:                           EXCLUDED FROM SCOPE:            |
| • Corporate Active Directory & Entra ID IAM         | • Live Production Exploitation |
| • Cloud Workloads (AWS S3, EC2, Azure VMs)          | • Denial-of-Service Testing    |
| • Public Web Applications & REST API Endpoints       | • Physical Destruction Testing |
| • Enterprise Endpoints (Workstations, Laptops)      | • Third-Party Vendor Data Center|
| • Network Infrastructure (Firewalls, VPNs, Switches)|   Physical Inspections         |
| • Security Operations Center (SIEM, EDR, Backups)   |                                |
+------------------------------------------------------------------------------------+
```

---

## 5. Organization/IT Environment Overview

### 5.1 Target Environment Profile
**Apex Corporate Systems** is a hypothetical enterprise providing financial software and data services to corporate clients.
* **Workforce:** 950 employees operating across headquarters, regional data centers, and remote/hybrid work setups.
* **Infrastructure Baseline:** On-premises Active Directory Domain Controllers (`AD-DC-01`), internal MSSQL databases (`SQL-DB-01`), perimeter SSL VPN gateways (`VPN-GW-01`), AWS public cloud storage (`AWS-S3-FINANCE-01`), and customer web applications (`APP-WEB-02`).

### 5.2 Hypothetical Statement
All assets, IP ranges, configuration files, and audit scenarios referenced in this document are entirely hypothetical constructs created for defensive cybersecurity planning. No active scanning or penetration testing was conducted against live environments.

---

## 6. Audit Assumptions and Limitations

1. **Assumptions:** Audit teams are granted read-only access to system configurations, log repositories, GPO exports, and architecture documentation; system owners cooperate fully during technical interviews.
2. **Limitations:** Audit activities are non-destructive and rely on point-in-time evidence sampling; full technical verification of third-party SaaS vendor internal code is limited to SOC 2 Type II audit report reviews.

---

## 7. Audit Methodology

The audit methodology combines the testing rigor of **NIST SP 800-53A Rev. 5** with the management governance of **ISO/IEC 27001:2022**:

```
+------------------------------------------------------------------------------------+
|                     NIST SP 800-53A ASSESSMENT METHODOLOGY                         |
+------------------------------------------------------------------------------------+
| 1. EXAMINE (Documentation)  -->  2. INTERVIEW (Personnel)  -->  3. TEST (Technical)  |
| Review policies, GPO exports,    Question system owners,       Execute read-only   |
| architecture diagrams, logs.     SOC analysts, admins.         config checks & scripts|
+------------------------------------------------------------------------------------+
```

1. **Examine (Document Review):** Analyze security policies, system configuration exports, network topology maps, firewall rulebases, and prior audit reports.
2. **Interview (Personnel Inquiry):** Conduct structured interviews with system administrators, SOC leads, application developers, and compliance officers to verify operational procedures.
3. **Test (Technical Verification):** Execute read-only compliance audit scripts, inspect EDR/SIEM dashboards, query cloud CSPM benchmarks, and sample user access control lists.

---

## 8. Governance and Security Policies Review

* **Control Objective:** Ensure security policies are reviewed annually, aligned with NIST CSF 2.0, and formally approved by executive leadership (NIST SP 800-53 PL-1 / ISO 27001 A.5.1).
* **Audit Activity:** Examine corporate security policy documentation, CISO sign-off logs, and policy exception registers.
* **Evidence Required:** Approved policy PDF files, CISO approval meeting minutes, Exception log tickets.
* **Expected Outcome:** 100% Policy currency, formal CISO sign-off, and active exception tracking.

---

## 9. Identity and Access Management Audit

* **Control Objective:** Enforce Zero Trust Role-Based Access Control (RBAC), Least Privilege, and quarterly access recertifications (NIST SP 800-53 AC-2/AC-6, CIS Control 6).
* **Audit Activity:** Sample 50 Active Directory and Entra ID user accounts across departments; compare assigned access rights against HR job role matrices; inspect Domain Admin group membership.
* **Evidence Required:** Active Directory user export, HR job role matrix, quarterly access review sign-off sheets.
* **Expected Outcome:** Zero unauthorized privilege escalation, removal of dormant accounts (>90 days inactive), and strict Domain Admin group limitation (<5 accounts).

---

## 10. Password and MFA Controls

* **Control Objective:** Enforce NIST SP 800-63B standards (15-character minimum passphrase length, ban forced 90-day rotations) and 100% FIDO2 phishing-resistant MFA (CISA CPG 2.H).
* **Audit Activity:** Inspect Group Policy Object (GPO) password settings; review Entra ID Conditional Access policies; verify hardware security key deployment logs.
* **Evidence Required:** GPO export report (`gpresult`), Entra ID Conditional Access JSON configuration, MFA enrollment telemetry.
* **Expected Outcome:** 100% Enforcement of 15-character passphrases and FIDO2 MFA for all workforce members with zero SMS/OTP fallback.

---

## 11. Network Security Audit

* **Control Objective:** Validate network micro-segmentation, perimeter firewall rule efficiency, and secure TLS configurations (NIST SP 800-53 SC-7, CIS Control 12).
* **Audit Activity:** Review edge firewall rulebase exports; inspect DMZ isolation rules; perform SSL/TLS cipher suite audits on public-facing gateways (`VPN-GW-01`).
* **Evidence Required:** Firewall configuration files, network topology diagrams, SSL Labs / TLS scan reports.
* **Expected Outcome:** Disablement of legacy SSLv3/TLS 1.0/1.1, elimination of "Any/Any" allow rules, and verified database subnet isolation.

---

## 12. Endpoint Security Audit

* **Control Objective:** Ensure 100% EDR/XDR agent deployment in blocking mode and enforce 14-day patch SLAs for CISA Known Exploited Vulnerabilities (NIST SP 800-53 SI-2/SI-4, CISA CPG 2.A).
* **Audit Activity:** Query EDR management console for host health status; cross-reference WSUS/patch management reports against CISA KEV catalog entries.
* **Evidence Required:** EDR agent health export dashboard, WSUS patch compliance report, EDR blocking event logs.
* **Expected Outcome:** 100% EDR agent health and 0 unpatched CISA KEV vulnerabilities older than 14 days.

---

## 13. Application and Web Security Review

* **Control Objective:** Verify public web applications and APIs are protected against OWASP Top 10 vulnerabilities (NIST SP 800-53 SA-11, OWASP A01-A10).
* **Audit Activity:** Review DAST/SAST vulnerability scan reports for `APP-WEB-02` and `APP-API-01`; inspect Web Application Firewall (WAF) rule sets and SQL parameterization code.
* **Evidence Required:** SAST/DAST assessment reports, WAF policy export files, source code snippet audits.
* **Expected Outcome:** Zero Critical/High OWASP vulnerabilities (SQLi, BOLA) in production web endpoints.

---

## 14. Data Protection and Privacy Controls

* **Control Objective:** Mandate AES-256 bit encryption for data at rest and in transit; enforce enterprise Data Loss Prevention (DLP) agent policies (NIST SP 800-53 SC-13/SC-28, CIS Control 3).
* **Audit Activity:** Inspect BitLocker/LUKS status on workstations and file servers (`FILE-SRV-02`); review DLP block logs for unauthorized PII/PHI transfers.
* **Evidence Required:** BitLocker compliance report, file server disk encryption status, DLP policy block logs.
* **Expected Outcome:** 100% Full-disk encryption and active DLP agent blocking on outbound sensitive file transfers.

---

## 15. Backup and Disaster Recovery Review

* **Control Objective:** Ensure immutable, air-gapped backups following the 3-2-1 backup strategy with verified Recovery Time Objectives (RTO < 4h) (NIST SP 800-53 CP-9, CIS Control 11).
* **Audit Activity:** Inspect immutable backup storage repository configurations; examine semi-annual disaster recovery tabletop drill restoration reports.
* **Evidence Required:** Backup repository configuration logs, SHA-256 backup hash logs, DR restoration test report.
* **Expected Outcome:** 100% Immutable backup integrity and verified data restoration within 4-hour RTO SLA.

---

## 16. Logging, Monitoring and Incident Response

* **Control Objective:** Validate centralized SIEM log aggregation, 1-year log retention (WORM storage), and 24/7 SOC incident response readiness (NIST SP 800-53 AU-2/AU-6, CISA CIRCIA).
* **Audit Activity:** Query SIEM log ingestion status across domain controllers, firewalls, and cloud accounts; review Incident Response Plan (IRP) tabletop exercise results.
* **Evidence Required:** SIEM log ingestion status dashboard, WORM storage audit log, IRP tabletop exercise minutes.
* **Expected Outcome:** 100% Critical log ingestion, 1-year retention compliance, and verified CISA CIRCIA 72-hour reporting escalation pathways.

---

## 17. Vulnerability and Patch Management

* **Control Objective:** Enforce continuous vulnerability scanning and strict risk-based remediation SLAs (NIST SP 800-53 RA-5, CIS Control 7).
* **Audit Activity:** Review monthly Tenable/Qualys vulnerability scan exports; audit Jira remediation tickets against SLA deadlines.
* **Evidence Required:** Vulnerability scan reports, Jira SLA tracking metrics, executive vulnerability status reports.
* **Expected Outcome:** 100% Critical vulnerability remediation within 14-day SLA and High vulnerabilities within 30-day SLA.

---

## 18. Cloud Security Review

* **Control Objective:** Verify public cloud configurations against CIS AWS/Azure Foundations Benchmarks and enforce S3 Block Public Access (NIST SP 800-53 AC-3, CIS Control 4).
* **Audit Activity:** Run Cloud Security Posture Management (CSPM) compliance audit scans on AWS accounts; audit S3 storage bucket ACLs (`AWS-S3-FINANCE-01`).
* **Evidence Required:** CSPM assessment report, AWS S3 bucket permission JSON exports, CloudTrail audit logs.
* **Expected Outcome:** Zero publicly accessible S3 storage buckets and 100% compliance with CIS Cloud Foundations Benchmarks.

---

## 19. Third-Party/Vendor Security

* **Control Objective:** Audit third-party vendor SOC 2 Type II reports, vendor risk assessments, and SaaS OAuth integration permissions (NIST SP 800-53 SR-3 / ISO 27001 A.15).
* **Audit Activity:** Review Third-Party Risk Management (TPRM) assessment files; audit Microsoft 365 / Google Workspace third-party OAuth app authorizations.
* **Evidence Required:** Vendor SOC 2 Type II audit reports, TPRM risk scoring sheets, OAuth app permission inventory.
* **Expected Outcome:** 100% Vendor SOC 2 verification and revocation of over-privileged or unused SaaS OAuth integrations.

---

## 20. Security Awareness and Training

* **Control Objective:** Verify employee security awareness completion, simulated phishing performance, and role-based training records (NIST SP 800-53 AT-2/AT-3, CISA "Secure Our World").
* **Audit Activity:** Examine LMS training completion reports; review monthly simulated phishing campaign metrics.
* **Evidence Required:** LMS completion logs, simulated phishing click/report telemetry, specialized developer training certificates.
* **Expected Outcome:** Phishing click-through rate <5%, phishing reporting rate >75%, and 95%+ training completion.

---

## 21. Compliance/Regulatory Considerations

The audit plan verifies compliance against applicable regulatory frameworks:
* **CISA CIRCIA:** Mandatory 72-hour reporting for covered cyber incidents and 24-hour reporting for ransom payments.
* **GDPR / CCPA:** Technical and organizational data protection controls (Articles 32 & 33).
* **PCI DSS v4.0:** Protection of cardholder data environments, quarterly vulnerability scans, and penetration testing controls.

---

## 22. Audit Risk Assessment & Priority Matrix

Audit findings and control deficiencies are evaluated using a qualitative **Audit Risk Matrix**:

```
                       QUALITATIVE AUDIT RISK MATRIX
+-------------------------------------------------------------------+
| LIKELIHOOD  |                 IMPACT RATING                       |
|             | Low           | Medium        | High      | Critical|
+-------------+---------------+---------------+-----------+---------+
| High        | Medium Risk   | High Risk     | Critical  | Critical|
| Medium      | Low Risk      | Medium Risk   | High Risk | Critical|
| Low         | Low Risk      | Low Risk      | Medium    | High    |
+-------------------------------------------------------------------+
```

### Risk Prioritization Criteria:
* **Critical Risk (SEV-1):** Unpatched CISA KEV flaws, public data exposure, or missing backups. Requires **14-day remediation SLA**.
* **High Risk (SEV-2):** Outdated EDR, weak Kerberos encryption, or unencrypted PII at rest. Requires **30-day remediation SLA**.
* **Medium Risk (SEV-3):** Missing DMARC `p=reject` or legacy TLS 1.0/1.1 enabled. Requires **60-day remediation SLA**.

---

## 23. Audit Schedule and Frequency

The 12-month internal audit program is structured across four quarterly cycles:

| Audit Domain | Q1 (Jan-Mar) | Q2 (Apr-Jun) | Q3 (Jul-Sep) | Q4 (Oct-Dec) | Responsible Lead |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Governance & Policies** | — | **Full Audit** | — | — | Lead Auditor |
| **Identity & IAM** | **Audit** | **Audit** | **Audit** | **Audit** | IAM Lead |
| **Password & MFA** | **Audit** | — | **Audit** | — | Security Analyst |
| **Network Security** | — | **Audit** | — | **Audit** | Network Engineer |
| **Endpoint & Patching** | **Monthly** | **Monthly** | **Monthly** | **Monthly** | Endpoint Lead |
| **Web Applications** | — | **Audit** | — | **Audit** | AppSec Engineer |
| **Data Protection** | — | **Audit** | — | **Audit** | Privacy Officer |
| **Backup & Disaster Recovery**| **Audit** | **Audit** | **Audit** | **Audit** | Infrastructure Lead |
| **SIEM & Logging** | **Audit** | **Audit** | **Audit** | **Audit** | SOC Manager |
| **Cloud Security (CSPM)** | **Audit** | **Audit** | **Audit** | **Audit** | Cloud Security Lead |
| **Third-Party Risk** | — | — | **Full Audit** | — | Vendor Risk Lead |
| **Security Awareness** | — | **Audit** | — | **Audit** | Awareness Coordinator|

---

## 24. Roles and Responsibilities

| Role | Primary Audit Responsibilities | Key Deliverables |
| :--- | :--- | :--- |
| **Lead Auditor** | Manages audit schedule, coordinates domain leads, compiles final Audit Report. | Audit Plan, Master Audit Report, Executive Briefing. |
| **Technical Audit Specialist**| Executes read-only config checks, queries SIEM/EDR consoles, audits GPOs. | Technical evidence logs, script outputs, gap findings. |
| **Domain System Owners** | Provides system documentation, attends interviews, facilitates evidence access.| Architecture diagrams, config exports, sign-off forms. |
| **CISO & Executive Committee**| Reviews audit findings, authorizes remediation budgets, enforces SLA compliance.| Approved Audit Report, Remediation Budget Authorization.|

---

## 25. Evidence Collection Plan & Chain-of-Custody

To ensure evidence integrity and audit repeatability:
1. **Read-Only Collection:** All technical evidence (GPO exports, firewall configs, SIEM logs) must be gathered using read-only service accounts.
2. **Cryptographic Hashing:** Immediately generate SHA-256 checksum hashes for all exported configuration files and log outputs upon collection.
3. **Audit Evidence Repository:** Store evidence in an encrypted, access-restricted WORM folder (`D:\Audit_Evidence_Vault\`) accessible strictly to authorized audit personnel.

---

## 26. Audit Findings, Reporting Process & Remediation Tracking

```
+------------------------------------------------------------------------------------+
|                         REMEDIATION TRACKING WORKFLOW                              |
+------------------------------------------------------------------------------------+
| AUDIT FINDING IDENTIFIED  -->  CORRECTIVE ACTION PLAN (CAP) --> REMEDIATION SLA    |
| (Logged in Jira Audit)         (Assigned to System Owner)       (14d / 30d / 60d)  |
|                                                                         |          |
| RE-AUDIT & FORMAL CLOSURE <--  VERIFICATION & RE-TESTING   <------------+          |
| (Signed off by Lead Auditor)    (Technical Audit Lead)                             |
+------------------------------------------------------------------------------------+
```

1. **Finding Logging:** Every audit finding is logged as a ticket in the Jira Security Audit project with an assigned Risk Rating (Critical/High/Medium).
2. **Corrective Action Plan (CAP):** The system owner must submit a CAP detailing remediation steps within 5 business days of finding publication.
3. **Re-Testing & Closure:** Upon notification of remediation completion, the technical audit team re-tests the control; findings are closed only upon verified evidence sign-off.

---

## 27. Final Conclusion & References

### Conclusion
The **Enterprise Cybersecurity Audit Plan** provides **Apex Corporate Systems** with a rigorous, repeatable, and risk-aligned framework for evaluating control effectiveness across 13 security domains. By combining the assessment procedures of **NIST SP 800-53A Rev. 5** with the governance framework of **ISO/IEC 27001:2022**, the organization ensures systematic identification of technical gaps, strict remediation SLA compliance, and continuous cybersecurity posture improvement.

---

### References

1. **National Institute of Standards and Technology (NIST).** (2022). *Assessing Security and Privacy Controls in Information Systems and Organizations*. NIST Special Publication 800-53A Revision 5. U.S. Department of Commerce. [https://csrc.nist.gov/publications/detail/sp/800-53a/rev-5/final](https://csrc.nist.gov/publications/detail/sp/800-53a/rev-5/final)
2. **International Organization for Standardization (ISO).** (2022). *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. ISO/IEC 27001:2022. [https://www.iso.org/standard/27001](https://www.iso.org/standard/27001)
3. **National Institute of Standards and Technology (NIST).** (2024). *NIST Cybersecurity Framework (CSF) 2.0*. Special Publication 800-53 Rev. 5. [https://www.nist.gov/cyberframework](https://www.nist.gov/cyberframework)
4. **Center for Internet Security (CIS).** (2021). *CIS Controls v8: Critical Security Controls for Effective Cyber Defense*. [https://www.cisecurity.org/controls/v8](https://www.cisecurity.org/controls/v8)
5. **OWASP Foundation.** (2021). *OWASP Top 10:2021 - The Ten Most Critical Web Application Security Risks*. [https://owasp.org/Top10/](https://owasp.org/Top10/)
6. **National Institute of Standards and Technology (NIST).** (2024). *Digital Identity Guidelines: Authentication and Lifecycle Management*. NIST Special Publication 800-63B. [https://pages.nist.gov/800-63-3/sp800-63b.html](https://pages.nist.gov/800-63-3/sp800-63b.html)
