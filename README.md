# 🎣 Phishing Email Analysis & Investigation
### SOC Analyst | Email Security | SIEM Investigation

<p align="left">
  <img src="https://img.shields.io/badge/Domain-Cybersecurity-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Focus-Phishing%20Analysis-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/SIEM-Splunk-black?style=for-the-badge&logo=splunk" />
  <img src="https://img.shields.io/badge/Threat%20Intelligence-VirusTotal-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Project-Simulated%20Lab-purple?style=for-the-badge" />
</p>

---

## 📌 Project Overview

This project demonstrates a SOC-style phishing email investigation involving six user-reported emails from a simulated payroll phishing campaign.

The investigation identified five emails associated with the phishing campaign, while one email was classified as a false positive.

Using email header analysis, IOC extraction, threat intelligence enrichment, and Splunk SPL queries against simulated security logs, the investigation examined campaign distribution, user interactions, and potential account compromise.

### Key Investigation Findings

- 6 user-reported emails investigated.
- 5 emails identified as phishing.
- 1 email classified as a false positive.
- 32 campaign recipients identified.
- 3 users clicked the phishing link.
- 1 user submitted credentials.
- 1 account confirmed compromised in the simulated investigation.

---

## 🎯 Project Objectives

- Perform phishing email triage and investigation.
- Analyse email headers and authentication results.
- Examine SPF, DKIM and DMARC.
- Extract and investigate Indicators of Compromise (IOCs).
- Perform threat intelligence enrichment.
- Write and execute Splunk SPL queries.
- Investigate phishing campaign distribution.
- Identify user interactions and potential account compromise.
- Map relevant findings to MITRE ATT&CK.
- Document findings and recommend incident response actions.

---

## 🛠️ Tools & Technologies

| Category | Tools | Purpose |
|---|---|---|
| SIEM | Splunk Enterprise | Security log investigation |
| Threat Intelligence | VirusTotal | IOC reputation investigation |
| Threat Intelligence | AbuseIPDB | IP reputation assessment |
| Email Security | Email Header Analysis | SPF, DKIM and DMARC analysis |
| Query Language | Splunk SPL | Searching and analysing simulated logs |
| Framework | MITRE ATT&CK | Attack technique mapping |
| Documentation | PDF Reports | Incident reporting and investigation notes |

---

## 📧 Email Investigation Workflow

### 1. Alert Intake
- Review the reported email and understand the reason it was flagged.
- Identify the reporter and relevant email details.
- Record the initial information for investigation.

### 2. Email Header Analysis
- Examine the sender, Return-Path and Reply-To fields.
- Inspect the Received headers to understand the email routing path.
- Analyse SPF, DKIM and DMARC authentication results.

### 3. IOC Analysis
- Inspect the email body and identify suspicious content.
- Extract Indicators of Compromise (IOCs), including:
  - Sender addresses
  - Domains
  - IP addresses
  - URLs
  - File attachments
- Enrich identified IOCs using VirusTotal, AbuseIPDB, URLScan and WHOIS.

### 4. Campaign Analysis
- Search simulated message trace logs using Splunk SPL.
- Identify the number of recipients targeted by the phishing campaign.
- Investigate user interactions with the suspicious email and links.

### 5. Compromise Analysis
- Review sign-in logs of users who clicked the phishing link.
- Investigate suspicious authentication activity.
- Determine whether any accounts were compromised in the simulated environment.

### 6. Containment and Escalation
- Identify appropriate containment and remediation recommendations.
- Escalate confirmed incidents to the Incident Response team for further investigation.

### 7. Documentation
- Prepare the SOC incident report.
- Document investigation findings, evidence, timeline and IOCs.
- Include relevant MITRE ATT&CK technique mappings.

---

## 🔍 Investigation Scenario

A fictional organisation received six employee reports concerning a suspicious payroll-related email.

The email impersonated the organisation's HR department and requested employees to confirm their payroll information through an embedded link.

The investigation focused on determining:

- Whether the reported emails were malicious.
- Whether the emails belonged to the same phishing campaign.
- How many users received the campaign.
- Which users interacted with the phishing link.
- Whether credentials were submitted.
- Whether suspicious account access occurred.

---

## 🔬 Investigation Methodology

### 1. Email Header Analysis

Examined email authentication and routing information.

Key areas investigated:

- From
- Return-Path
- Reply-To
- Message-ID
- Received headers
- SPF
- DKIM
- DMARC

**Findings:**

- The displayed sender identity did not match the underlying email routing information.
- SPF authentication failed.
- DKIM signature was missing.
- DMARC authentication failed.

These findings supported the phishing assessment.

### 2. IOC Extraction & Threat Intelligence

Extracted and investigated relevant Indicators of Compromise.

| IOC Type | Indicator |
|---|---|
| Sending IP | `192.0.2.10` |
| Attacker Sign-in IP | `192.0.2.77` |
| Attacker Domain | `cloudora-hr-portal.example` |
| Hostname | `mail-relay-out.cloudora-hr-portal.example` |
| Return-Path | `bounce@cloudora-hr-portal.example` |
| Reply-To | `hr-support@cloudora-hr-portal.example` |

VirusTotal and AbuseIPDB were used for threat intelligence enrichment.

### 3. Splunk SIEM Investigation

Splunk Enterprise was used to investigate simulated message-trace and sign-in log datasets.

SPL queries were written and executed to investigate:

- Phishing campaign distribution.
- Number of recipients.
- User interactions with phishing links.
- Credential submission activity.
- Suspicious cloud account sign-ins.
- Potential account compromise.

**Investigation Findings:**

| Investigation Metric | Result |
|---|---|
| User-reported emails | 6 |
| Phishing emails | 5 |
| False positives | 1 |
| Campaign recipients | 32 |
| Users who clicked the link | 3 |
| Users who submitted credentials | 1 |
| Confirmed compromised accounts | 1 |

### 4. Account Compromise Investigation

Further investigation of simulated sign-in logs identified suspicious activity involving the account:

`priya.sharma`

Key findings included:

- Sign-in activity associated with Bucharest, Romania.
- Normal user activity associated with London, UK.
- Legacy authentication usage.
- Active Exchange Online sessions.

The combination of suspicious geographic activity, legacy authentication and session information supported the simulated account compromise assessment.

---

## 🚨 Incident Classification & Escalation

The investigation produced two outcomes.

### Reports 1–5: True Positive

- Identified as part of a phishing campaign.
- Investigated for user interaction and account compromise.
- One compromised account identified.
- Escalated to Incident Response.
- Containment and remediation actions recommended.

### Report 6: False Positive

- Determined to be a legitimate email.
- Closed during initial triage.
- Investigation findings documented.

---

## 🗺️ MITRE ATT&CK Mapping

| Attack Phase | MITRE ID | Technique | Investigation Context |
|---|---|---|---|
| Initial Access | T1566.002 | Spearphishing Link | Phishing emails containing a deceptive payroll link. |
| Account Compromise | T1078.004 | Valid Accounts: Cloud Accounts | Stolen credentials used to access the simulated cloud account. |

---

## 🛡️ Incident Response Recommendations

### Containment
- Disable or temporarily restrict the compromised account.
- Revoke active sessions and refresh tokens.
- Block identified malicious indicators.
- Search for and remove phishing emails from affected mailboxes.

### Eradication
- Reset compromised user credentials.
- Review authentication methods and MFA configuration.
- Disable legacy authentication where possible.
- Investigate suspicious mailbox rules and account changes.

### Recovery
- Restore normal account access after verification.
- Require secure authentication methods.
- Monitor the affected account for further suspicious activity.

### Post-Incident Monitoring
- Monitor unusual geographic sign-ins.
- Review authentication logs.
- Monitor suspicious mailbox activity.
- Search for additional campaign-related indicators.

---

## 📄 Project Documentation

The investigation is supported by three documentation files.

| Document | Description |
|---|---|
| SOC Incident Report | Investigation findings, evidence and incident response recommendations |
| SOC Triage Note | False-positive investigation and closure documentation |
| Splunk SPL Queries | Queries used for message-trace investigation and sign-in analysis |

### Investigation Reports

- [SOC Incident Report.pdf](./SOC%20Incident%20Report.pdf)
- [SOC Triage Note.pdf](./SOC%20Triage%20Note.pdf)
- [Splunk SPL Queries.pdf](./Splunk%20SPL%20Queries.pdf)

---

## 📚 Key Learnings

- SOC phishing email triage.
- Email header analysis.
- SPF, DKIM and DMARC authentication.
- IOC extraction and threat intelligence enrichment.
- Splunk SPL query writing and execution.
- SIEM-based log investigation.
- Phishing campaign scoping.
- User interaction investigation.
- Cloud account compromise investigation.
- MITRE ATT&CK mapping.
- Incident classification and escalation.
- SOC investigation documentation.

---

## ⚠️ Project Disclaimer

This project is an educational SOC investigation simulation.

The organisation, employees, email messages, domains, security logs and incident scenarios are fictional or simulated.

Splunk SPL queries were executed against simulated log data. The investigation findings demonstrate a simulated SOC workflow and do not represent actual production security incidents.

The IP addresses use reserved documentation ranges, and the `.example` domain is used for demonstration purposes.

Containment, eradication and recovery actions are documented as recommendations rather than actions performed in a production environment.

---

## 👩‍💻 Author

**Rida Abbas**

Aspiring SOC Analyst | Cybersecurity

[GitHub Profile](https://github.com/ridaabbas000000-cloud)
