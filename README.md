<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Arjun Mishra, Cyber Security Analyst. SOC operations, detection engineering and cloud security." width="100%">
</picture>

<p>
  <a href="https://www.linkedin.com/in/arjunmishra2/"><img src="assets/linkedin.svg" alt="Connect on LinkedIn" height="40"></a>&nbsp;
  <a href="https://github.com/safeopsfw/SafeOps-Firewall-V2"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/safeops-dark.svg"><img src="assets/safeops-light.svg" alt="SafeOps Firewall" height="40"></picture></a>
</p>

## About me

I work in a SOC environment, protecting AWS, Azure, Microsoft 365 and Google Workspace. My days are alert triage, P1/P2 incident response, threat investigation and helping junior analysts grow. I have been doing this for 3+ years.

Detection engineering is what keeps me curious. I like taking millions of raw log events and writing the rules that turn them into a few alerts worth waking up for. I am always exploring new technologies and learning how attackers use them.

## What I do

- **SOC operations and management:** alert triage, P1/P2 incident response, threat investigation, escalation, reporting and mentoring
- **Detection engineering:** MITRE ATT&CK-mapped rules, kill chain correlation, noise reduction and user behavior analytics (UEBA)
- **Cloud security:** AWS, Azure / Entra ID, Google Workspace and Microsoft 365
- **Threat intelligence:** IP, domain and GeoIP enrichment, and blocklists from open-source feeds

## Projects

### [SafeOps Firewall V2](https://github.com/safeopsfw/SafeOps-Firewall-V2)

A Windows network security platform, built as a **team project** with Hari Krishan and Raghav SOM. It inspects packets at kernel level, checks them against 100+ threat intelligence feeds in an 8-stage detection pipeline, and sends its logs to an ELK SIEM. A live dashboard shows the traffic.

### Cloud detection engines

Python engines I built to turn raw cloud logs into alerts an analyst can act on.

| Engine | Overview |
| :--- | :--- |
| **Google Workspace** | Covers Admin, Login, Drive, Calendar, Meet, Chat and Device events, with GeoIP and VirusTotal enrichment |
| **AWS CloudTrail** | Covers 21 AWS service categories, mapped to MITRE ATT&CK and the CIS AWS Foundations Benchmark |
| **Azure AD / Entra ID** | 143 rules, 10 kill chain correlations and per-user behavior baselines |

### AWS cloud security audit

Bash automation with Prowler and ScoutSuite that checks IAM roles and cross-account access, then feeds the gaps back into detection rules.

## Tools I use

![Python](https://img.shields.io/badge/Python-1f3a4d?style=flat-square&logo=python&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-1f3a4d?style=flat-square&logo=gnubash&logoColor=white) ![ELK Stack](https://img.shields.io/badge/ELK_Stack-1f3a4d?style=flat-square&logo=elastic&logoColor=white) ![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-1f3a4d?style=flat-square) ![Prowler](https://img.shields.io/badge/Prowler-1f3a4d?style=flat-square) ![ScoutSuite](https://img.shields.io/badge/ScoutSuite-1f3a4d?style=flat-square) ![VirusTotal](https://img.shields.io/badge/VirusTotal-1f3a4d?style=flat-square&logo=virustotal&logoColor=white)

---

Interested in detections, cloud security or SOC work? [Message me on LinkedIn](https://www.linkedin.com/in/arjunmishra2/).
