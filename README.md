# GRC Lab: Windows 11 STIG Compliance Assessment

![SCAP Compliance Checker](https://img.shields.io/badge/SCAP%20Compliance%20Checker-v5.14.1-blue)
![DISA STIG](https://img.shields.io/badge/DISA%20STIG-v2r9-green)
![Compliance Score](https://img.shields.io/badge/Compliance%20Score-29.4%25-red)
![Author](https://img.shields.io/badge/Author-Jacob%20Romero-lightgrey)

**Author:** Jacob Romero  
**Date:** July 2026  
**Tools:** SCAP Compliance Checker (SCC) v5.14.1, SimpleRisk, Microsoft Excel  
**Framework:** DISA STIG v2r9 for Windows 11

---

## Overview

This hands-on GRC lab evaluates a Windows 11 workstation against the official **DISA STIG (Security Technical Implementation Guide)** benchmark. The objective was to practice the full risk management lifecycle: scanning, identifying vulnerabilities, prioritizing risks, and proposing a remediation roadmap.

## Key Findings

- **Compliance Score:** 29.4%
- **Total Failures:** 167 out of 262 controls
- **Critical Risks Identified:** 13 (CAT I)
- **Prioritized Risks:** 8 high-impact controls selected for remediation

## Top 3 Critical Vulnerabilities

1. **BitLocker Disabled (V-253259):** Data at rest is unencrypted.
2. **Weak Password Policy (V-253303 & V-253298):** No minimum length or account lockout.
3. **Auditing Disabled (V-253306):** No visibility into credential validation failures.

## Deliverables

- [Full Technical Report](GRC_Windows_STIG_Report.md) (Markdown)
- Risk Matrix & Qualitative Analysis
- Phased Remediation Roadmap (Crisis, Short-Term, Strategic)

## Repository Structure

- `GRC_Windows_STIG_Report.md` - Complete compliance and risk assessment report.
- `assets/` - Screenshots and supporting images.
- `GRC_Risk_Register.xlsx` - Excel table with the prioritized risks.

## Lessons Learned

Security assessments are not just about running scanners. The real value lies in translating technical findings into business risks. This project reinforced the importance of the **CIA Triad** and the **NIST Cybersecurity Framework** for prioritizing remediation efforts.

---

**Connect with me on [LinkedIn](https://www.linkedin.com/in/jacob-h-romero/)**
