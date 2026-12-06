# Networkwalks-BO84-week4-Penetration-testing-project
1. Executive Summary

A black-box penetration test was performed on the Mediroza General Hospital web application to evaluate its security posture and identify potential vulnerabilities. The assessment revealed several critical and high-severity security weaknesses affecting the application's authentication, authorization, and data storage mechanisms.

During the assessment, an SQL injection vulnerability was identified within the patient login portal. This weakness enabled unauthorized access to the patient dashboard without valid authentication, resulting in the retrieval of three encrypted patient laboratory reports. Further analysis demonstrated that the encryption protecting these documents could be bypassed using a combination of online tools and locally available Kali Linux utilities.

Additionally, an exposed database backup file was discovered within the /old/ directory. The backup was accessible without authentication and contained highly confidential information, including employee salary records and shareholder details.

Responsible Disclosure: In accordance with professional cybersecurity practices and responsible disclosure principles, all genuine patient records and confidential corporate information have been excluded from this public repository. This includes unredacted PDF documents and the original SQL database backup. Evidence demonstrating the identified vulnerabilities and their exploitation has been retained in the form of redacted screenshots and terminal outputs.

2. Tools and Technologies Used

The assessment involved several tools and utilities to support reconnaissance, vulnerability identification, exploitation, data analysis, and documentation.

Reconnaissance: Manual web application analysis, Gobuster.
Exploitation: Manual browser-based testing, SQL Injection, and Insecure Direct Object References (IDOR).
Password and Encryption Analysis: Networkwalks Hash Calculator, Networkwalks Password Cracker, and Kali Linux's pdfcrack utility.
Data Extraction and Analysis: Kali Linux utilities, including curl, qpdf, pdfinfo, and grep.
Documentation and Reporting: Visual Studio Code (VS Code) and Markdown.
3. Methodology

The penetration testing engagement followed a structured security assessment methodology consisting of the following phases:

Reconnaissance: Examined the web application's publicly accessible resources and identified exposed directories and files through robots.txt analysis and directory enumeration using Gobuster.
Vulnerability Identification: Investigated the application's authentication mechanisms, focusing on potential username enumeration weaknesses and SQL injection vulnerabilities within the login functionality.
Exploitation: Tested the identified security weaknesses to evaluate their impact, including authentication bypass and the exploitation of Insecure Direct Object References (IDOR) to access restricted files.
Post-Exploitation: Conducted further analysis of the retrieved documents, assessed their encryption mechanisms, and investigated the exposed database backup for sensitive information.
Reporting: Consolidated the assessment results, documented supporting evidence, assigned appropriate severity ratings to the identified vulnerabilities, and proposed remediation measures to address the security weaknesses.
