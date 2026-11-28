# Mediroza General Hospital – Penetration Testing Project

**Internship:** Networkwalks  
**Batch:** B083  
**Week:** 04  
**Project Type:** Black-Box Penetration Testing  
**Client:** Mediroza General Hospital  
**Duration:** 5 Days  

---

## Project Overview

This project involved conducting an authorized black-box penetration test against the Mediroza General Hospital web application as part of the Networkwalks Cyber Security Internship.

The primary objective was to assess the security of the target application, identify potential vulnerabilities, evaluate their impact, and document the findings with supporting evidence.

The project was divided into four milestones, covering reconnaissance, authentication security assessment, encrypted document analysis, sensitive data exposure, and professional penetration testing documentation.

**Note:** This repository contains sanitized educational documentation. Confidential patient information, employee personal information, credentials, and original database records have been excluded.

---

## Project Objectives

- Perform reconnaissance on the target web application.
- Identify potential authentication vulnerabilities.
- Assess the security of encrypted PDF documents.
- Evaluate password protection and dictionary-based password recovery.
- Identify publicly exposed directories and sensitive resources.
- Analyze the potential impact of information disclosure.
- Prepare a professional penetration testing report.

---

# Milestone 1: Initial Access

## Objective

Perform reconnaissance and assess the authentication mechanism of the target web application to identify potential security weaknesses.

## Tools Used

- WhatWeb
- WHOIS
- WAFW00F
- Web Browser

## Activities Performed

### 1. Reconnaissance

I started the assessment by performing initial reconnaissance using WhatWeb, WHOIS, and WAFW00F.

These tools helped me gather information about the target domain, identify web technologies, and check for web application firewall protection.

**Evidence:**

![01-Reconnaissance.png](Milestone-1-Initial-Access01-Reconnaissance.png)

[01-Reconnaissance.png](Milestone-1-Initial-Access01-Reconnaissance1.png)

### 2. Authentication Security Assessment

After reconnaissance, I moved towards assessing the application's login mechanism.

During the initial input validation test, entering a single quotation mark in the username field generated an SQL syntax error.

This indicated that user input might not have been handled securely by the application's authentication mechanism.

Further authorized testing confirmed an authentication bypass vulnerability.

**Evidence:**

![02-SQL-Error.png](Milestone-1-Initial-Access02-SQL-Error.png)



![03-Authentication-Test.png](Milestone-1-Initial-Access03-Authentication-Test.png)



### 3. Access to Restricted Interface

After successfully demonstrating the authentication weakness, I gained access to the restricted application interface.

The interface contained three PDF laboratory reports that were required for the next milestone.

**Evidence:**

![04-Restricted-Interface.png](Milestone-1-Initial-Access04-Restricted-Interface.png)


## Milestone 1 Outcome

The assessment identified an SQL injection-related authentication weakness that allowed access to restricted application resources within the authorized testing environment.

All three required PDF files were successfully located.

---

# Milestone 2: Data Extraction and Encrypted File Analysis

## Objective

Analyze the three PDF documents obtained during Milestone 1 and evaluate the effectiveness of their password protection.

## Tools Used

- Networkwalks Hash Calculator
- Networkwalks Password Cracker
- Custom Password Dictionary
- PDF Reader

## Activities Performed

### 1. Hash Calculation

After downloading the three PDF documents, I discovered that they were password-protected.

To begin the analysis, I used the Networkwalks Hash Calculator to calculate the hashes of all three files.

The generated hash outputs were collected for the next stage.

**Evidence:**

![01-Hash-Analysis.png](Milestone-2-Data-Extraction/01-Hash-Analysis.png)


### 2. Password Recovery Using Common Passwords

After obtaining the hashes, I used the Networkwalks Password Cracker to perform a password recovery assessment.

The tool initially used a predefined dictionary containing approximately 100 common passwords.

Through this assessment, passwords for the first two PDF documents were successfully recovered.

**Evidence:**

![02-Password-Recovery-1.png](Milestone-2-Data-Extraction02-Password-Recovery-1.png)



![03-Password-Recovery-2.png](Milestone-2-Data-Extraction03-Password-Recovery-2.png)



### 3. Password Recovery Using a Custom Dictionary

The password for the third document was not recovered through the initial common-password dictionary.

Therefore, I conducted an additional dictionary-based assessment using a custom dictionary containing approximately 4,500 password entries.

This additional assessment successfully recovered the remaining document password.

**Evidence:**

![04-Password-Recovery-3.png](Milestone-2-Data-Extraction04-Password-Recovery-3.png)


### 4. Document Access Verification

After successfully recovering all three passwords, I opened the PDF documents to verify that the files were accessible.

All three documents were successfully unlocked.

Screenshots are included as evidence, with confidential patient information excluded or redacted.

**Evidence:**

![05-Patient-Report-1.png](Milestone-2-Data-Extraction05-Patient-Report-1.png)



![06-Patient-Report-2.png](Milestone-2-Data-Extraction06-Patient-Report-2.png)



![07-Patient-Report-3.png](Milestone-2-Data-Extraction07-Patient-Report-3.png)



## Milestone 2 Outcome

All three encrypted PDF documents were successfully accessed during the authorized assessment.

The results demonstrated weaknesses in password protection and showed how weak passwords could be recovered through dictionary-based password recovery techniques.

---

# Milestone 3: Sensitive Data Exposure

## Objective

Identify publicly accessible directories and investigate potential exposure of sensitive information within the target web application.

## Tools Used

- DIRB
- Linux Terminal
- cURL
- wget
- Text Editor

## Activities Performed

### 1. Directory Enumeration

I used DIRB to perform directory enumeration against the target web application.

During this process, I identified the `robots.txt` file, which provided information about directories listed as disallowed for search engine crawlers.

### 2. Robots.txt Analysis

I examined the `robots.txt` file using the Linux terminal and the cURL command.

The file contained three disallowed directory paths:

- `/patient/`
- `/staff/`
- `/old/`

These entries provided useful information for further investigation of the application's publicly accessible resources.

**Evidence:**

![01-Robots-Txt-Analysis.png](Milestone-3-Data-Exposure01-Robots-Txt-Analysis.png)



### 3. Directory Exposure Assessment

After reviewing the discovered paths, I investigated the legacy directory.

During the assessment, I identified a publicly accessible legacy database backup file.

I used the wget command to retrieve the backup within the authorized project scope for further analysis. also checked it on website using /old/ in url.

**Evidence:**

![02-Directory-Exposure.png](Milestone-3-Data-Exposure02-Directory-Exposure.png)

[02-Directory-Exposure.png](Milestone-3-Data-Exposure02-Directory-Exposure1.png)

### 4. Database Backup Analysis

After obtaining the database backup, I examined its contents using a text editor.

The analysis revealed that the backup contained sensitive information related to hospital employees and shareholders.

The identified information included employee records, salary information, and shareholder details.

For privacy and confidentiality reasons, actual names, salary amounts, personal identifiers, and shareholder records are not reproduced in this repository.

**Evidence:**

![03-Database-Backup-Evidence.png](Milestone-3-Data-Exposure03-Database-Backup-Evidence.png)

[03-Database-Backup-Evidence.png](Milestone-3-Data-Exposure03-Database-Backup-Evidence1.png)

## Table 1: Employee Information Exposure

| Information Category | Finding |
|---|---|
| Employee Names | Employee names were present in the exposed database. |
| Department / Role | Employee-related professional information was identified. |
| Salary Information | Confidential salary records were present. |
| Additional Records | Other employee-related information was also identified. |

*Actual employee names, salary amounts, and personal information have been excluded for confidentiality.*

## Table 2: Shareholder Information Exposure

| Information Category | Finding |
|---|---|
| Shareholder Names | Shareholder names were present in the database. |
| Shareholding Details | Shareholder-related records were identified. |
| Financial Information | Confidential financial details were present. |
| Additional Records | Other shareholder-related information was also identified. |

*Actual shareholder names and financial details have been excluded for confidentiality.*

## Milestone 3 Outcome

The assessment identified a significant information disclosure issue involving a publicly accessible legacy database backup.

The exposed backup contained confidential employee and shareholder information.

This finding demonstrated the risks associated with storing sensitive database backups inside publicly accessible web directories.

---

# Milestone 4: Penetration Testing Report

## Objective

Prepare a professional penetration testing report documenting the assessment, identified vulnerabilities, supporting evidence, risk ratings, and recommendations.

## Report Structure

The final penetration testing report was organized into five major sections.

### 01. Executive Summary

A concise overview of the engagement, key findings, and overall security risks identified during the assessment.

### 02. Scope and Methodology

Details about the authorized target, tools used, testing approach, methodology, and limitations.

### 03. Findings and Proof of Exploitation

Documentation of identified vulnerabilities and supporting evidence collected during all four milestones.

### 04. Risk Rating

Evaluation of each identified vulnerability based on its potential impact and severity, using the following categories:

- Critical
- High
- Medium
- Low

### 05. Recommendations and Remediation

Actionable recommendations to help improve the application's security and prevent similar vulnerabilities in the future.

## Final Report

The complete penetration testing report is available below:

[Penetration-Testing-Report.pdf](Milestone-4-Penetration-Testing-Report/Penetration-Testing-Report.pdf)

---

# Overall Project Conclusion

The Mediroza General Hospital penetration testing project provided practical experience in conducting a structured black-box security assessment.

Throughout the four milestones, I gained hands-on experience with:

- Web application reconnaissance.
- Website technology identification.
- Authentication security assessment.
- SQL injection vulnerability identification.
- Hash calculation and analysis.
- Dictionary-based password recovery.
- Encrypted PDF document analysis.
- Directory enumeration.
- Robots.txt analysis.
- Sensitive information exposure assessment.
- Database backup analysis.
- Professional penetration testing documentation.

This project improved my practical understanding of web application security, vulnerability assessment, information disclosure risks, and penetration testing methodologies.

---

## Disclaimer

This project was completed as part of the Networkwalks Cyber Security Internship (Batch B083).

All testing activities were conducted within the authorized educational project scope.

This repository is intended for educational and portfolio purposes only. Confidential patient records, employee personal information, passwords, credentials, and sensitive financial information have been excluded or sanitized.

**Never perform security testing against any system without explicit written authorization from its owner.**

---

**Internship:** Networkwalks  
**Project:** Mediroza General Hospital – Penetration Testing  
**Batch:** B083  
**Week:** 04
