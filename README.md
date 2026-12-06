# Networkwalks-BO84-week4-Penetration-testing-project
# 1. Executive Summary

A black-box penetration test was performed on the Mediroza General Hospital web application to evaluate its security posture and identify potential vulnerabilities. The assessment revealed several critical and high-severity security weaknesses affecting the application's authentication, authorization, and data storage mechanisms.

During the assessment, an SQL injection vulnerability was identified within the patient login portal. This weakness enabled unauthorized access to the patient dashboard without valid authentication, resulting in the retrieval of three encrypted patient laboratory reports. Further analysis demonstrated that the encryption protecting these documents could be bypassed using a combination of online tools and locally available Kali Linux utilities.

Additionally, an exposed database backup file was discovered within the /old/ directory. The backup was accessible without authentication and contained highly confidential information, including employee salary records and shareholder details.

Responsible Disclosure: In accordance with professional cybersecurity practices and responsible disclosure principles, all genuine patient records and confidential corporate information have been excluded from this public repository. This includes unredacted PDF documents and the original SQL database backup. Evidence demonstrating the identified vulnerabilities and their exploitation has been retained in the form of redacted screenshots and terminal outputs.

# 2. Tools and Technologies Used

The assessment involved several tools and utilities to support reconnaissance, vulnerability identification, exploitation, data analysis, and documentation.

| Category | Tools and Techniques Used |
| --- | --- |
| Reconnaissance | Manual web application analysis, Gobuster |
| Exploitation | Manual browser-based testing, SQL Injection, Insecure Direct Object References (IDOR) |
| Password and Encryption Analysis | Networkwalks Hash Calculator, Networkwalks Password Cracker, Kali Linux `pdfcrack` utility |
| Data Extraction and Analysis | Kali Linux utilities: `curl`, `qpdf`, `pdfinfo`, and `grep` |
| Documentation and Reporting | Visual Studio Code (VS Code), Markdown |

# 3. Methodology & scope

The penetration testing engagement followed a structured security assessment methodology consisting of the following phases:

Reconnaissance: Examined the web application's publicly accessible resources and identified exposed directories and files through robots.txt analysis and directory enumeration using Gobuster.
Vulnerability Identification: Investigated the application's authentication mechanisms, focusing on potential username enumeration weaknesses and SQL injection vulnerabilities within the login functionality.
Exploitation: Tested the identified security weaknesses to evaluate their impact, including authentication bypass and the exploitation of Insecure Direct Object References (IDOR) to access restricted files.
Post-Exploitation: Conducted further analysis of the retrieved documents, assessed their encryption mechanisms, and investigated the exposed database backup for sensitive information.
Reporting: Consolidated the assessment results, documented supporting evidence, assigned appropriate severity ratings to the identified vulnerabilities, and proposed remediation measures to address the security weaknesses.
| Field | Description |
|---|---|
| Project Type | Penetration Testing and Vulnerability Assessment |
| Client Name | Mediroza General Hospital |
| Target | https://medirozahospital.com |
| Scope | Conduct a black-box penetration test to identify vulnerabilities, demonstrate their potential impact through controlled exploitation, and document findings in a professional report. |
| Testing Rules | Testing is restricted to the authorized target domain. Social engineering, denial-of-service testing, and out-of-scope activities are prohibited. |
| Authorization | Written authorization provided by the client to conduct security testing on its web infrastructure. |
| Timeline | 5 Days |

# 4. Findings and Proof of Exploitation
Milestone 1: Initial Access and Data Retrieval
Finding 1.1: Username Enumeration and SQL Injection (Critical)

The patient login portal, accessible through /patient/login.php, was found to contain weaknesses in its authentication mechanism. The application displayed different error messages depending on whether the entered username existed. Invalid usernames generated a "Username not found" message, whereas valid usernames returned an "Incorrect password" response. This inconsistency enabled username enumeration and allowed the identification of the administrator account.
Additionally, the login functionality was found to be vulnerable to SQL injection. Testing demonstrated that specially crafted input in the username field could manipulate the underlying SQL query and bypass the password verification process. This resulted in unauthorized access to the application without requiring valid login credentials.

<img width="985" height="691" alt="image" src="https://github.com/user-attachments/assets/74776d37-1bd4-422b-aa9b-2b2549d943d0" />
<img width="1130" height="680" alt="image" src="https://github.com/user-attachments/assets/cef96c1e-e023-4682-b08d-8fde1dc3d086" />
<img width="1343" height="650" alt="image" src="https://github.com/user-attachments/assets/5684887f-b0f3-4ef9-92d8-94cd829f1d9f" />

Finding 1.2: Insecure Direct Object Reference (IDOR) (High)

Following the successful authentication bypass, an Insecure Direct Object Reference (IDOR) vulnerability was identified in the application's patient report download functionality. The application relied on predictable URL parameters, such as download.php?id=1, to retrieve patient laboratory reports without properly verifying whether the requesting user was authorized to access the requested document.
By manipulating the ID parameter, it was possible to access reports belonging to other patients. During the assessment, three confidential PDF laboratory reports were successfully retrieved, demonstrating a significant weakness in the application's access control mechanisms and the potential exposure of sensitive patient information.

# Milestone 2: Data Extraction and PDF Decryption

All three patient laboratory reports retrieved during the previous phase were protected with PDF password encryption ($pdf$). To assess the effectiveness of this protection, the PDF hashes were extracted using the Networkwalks Hash Calculator.

The extracted hashes were subsequently subjected to password recovery attempts using the Networkwalks Password Cracker and Kali Linux's pdfcrack utility, supported by custom wordlists. Following successful password recovery, the protected PDF documents were decrypted using qpdf.

Decryption Evidence: Successful decryption was verified through terminal output, which confirmed that the PDF files were no longer encrypted (Encrypted: no). To maintain patient confidentiality and comply with responsible disclosure practices, the actual contents of the laboratory reports have been withheld.

Report 1

Method: The PDF password hash was extracted using the Networkwalks Hash Calculator and successfully recovered using the Networkwalks Password Cracker.
Decryption Verification: The document was successfully decrypted using the qpdf utility.
Evidence: Terminal screenshots confirming the successful decryption process are provided below.

<img width="833" height="167" alt="image" src="https://github.com/user-attachments/assets/24d9db8c-dc94-45e5-8988-318d7ace96d1" />
<img width="662" height="332" alt="image" src="https://github.com/user-attachments/assets/d64d7cd1-bfaa-4a05-995c-45381e536a81" />

Report 2

Method: The PDF password hash was extracted using the Networkwalks Hash Calculator. Password recovery was then performed locally using Kali Linux's pdfcrack utility with a custom wordlist.
Decryption Verification: The password-protected PDF was successfully decrypted using the qpdf utility.
Evidence: Terminal screenshots demonstrating the successful decryption process are provided below.

<img width="825" height="111" alt="image" src="https://github.com/user-attachments/assets/c748b189-66ba-4226-a570-da03cb8db37c" />
<img width="787" height="204" alt="image" src="https://github.com/user-attachments/assets/e326c913-5793-4883-928f-2601808552c1" />
<img width="666" height="34" alt="image" src="https://github.com/user-attachments/assets/453e33fa-67d4-43aa-bff9-867461912a92" />

Report 3

Method: The PDF password hash was extracted using the Networkwalks Hash Calculator. The symbol-based password (!@#$%^&) was successfully recovered locally using Kali Linux's pdfcrack utility.
Decryption Verification: The PDF document was successfully decrypted using the qpdf utility.
Evidence: The terminal output shown below confirms that the file is no longer encrypted, displaying the status Encrypted: no.
<img width="759" height="61" alt="image" src="https://github.com/user-attachments/assets/6181d220-31c6-47a3-b8af-ae45a2deea9d" />

# Milestone 3: Critical Data Exposure

Finding 3.1: Exposed Database Backup (High)

During the directory enumeration phase, the /old/ directory was discovered to have directory listing enabled, allowing its contents to be viewed without authentication. Further investigation revealed a publicly accessible database backup file named mediroza_db_backup_2019.sql.txt.

Analysis of the exposed backup confirmed that it contained the hospital's HR database, potentially exposing highly confidential employee and organizational information. The lack of appropriate access restrictions created a significant risk of unauthorized access to sensitive corporate records.

Note: To protect confidential information and maintain responsible disclosure standards, actual data values, including employee names, identification numbers, and exact salary figures, have been redacted from the screenshots presented below.

Staff Salaries Table

Examination of the exposed database revealed a staff table containing columns associated with employee personal identifiers and monthly salary information. This demonstrated that sensitive employee records were stored within a database backup that was accessible without authentication.

<img width="832" height="391" alt="image" src="https://github.com/user-attachments/assets/0a8c89fe-c34a-480e-8d01-041afa473063" />

Shareholders Table
The shareholders table exposed columns for ownership percentages and share counts.
<img width="646" height="310" alt="image" src="https://github.com/user-attachments/assets/32f5223d-bb51-4dc4-82c9-8692abcea14c" />

The exposure represents a significant data confidentiality risk, as unauthorized individuals could potentially access sensitive employee information.

# 5. Risk Assessment and Remediation Recommendations

| # | Vulnerability | Severity | Potential Impact | Recommended Remediation |
| --- | --- | --- | --- | --- |
| 1 | SQL Injection – Authentication Bypass | Critical | May allow unauthenticated attackers to bypass login controls, gain unauthorized access to the patient portal, and compromise sensitive patient information. | Implement parameterized SQL queries and prepared statements. Avoid constructing dynamic SQL using unsanitized user input. Apply strict input validation and least-privilege database permissions. |
| 2 | Exposed Database Backup | High | Unauthorized access to database backups may expose confidential HR and corporate information, including employee salaries and National ID records. | Remove backup files from publicly accessible web directories. Store backups in secure, access-controlled locations with appropriate encryption and access restrictions. |
| 3 | Insecure Direct Object Reference (IDOR) | High | Weak access controls may allow authenticated users to retrieve medical reports belonging to other patients, resulting in unauthorized disclosure of sensitive healthcare information. | Implement server-side authorization checks for every file access request. Enforce object-level access controls to ensure users can only access records they are authorized to view. |
| 4 | Directory Listing Enabled | Medium | May expose internal directory structures and reveal sensitive resources, including application logs, configuration files, and database backups. | Disable directory indexing at the web server level. For Apache, configure `Options -Indexes` and restrict access to sensitive directories and files. |
| 5 | Username Enumeration | Medium | Disclosure of valid usernames may facilitate targeted password attacks and social engineering attempts against legitimate accounts. | Implement generic authentication error messages, such as "Invalid username or password". Apply rate limiting, account protection mechanisms, and authentication monitoring. |

# 6. Ethical Considerations and Scope

All penetration testing activities were conducted within the authorized lab environment (https://medirozahospital.com) and strictly for educational and security assessment purposes. Testing was limited to the defined scope, with no unauthorized activities performed against external systems.

No actual patient information was publicly disclosed, modified, or retained. The exposed SQL database backup was downloaded and examined locally for assessment purposes only. It was neither re-imported into any database nor altered during the testing process.

All findings and supporting evidence have been documented responsibly, with sensitive information redacted to protect data confidentiality and privacy.
