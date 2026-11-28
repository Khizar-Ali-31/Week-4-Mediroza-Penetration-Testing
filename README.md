# Mediroza General Hospital – Penetration Testing Project

**Internship:** Networkwalks  
**Batch:** B084 
**Week:** 04  
**Project Type:** Black-Box Penetration Testing  
**Client:** Mediroza General Hospital  
**Duration:** 5 Days  

---

## Project Overview

This project involved conducting an authorized black-box penetration test against the Mediroza General Hospital web application as part of the Networkwalks Cyber Security Internship (Batch B083).

The primary objective was to assess the security posture of the target application, identify potential vulnerabilities, evaluate their impact, and document the findings with supporting evidence.

The assessment was divided into four major milestones, covering reconnaissance, initial access assessment, encrypted file analysis, sensitive data exposure, and professional penetration testing documentation.

**Note:** This repository contains sanitized educational documentation. Confidential patient information, employee personal information, credentials, and original database records have been excluded.

---

## Project Objectives

The main objectives of this engagement were:

- Perform reconnaissance and identify exposed web application resources.
- Assess authentication mechanisms for potential security weaknesses.
- Evaluate the security of accessible encrypted documents.
- Identify publicly exposed sensitive resources.
- Assess the potential impact of information disclosure.
- Document findings and provide security recommendations.

---

# Milestone 1: Initial Access

## Objective

Identify potential security weaknesses in the web application and assess the security of its authentication mechanism.

## Tools Used

- WhatWeb
- WHOIS
- WAFW00F
- Web Browser

## Activities Performed

### 1. Reconnaissance

Initial reconnaissance was performed using WhatWeb, WHOIS, and WAFW00F to gather information about the target web application.

The objective was to identify publicly available information, understand the web technology stack, and assess the presence of web application firewall protection.

**Evidence:**

![Reconnaissance](Milestone-1-Initial-Access/01-Reconnaissance.png)

[View Screenshot](Milestone-1-Initial-Access/01-Reconnaissance.png)

### 2. Authentication Security Assessment

During the assessment of the login mechanism, an SQL syntax error was observed when testing the application's input validation.

This indicated a potential weakness in the way user-supplied input was handled by the authentication mechanism.

Further authorized testing demonstrated an authentication bypass vulnerability.

**Evidence:**

![SQL Error](Milestone-1-Initial-Access/02-SQL-Error.png)

[View Screenshot](Milestone-1-Initial-Access/02-SQL-Error.png)

![Authentication Assessment](Milestone-1-Initial-Access/03-Authentication-Test.png)

[View Screenshot](Milestone-1-Initial-Access/03-Authentication-Test.png)

### 3. Restricted Resource Access

Following the authentication assessment, access to the restricted interface was demonstrated.

The interface contained three PDF laboratory reports.

**Evidence:**

![Restricted Interface](Milestone-1-Initial-Access/04-Restricted-Interface.png)

[View Screenshot](Milestone-1-Initial-Access/04-Restricted-Interface.png)

## Milestone 1 Outcome

The authentication mechanism was found vulnerable to SQL injection, resulting in unauthorized access to restricted application resources within the authorized testing environment.

---

# Milestone 2: Data Extraction and Encrypted File Analysis

## Objective

Analyze the three retrieved PDF documents and evaluate the effectiveness of their encryption and password protection.

## Tools Used

- Networkwalks Hash Calculator
- Networkwalks Password Cracker
- Custom Password Dictionary

## Activities Performed

### 1. Hash Analysis

The three retrieved PDF files were analyzed using the Networkwalks Hash Calculator to obtain their respective password hashes.

**Evidence:**

![Hash Analysis](Milestone-2-Data-Extraction/01-Hash-Analysis.png)

[View Screenshot](Milestone-2-Data-Extraction/01-Hash-Analysis.png)

### 2. Password Recovery Assessment

The extracted hashes were tested using the Networkwalks Password Cracker, which performed password recovery attempts using a predefined collection of common passwords.

Two document passwords were successfully recovered through the initial password dictionary.

For the remaining document, an additional dictionary-based assessment was conducted, resulting in successful password recovery.

### 3. Document Access Verification

After recovering the passwords, all three PDF documents were successfully accessed and their contents were verified.

**Evidence:**

![Password Recovery 1](Milestone-2-Data-Extraction/02-Password-Recovery-1.png)

[View Screenshot](Milestone-2-Data-Extraction/02-Password-Recovery-1.png)

![Password Recovery 2](Milestone-2-Data-Extraction/03-Password-Recovery-2.png)

[View Screenshot](Milestone-2-Data-Extraction/03-Password-Recovery-2.png)

![Password Recovery 3](Milestone-2-Data-Extraction/04-Password-Recovery-3.png)

[View Screenshot](Milestone-2-Data-Extraction/04-Password-Recovery-3.png)

### 4. Document Verification

The successful recovery of all three documents was verified.

Screenshots have been sanitized to exclude confidential patient information.

**Evidence:**

![Document 1](Milestone-2-Data-Extraction/05-Patient-Report-1.png)

[View Screenshot](Milestone-2-Data-Extraction/05-Patient-Report-1.png)

![Document 2](Milestone-2-Data-Extraction/06-Patient-Report-2.png)

[View Screenshot](Milestone-2-Data-Extraction/06-Patient-Report-2.png)

![Document 3](Milestone-2-Data-Extraction/07-Patient-Report-3.png)

[View Screenshot](Milestone-2-Data-Extraction/07-Patient-Report-3.png)

## Milestone 2 Outcome

All three encrypted PDF documents were successfully accessed during the authorized assessment.

The results demonstrated weaknesses in password protection and the effectiveness of dictionary-based password recovery against weak passwords.

---

# Milestone 3: Sensitive Data Exposure

## Objective

Investigate publicly accessible resources and identify potential exposure of sensitive information on the client server.

## Tools Used

- DIRB
- Linux Terminal
- cURL
- wget
- Text Editor

## Activities Performed

### 1. Directory Enumeration

DIRB was used to identify potentially accessible directories and resources on the target web application.

During this assessment, the robots.txt file was identified.

### 2. Robots.txt Analysis

The robots.txt file was examined to understand which application paths were listed as disallowed for search engine crawlers.

The analysis identified references to patient, staff, and old application directories.

**Evidence:**

![Robots.txt Analysis](Milestone-3-Data-Exposure/01-Robots-Txt-Analysis.png)

[View Screenshot](Milestone-3-Data-Exposure/01-Robots-Txt-Analysis.png)

### 3. Directory Exposure Assessment

Further investigation identified an accessible legacy directory containing an exposed database backup.

**Evidence:**

![Directory Exposure](Milestone-3-Data-Exposure/02-Directory-Exposure.png)

[View Screenshot](Milestone-3-Data-Exposure/02-Directory-Exposure.png)

### 4. Database Backup Analysis

The publicly accessible database backup was examined in the authorized testing environment.

The backup contained database structures and records associated with hospital employees and shareholders.

The exposed information included:

- Employee names and professional roles.
- Department information.
- Salary records.
- Shareholder information.

For privacy and confidentiality reasons, actual personal records and financial details are not reproduced in this repository.

**Evidence:**

![Database Backup Evidence](Milestone-3-Data-Exposure/03-Database-Backup-Evidence.png)

[View Screenshot](Milestone-3-Data-Exposure/03-Database-Backup-Evidence.png)

## Findings Summary

| Exposed Information | Description |
|---|---|
| Employee Records | Employee information was present in the exposed database backup. |
| Salary Information | Confidential employee salary records were identified. |
| Shareholder Records | Hospital shareholder information was present in the backup. |
| Legacy Database Backup | A database backup was accessible through a publicly exposed directory. |

## Milestone 3 Outcome

The assessment identified a significant information disclosure issue involving an exposed database backup.

The exposure demonstrated the potential risk of storing sensitive database backups within publicly accessible web directories.

---

# Milestone 4: Penetration Testing Report

## Objective

Prepare a professional penetration testing report documenting the assessment, identified vulnerabilities, supporting evidence, risk ratings, and remediation recommendations.

## Report Structure

The final report follows five major sections:

### 01. Executive Summary

Provides an overview of the penetration testing engagement, major findings, and the overall security risk identified during the assessment.

### 02. Scope and Methodology

Documents the authorized target, tools used, testing approach, methodology, and limitations.

### 03. Findings and Proof of Exploitation

Documents identified vulnerabilities and supporting evidence from all four milestones.

### 04. Risk Rating

Evaluates identified security issues based on their potential impact and severity.

### 05. Recommendations and Remediation

Provides actionable recommendations to improve application security and prevent similar vulnerabilities.

## Final Report

The complete penetration testing report is available in the following directory:

`Milestone-4-Penetration-Testing-Report/`

**Evidence:**

[View Penetration Testing Report](Milestone-4-Penetration-Testing-Report/Penetration-Testing-Report.pdf)

---

# Overall Project Conclusion

The Mediroza General Hospital penetration testing project provided practical experience in conducting a structured black-box security assessment.

Throughout the four milestones, the assessment covered:

- Web application reconnaissance.
- Authentication security assessment.
- SQL injection vulnerability identification.
- Encrypted document analysis.
- Dictionary-based password recovery.
- Directory enumeration.
- Sensitive information exposure assessment.
- Professional security reporting.

This project strengthened practical understanding of web application security, vulnerability assessment, information disclosure risks, and penetration testing documentation.

---

## Disclaimer

This project was conducted as part of the Networkwalks Cyber Security Internship (Batch B084) in an authorized educational testing environment.

All testing activities were limited to the approved project scope.

This repository is intended for educational and portfolio purposes only. Confidential patient records, employee personal information, credentials, and sensitive financial information have been excluded or sanitized.

**Never perform security testing against any system without explicit written authorization from its owner.**

---

**Internship:** Networkwalks  
**Project:** Mediroza General Hospital Penetration Testing  
**Batch:** B084 
**Week:** 04
