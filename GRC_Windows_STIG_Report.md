# <center> GRC Lab - Compliance and Risk Management Evaluation

___
### Work station: Windows 11 vs DISA - STIG 


**Author:** Jacob Romero<br>
**Date:** 2026-07-14<br>
**Tools:** SCAP Compliance Checker (SCC) v5.14.1, SimpleRisk, Microsoft Excel, Markdown<br>
**Framework:** DISA STIG v2r9 for  Windows 11

___

### Executive Summary.
<br>
A hardening evaluation was performed on a Windows 11 work station, using the official U.S. Department of Defense STIG 
Benchmark (Security Technical Implementation Guide). The scan, performed with the official SCAP Compliance Checker 
(SCC),revealed a general compliance of 29.4%, identifying 167 configuration failures.

Out of those 167, 8 high and critical risks were prioritized (CAT I and CAT II). The analysis determined the system 
shows  serious data encryption (BitLocker), authentication policies (passwords and lockout), and security monitoring
(auditing) vulnerabilities, exposing the organization to credential harvesting, brute force attack and information 
breach.

<br>


### Scope and Methodology.
<br>

- **Target Asses:** Lenovo 81UH Laptop (Hostname: JACOBR).<br>
    - **OS:** Microsoft Windows 11 Home Single Language (Version 25H2).<br>
    - **Hardware:** Intel i7-9750H, 16GB RAM, 2.73TB Storage.<br>
    - **Network Context:** Local workstation (Home/Office network)
- **Evaluation Boundry:** this assessment covers the **Local operating system hardening** only. It does not cover 
network perimeter security, physical security controls, or third party application specific STIGs (e.g, Chrome, Office, 
SQL).

#### 2. Framework & Benchmark
- **Standard:** DISA STIG (Security Technical Implementation Guide) for Microsoft Windows 11.
- **Specific Benchmark:** "Microsoft_Windows_11_STIG" (Version 002.008.017).
- **Profile Selected:** "MAC-1_Classified (High Confidentiality / High Integrity environment).
- **Source:** The benchmark is derived from NIST SP 800-53 (Security and Privacy Controls for Federal Information Systems).

#### 3. Assessment Tools
- **Scanner:** SCAP Compliance Checker (SCC) v5.14.1 (Official DISA/NIWC tool).
  - **Configuration:** Local scan (without network authentication), run with administrative privileges.
  - **Result:** Raw technical output (262 rules evaluated: 70 PASS, 167 FAIL, 11 Manual, 1 Error).
- **Risk Register:** SimpleRisk (Open Source GRC platform) used for qualitative risk aggregation.

#### 4. Constraints & Exclusions
- **OS Limitation:** The system runs **Windows 11 Home**, which lacks native support for Group Policy Objects (GPO) via "gpedit.msc". This limits the application of some recommended configurations.
- **Manual Questions:** The SCC scan flagged **11 Manual Questions** (related to written policies and procedures). These were marked as "Not Answered" / out of scope for this technical hardening assessment, as they require organizational-level administrative controls rather than system configuration.
- **Error Handling:** Control "V-253280" (.p12 certificate removal) resulted in a scanning error ("unicode surrogates") and was excluded from the final risk selection.

#### 5. Risk Analysis Methodology (Selection & Prioritization)
To translate the 167 technical failures into actionable business risks, a **Qualitative Risk Assessment** was performed based on the **CIA Triad** (Confidentiality, Integrity, Availability) and the **NIST Cybersecurity Framework (CSF)** core functions.

**Selection Criteria for the Top 8 Findings:**
1. **Severity:** Prioritized all CAT I (High) findings.
2. **Coverage:** Selected findings across different security domains (Encryption, Authentication, Auditing, Network Protocols, Remote Access) to demonstrate a holistic view of the attack surface.
3. **Exploitability:** Favored findings with "High" or "Very High" exploit probability that align with common MITRE ATT&CK techniques (e.g., T1110 - Brute Force, T1003 - Credential Dumping).

**Risk Calculation (Qualitative Matrix):**
- **Risk Score = Business Impact × Exploit Probability**.
- The matrix assigns a criticality level (Critical, High, Medium) based on the combination of the potential damage to the organization and the likelihood of a successful threat actor exploitation.
- **Example:** A CAT I finding (Data at rest unencrypted) with "Very High" probability of physical theft was rated as **Critical**, requiring immediate remediation (Sprint 1).

#### 6. Outcome
This methodology provided a filtered, risk-prioritized backlog of 8 high-impact controls, reducing the complexity of the raw scan (167 failures) to a manageable strategic remediation roadmap.
<br>


### Risk Analysis.
<br>

| ID STIG  | Control Name                          | Severity        | Current State | Business Impact                                                 | Exploit Probability | Mitigation Response                                                      |
|----------|---------------------------------------|-----------------|---------------|-----------------------------------------------------------------|---------------------|--------------------------------------------------------------------------|
| V-253259 | BitLocker Disks Encryption            | CAT I (High)    | Fail          | Critical. Mass data breach if device gets stolen or lost        | High                | Activate TPM BitLocker and 6 digit PIN                                   |
| V-253370 | Credential Guard                      | CAT I (High)    | Fail          | High. Admin credential exposure thru in-memory malware          | Medium              | Virtualization-Based Security (VBS) and Credential Guard in  BIOS/GPEdit |
| V-253462 | LAN Manager Authentication            | CAT I (High)    | Fail          | High. Man-In-The-Middle attacks (NTML Relay)                    | Medium              | Set "LAN Manager" Authentication level to NTMv2 only                     |
| V-253382 | Remote Assistance                     | CAT I (High)    | Fail          | High. Social Engineering attacks exposure (ATO)                 | Medium              | Disable solicited remote assistance via policy                           |
| V-253303 | Minimum Password Length               | CAT II (Medium) | Fail          | Critical. Brute force attack and Hash cracking                  | Very High           | Set minimum length to 14 characters                                      |
| V-253298 | Account lockout due to Failed Attempts | CAT II (Medium) | Fail          | High. Unrestricted automated dictionary and brute-force attacks | Very High           | Set Failed attempts to 3                                                 |
| V-253306 | Credential Validation Audit           | CAT II (Medium) | Fail          | High. Stealth attacks                                           | High                | Enable "Credential Validation Failure" audit                             |
| V-253414 | PowerShell Scripts Record             | CAT II (Medium) | Fail          | High. File-less and Code Injection attacks                      | Medium              | Enable "PowerShell Script Block Logging"                                 |

<br>


### Risk Rating Matrix (Qualitative)

To translate technical findings into actionable business priorities, a **Qualitative Risk Assessment** was performed. This methodology aligns with **ISO 31000** and **NIST SP 800-30** guidelines, using a combination of **Impact** (damage potential) and **Likelihood** (exploit probability) to assign a final risk level.

#### 1. Impact Definitions (Consequence)
| Level | Description | Business Consequence Example |
| :--- | :--- | :--- |
| **Critical** | Total loss of confidentiality, integrity, or availability affecting core operations. | Data breach leading to regulatory fines (> $1M), complete system outage. |
| **High** | Significant degradation of security controls; major reputational damage. | Credential theft leading to lateral movement within the network. |
| **Medium** | Limited impact; requires specific conditions to exploit. | Minor policy violations without immediate data exposure. |
| **Low** | Minimal impact; informational or non-critical misconfiguration. | Privacy concerns without direct financial loss. |

#### 2. Likelihood Definitions (Exploit Probability)
| Level | Description | Frequency |
| :--- | :--- | :--- |
| **Very High** | Exploitation is almost certain or already occurring. | Daily to weekly |
| **High** | Exploitation is highly probable due to common attack patterns. | Monthly |
| **Medium** | Possible but requires specific conditions or advanced skills. | Yearly |
| **Low** | Unlikely due to mitigating factors or rarity of the attack. | > 1 year |

#### 3. Risk Matrix (Heat Map)
The combination of Impact and Likelihood determines the final risk rating, as shown below:

| Impact \ Likelihood | Very High | High | Medium | Low |
| :--- | :--- | :--- | :--- | :--- |
| **Critical** | **CRITICAL** | **CRITICAL** | **HIGH** | **HIGH** |
| **High** | **HIGH** | **HIGH** | **MEDIUM** | **MEDIUM** |
| **Medium** | **MEDIUM** | **MEDIUM** | **LOW** | **LOW** |
| **Low** | **LOW** | **LOW** | **LOW** | **LOW** |

#### 4. Risk Classification of Top 8 Findings
Applying the above matrix to each identified control failure:

| ID STIG | Impact | Likelihood | Risk Level |
| :--- | :--- | :--- | :--- |
| V-253259 (BitLocker) | Critical | High | **CRITICAL** |
| V-253303 (Password Length) | Critical | Very High | **CRITICAL** |
| V-253298 (Account Lockout) | High | Very High | **HIGH** |
| V-253370 (Credential Guard) | High | Medium | **MEDIUM** |
| V-253462 (NTLM) | High | Medium | **MEDIUM** |
| V-253382 (Remote Assistance) | High | Medium | **MEDIUM** |
| V-253306 (Auditing) | High | High | **HIGH** |
| V-253414 (PowerShell Logging) | High | Medium | **MEDIUM** |

**Priority Order for Remediation:**
1. **CRITICAL:** V-253259 & V-253303 → Immediate action required (Sprint 1).
2. **HIGH:** V-253298 & V-253306 → Short-term hardening (Sprint 2).
3. **MEDIUM:** V-253370, V-253462, V-253382, V-253414 → Strategic planning (Sprint 3+).

This matrix ensures that resources are allocated efficiently, focusing on vulnerabilities that pose the greatest threat to the organization's assets.

### Remediation Roadmap (Action Plan)

Based on the Risk Rating Matrix and the exploitability analysis, a phased remediation approach is proposed to systematically reduce the organization's attack surface. This roadmap prioritizes actions that eliminate the highest business impact vulnerabilities first.

#### Phase 1: Immediate Actions (0 - 3 Days) - *Crisis Mitigation*
*Objective: Stop active threats and close the most critical entry points.*
- **V-253298 (Account Lockout):** Configure the system to lock accounts after "3" invalid login attempts. This immediately neutralizes brute-force and dictionary attacks against local user accounts.
- **V-253303 (Password Policy):** Set the minimum password length to "14" characters and enable complexity requirements. This strengthens the credential base against offline cracking attempts (e.g., hashcat).
- **V-253382 (Remote Assistance):** Disable solicited remote assistance via registry. This removes a common social engineering attack vector.
- **Success Metric:** *Reduce critical authentication-based findings (CAT I) by 30%.*

#### Phase 2: Short-Term Hardening (1 - 2 Weeks) - *Defense in Depth*
*Objective: Implement foundational security controls for visibility and data protection.*
- **V-253259 (BitLocker):** Activate full-disk encryption using TPM + PIN (minimum 6 digits). **Pre-requisite:** Full system backup to prevent data loss during the encryption process.
- **V-253306 & V-253414 (Auditing):** Enable "Credential Validation" failures and "PowerShell Script Block Logging". This closes the "blind spot" in the system, ensuring failed login attempts and malicious command-line activity are recorded and retained for forensic analysis.
- **V-253462 (NTLM):** Restrict the LAN Manager authentication level to "NTLMv2" only, refusing LM and NTLM. This prevents NTLM Relay and Man-in-The-Middle (MITM) attacks.
- **Success Metric:** *Achieve 90% coverage of critical security event logging categories.*

#### Phase 3: Strategic Enhancement (1 - 3 Months) - *Architectural Resilience*
*Objective: Leverage hardware-based security features to prevent credential theft and kernel-level attacks.*
- **V-253370 (Credential Guard):** Requires BIOS/UEFI configuration and a hardware upgrade or migration to **Windows 11 Pro/Enterprise** to support Group Policy Objects (GPO) and Virtualization-Based Security (VBS). Implementing this will isolate LSASS and prevent credential dumping (MITRE T1003).
- **V-253369 (Secure Boot & VBS):** Enable Secure Boot and virtualization-based protection of code integrity. This provides a root-of-trust from the boot process and prevents kernel-mode rootkits.
- **OS Upgrade:** Migrate the workstation from Windows 11 Home to a business-grade edition to allow centralized security policy enforcement via GPOs.
- **Success Metric:** *Achieve overall STIG compliance score above 80% (Green/Yellow status).*

---

### Conclusion & Key Takeaways

This GRC Laboratory successfully demonstrates the practical application of the **Risk Management Framework (RMF)** on a technical asset. By utilizing the **SCAP Compliance Checker (SCC)**, we transitioned from a state of *unknown security posture* to a *data-driven, quantifiable risk baseline*.

The assessment of the Windows 11 workstation against the **DISA STIG v2r9** standard revealed a concerning baseline compliance of **29.4%**. The 167 identified failures confirm that operating systems configured out-of-the-box ("default installs") are inherently insecure and require mandatory hardening to operate in enterprise or government environments.

**The GRC Mindset (Critical Takeaway):**
The true value of a GRC analyst is not merely running a scanner and exporting a report. The core competency lies in **risk translation**—converting raw technical outputs (e.g., "Registry Key Missing" or "Service Enabled") into **business language** (e.g., "High probability of credential theft leading to financial loss and reputational damage").

By applying a qualitative risk matrix (Impact × Probability) based on the **CIA Triad** and mapping findings to **MITRE ATT&CK** techniques, we prioritized a strategic backlog of 8 critical controls. This exercise reinforces the continuous cybersecurity lifecycle:

1. **Identify** (Scan & Inventory).
2. **Protect** (Harden & Remediate).
3. **Detect** (Enable Auditing & Logging).
4. **Respond** (Incident Readiness via logs).
5. **Recover** (Data availability via backups/encryption).

Finally, this project highlights the importance of understanding environmental constraints—such as the limitations of Windows 11 Home—and adapting remediation strategies accordingly. Security is a journey, not a destination. This lab serves as the first step toward building a mature, resilient, and compliant security architecture.

---

### References & Resources

- **DISA STIG:** Security Technical Implementation Guide for Microsoft Windows 11. Retrieved from [https://public.cyber.mil/stigs/](https://public.cyber.mil/stigs/)
- **SCAP Compliance Checker (SCC):** Official DISA/NIWC scanning tool.
- **SimpleRisk:** Open-source GRC platform for risk management.
- **NIST SP 800-53 Rev 5:** Security and Privacy Controls for Information Systems and Organizations.
- **NIST Cybersecurity Framework (CSF):** Identify, Protect, Detect, Respond, Recover.
- **MITRE ATT&CK Framework:** Adversarial Tactics, Techniques, and Common Knowledge (T1003, T1110, T1021).

---

### Appendix: Methodology Glossary
- **CAT I (High):** Vulnerabilities that could directly result in loss of life, sensitive data, or system compromise.
- **CAT II (Medium):** Vulnerabilities that degrade security controls but require specific conditions to be exploited.
- **CIA Triad:** Confidentiality, Integrity, Availability.
- **TPM:** Trusted Platform Module (hardware security chip).
- **NTLM / LM:** Legacy Windows authentication protocols (insecure).
