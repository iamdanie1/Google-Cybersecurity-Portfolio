# Google Cybersecurity Portfolio

Hands-on write-ups from the **Google Cybersecurity Professional Certificate** (Google / Coursera, 2026). Each project is based on a simulated scenario from the course labs and documents how I investigated it, what I found and what I would recommend.

## About me

I'm a Junior Systems Analyst at a U.S. company, where I manage identities and endpoints with Microsoft Entra ID and Intune (access control, MFA, device management). I'm moving into cybersecurity, starting on the defensive side (SOC / Blue Team), and I'm also studying offensive security. This repository is where I document what I'm learning, focusing on understanding the concepts rather than just running tools.

## Skills practiced

| Area | Tools and frameworks |
| :--- | :--- |
| Network traffic analysis | Wireshark, tcpdump |
| Log analysis | SQL (filtering with `AND`, `OR`, `NOT`, `LIKE`) |
| Linux | Bash, file and directory permissions (least privilege) |
| Threat intelligence | VirusTotal, Pyramid of Pain, MITRE ATT&CK |
| Frameworks and compliance | NIST CSF 2.0, NIST SP 800-53, NIST SP 800-30, PASTA, PCI DSS, GDPR |

## Projects

### Incident response

| Project | What I did |
| :--- | :--- |
| [Phishing alert and playbook escalation](Incident_Response/Phishing_Incident_Playbook_Escalation.md) | Triaged a phishing alert by following a playbook, checked the attachment hash and escalated the ticket to Tier 2. |
| [VirusTotal analysis and Pyramid of Pain](Incident_Response/VirusTotal_Artifact_Analysis_Pyramid_of_Pain.md) | Analyzed a malicious file in VirusTotal and mapped its indicators of compromise to the Pyramid of Pain. |
| [Incident handler's journal: ransomware](Incident_Response/Incident_Handler_Journal_01_Ransomware.md) | Documented a ransomware incident at a healthcare clinic using the 5 W's. |
| [TCP SYN flood](Incident_Response/TCP_SYN_Flood_Incident_Report.md) | Identified a SYN flood DoS attack in a Wireshark capture and proposed mitigations. |
| [ICMP flood mapped to NIST CSF](Incident_Response/NIST_CSF_Incident_Report_ICMP_Flood.md) | Mapped an ICMP flood incident to the six functions of NIST CSF 2.0. |
| [DNS and ICMP traffic analysis](Incident_Response/Network_Traffic_Analysis_DNS.md) | Used tcpdump to find out why a website returned "port unreachable" errors. |
| [Web server compromise](Incident_Response/Web_Server_Compromise_Incident_Report.md) | Reconstructed how a compromised website redirected users to a malicious domain. |
| [Access control audit: offboarding failure](Incident_Response/Access_Control_Incident_Audit_Offboarding_Failure.md) | Traced an unauthorized transaction to a contractor account that was never disabled. |

### Security audits and risk assessment

| Project | What I did |
| :--- | :--- |
| [Botium Toys internal audit](Security_Audits/Botium_Toys_Audit.md) | Assessed security controls and compliance with PCI DSS, GDPR and SOC 1/SOC 2. |
| [SQL log analysis](Security_Audits/SQL_Log_Analysis_Applying_Data_Filters.md) | Wrote SQL queries to find suspicious logins (after hours, specific dates, outside the expected country). |
| [Linux file permissions](Security_Audits/Linux-Administration-Labs.md) | Audited and fixed file and directory permissions to apply least privilege. |
| [Data leak root cause analysis](Security_Audits/NIST_800-53_Data_Leak_Root_Cause_Analysis.md) | Analyzed a data leak and recommended NIST SP 800-53 controls (AC-6, least privilege). |
| [PASTA threat model](Security_Audits/PASTA_Threat_Model_Sneaker_App.md) | Built a threat model for an e-commerce app using the PASTA framework. |
| [Risk register](Security_Audits/Quantitative_Risk_Assessment_and_Register.md) | Scored risks for a bank by likelihood × severity and prioritized them. |
| [Asset inventory and classification](Security_Audits/Hardware_Asset_Inventory_and_Risk_Classification.md) | Inventoried network devices and classified them by data sensitivity. |
| [USB baiting analysis](Security_Audits/Social_Engineering_Analysis_USB_Baiting.md) | Assessed the risks of an unknown USB drive found on company premises. |

### Vulnerability assessments

| Project | What I did |
| :--- | :--- |
| [Publicly exposed database](Vulnerability_Assessments/Qualitative_Vulnerability_Assessment_Database_Hardening.md) | Ran a qualitative risk assessment (NIST SP 800-30) on a database server exposed to the internet. |
| [Hardening after a data breach](Vulnerability_Assessments/Security_Risk_Assessment_Social_Media_Breach.md) | Recommended MFA, password policies and firewall rules after a breach. |

### Tools

| Project | What I did |
| :--- | :--- |
| [Wireshark vs. tcpdump](Security_Tools/Wireshark_vs_tcpdump_Comparative_Analysis.md) | Compared the two packet analyzers and when a SOC analyst would use each one. |

## What's next

- Novo Pentest Profissional course (Desec Security), in progress
- Undergraduate degree in Cybersecurity (IPOG), starting February 2027

## Contact

[LinkedIn](https://www.linkedin.com/in/iamdanielsoares)
