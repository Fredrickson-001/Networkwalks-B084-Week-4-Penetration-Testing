# Networkwalks-B084-Week-4-Penetration-Testing

Week 4 Capstone Project of the Networkwalks B084 Cybersecurity Internship, documenting a black-box penetration testing assessment of a simulated hospital web application, including vulnerability analysis, exploitation, security findings, and remediation recommendations.

# Mediroza General Hospital
## Web Application Security Assessment
### Black-Box Penetration Testing Report

**Prepared by:** Chiemelie Fredrick  
**Programme:** Networkwalks Cybersecurity Internship  
**Batch:** B084  
**Project:** Week 4 Capstone Project  
**Assessment Type:** Black-Box Penetration Test  
**Overall Risk Rating:** CRITICAL

---

## Table of Contents

1. Executive Summary
2. Scope and Objectives
3. Methodology
4. Tools and Technologies
5. Security Findings
6. Vulnerability Analysis
7. Attack Chain Analysis
8. Risk Assessment
9. Remediation Recommendations
10. Conclusion
11. Evidence and Screenshots
12. Disclaimer

## 📊 Executive Summary

This project documents an authorized black-box penetration testing assessment of the Mediroza General Hospital web application, conducted as part of the **Networkwalks B084 Cybersecurity Internship – Week 4 Capstone Project**.

The assessment evaluated the application's security from the perspective of an unauthenticated external attacker, focusing on its publicly accessible interfaces, authentication mechanisms, file access controls, and server configuration.

A total of **seven security findings** were identified, ranging from Medium to Critical severity. The most significant weakness was a SQL injection vulnerability in the patient portal's login functionality, which enabled authentication bypass without valid credentials. Further investigation revealed additional weaknesses involving confidential patient report access, weak PDF password protection, exposed document metadata, and an accessible backup directory.

The assessment ultimately demonstrated how these weaknesses could be chained together to expose sensitive internal information, including patient records, hospital staff salary data, and company shareholder records.

The exposed database backup contained information relating to **30 hospital staff members and 10 company shareholders**. To protect the individuals involved, this repository does not reproduce their personal information, financial details, identification numbers, or other confidential records.

### Key Assessment Results

- **7 security findings** identified and documented.
- **3 Critical, 2 High, and 2 Medium** severity findings as indicated by the assessment badges; the detailed findings table requires reconciliation before publication.
- SQL injection and authentication bypass demonstrated.
- Confidential patient report exposure identified.
- Weak PDF password protection and sensitive metadata exposure examined.
- An exposed database backup containing confidential organizational information discovered.

The assessment highlights how multiple security weaknesses can combine to create a significant compromise of an organization's confidentiality and data protection.

**Overall Risk Rating: CRITICAL**

Immediate remediation is recommended, particularly for the authentication vulnerabilities, exposed backup directory, and publicly accessible confidential data.

## 🎯 Scope and Objectives

### Assessment Scope

The assessment was conducted as an authorized cybersecurity training exercise under the Networkwalks B084 Cybersecurity Internship. Testing focused on evaluating the security of the Mediroza General Hospital web application from the perspective of an unauthenticated external attacker.

**Target Application:** `https://medirozahospital.com`

#### In-Scope Activities

- Assessment of the publicly accessible hospital web application.
- Examination of the patient portal and login functionality.
- Testing input validation and authentication mechanisms.
- Identification of exposed directories and accessible files.
- Assessment of patient report access controls and PDF security.
- Examination of publicly accessible backup files and information disclosure.
- Documentation of identified vulnerabilities, supporting evidence, and remediation recommendations.

#### Out-of-Scope Activities

- Social engineering and phishing.
- Denial-of-service (DoS) testing.
- Testing systems or infrastructure outside the assigned target.
- Activities beyond the authorization provided for the internship exercise.

### Assessment Objectives

The primary objective was to evaluate the application's security posture and identify weaknesses that could be exploited by an external attacker without prior access or valid login credentials.

Specific objectives included:

1. **Identify Security Weaknesses:** Examine the application's publicly accessible components for vulnerabilities involving input validation, authentication, file handling, and server configuration.

2. **Evaluate Authentication Security:** Assess the patient portal's login mechanism and determine whether weaknesses could allow unauthorized access.

3. **Assess Data Exposure Risks:** Identify confidential files, patient reports, backups, or other sensitive information accessible through the web application.

4. **Demonstrate Vulnerability Impact:** Validate identified weaknesses through controlled testing within the authorized assessment scope.

5. **Document Security Evidence:** Capture relevant screenshots, tool outputs, and observations to support each finding.

6. **Recommend Remediation:** Provide practical security recommendations to address identified vulnerabilities and reduce the risk of unauthorized access or information disclosure.

## 🧭 Methodology

The assessment followed a structured black-box penetration testing methodology, focusing on identifying, validating, and documenting security vulnerabilities within the authorized target application.

### 1. Reconnaissance

The initial phase involved exploring the publicly accessible web application to understand its structure and identify potential entry points.

Activities included:
- Accessing and examining the hospital's public-facing website.
- Identifying accessible application pages and login interfaces.
- Inspecting HTTP responses and server behaviour.
- Checking for publicly accessible directories and files.

### 2. Vulnerability Discovery

The second phase focused on identifying weaknesses in the application's authentication mechanisms, input handling, file access controls, and server configuration.

Activities included:
- Examining the patient portal login functionality.
- Testing input handling for SQL injection indicators.
- Investigating authentication weaknesses.
- Checking for exposed patient reports and backup directories.
- Assessing PDF password protection and document metadata.

### 3. Controlled Exploitation and Validation

Identified vulnerabilities were examined through controlled testing to determine their potential security impact within the authorized assessment scope.

Activities included:
- Validating SQL injection and authentication bypass.
- Examining access to confidential patient reports.
- Evaluating the strength of PDF password protection.
- Analysing document metadata for unintended information disclosure.
- Investigating the exposed database backup and its potential impact.

### 4. Evidence Collection and Reporting

The final phase involved documenting the assessment results and preparing recommendations for addressing the identified weaknesses.

Activities included:
- Capturing screenshots and relevant command outputs.
- Recording vulnerability descriptions and affected locations.
- Classifying findings according to their severity.
- Evaluating potential business and data security impacts.
- Providing remediation recommendations for each identified finding.

This methodology provided a systematic way to move from initial reconnaissance to vulnerability validation and security reporting.

## 🛠️ Tools and Technologies

The following tools were used during the penetration testing assessment:

| Tool | Purpose |
|---|---|
| **cURL** | Sending HTTP requests, inspecting server responses, checking HTTP headers, and identifying accessible directories. |
| **Firefox** | Manually interacting with the hospital website, login form, and patient portal. |
| **Networkwalks Hash Calculator** | Extracting password hashes from encrypted PDF documents for password-strength assessment. |
| **Networkwalks Password Cracker** | Testing extracted PDF password hashes against available wordlists. |
| **John the Ripper** | Performing additional password recovery attempts against a PDF hash when initial wordlist attempts were unsuccessful. |
| **QPDF** | Decrypting password-protected PDF documents after authorized password recovery. |
| **ExifTool** | Extracting and analysing PDF metadata to identify potentially exposed document information. |

### Technologies and Concepts Applied

- HTTP requests and response analysis.
- SQL injection testing.
- Authentication and access-control assessment.
- Directory listing and information disclosure.
- Password security analysis.
- PDF document security.
- Metadata analysis.
- Database backup exposure assessment.

These tools and techniques supported the identification and validation of vulnerabilities throughout the assessment.

## 🔎 Security Findings

A total of **seven security findings** were identified during the assessment. These findings exposed weaknesses in the application's authentication mechanisms, file access controls, document security, and server configuration.

### Findings Summary

| ID | Security Finding | Severity | Affected Location |
|---|---|---|---|
| MGH-01 | SQL Injection Confirmed Through Database Error Disclosure | Critical | `patient/login.php` |
| MGH-02 | Authentication Bypass Through SQL Injection | Critical | `patient/login.php` |
| MGH-03 | Unauthorized Access to Confidential Patient PDF Reports | High | `patient/portal.php` |
| MGH-04 | Weak PDF Passwords Recoverable Through Password Cracking | High | `patient_report_*.pdf` |
| MGH-05 | Sensitive Internal Comment Exposed in PDF Metadata | Medium | `patient_report_3.pdf` |
| MGH-06 | Exposed Backup Directory with Directory Listing Enabled | Critical | `/old/` |
| MGH-07 | Confidential Staff Salary and Shareholder Data Exposed in Plain Text | Critical | `old/mediroza_db_backup_2019.sql` |

### Severity Distribution

- **Critical:** 4 findings
- **High:** 2 findings
- **Medium:** 1 finding

**Overall Risk Rating: CRITICAL**

The most significant findings involved SQL injection, authentication bypass, and exposure of confidential information through an accessible database backup.

The findings demonstrate how weaknesses across different components of a web application can combine to create a serious data confidentiality risk.

## 🔬 Vulnerability Analysis

This section provides a technical analysis of the seven security findings identified during the assessment. Each vulnerability is examined based on its description, affected component, validation evidence, potential impact, and recommended remediation.

### MGH-01 — SQL Injection Confirmation Through Database Error Disclosure

**Severity:** Critical  
**Affected Location:** `patient/login.php`  
**Category:** Injection

**Description:**

The patient portal's login functionality was found to handle user-controlled input insecurely. During testing, submitting a single quotation mark (`'`) in the username field triggered a raw MySQL syntax error.

This behaviour indicated that user input was being incorporated into a database query without appropriate parameterization.

**Security Impact:**

- Exposure of database error information.
- Disclosure of underlying database behaviour.
- Potential for further SQL injection attacks.
- Increased risk of unauthorized database access.

**Recommendation:**

- Implement parameterized queries or prepared statements.
- Validate user input on the server side.
- Disable detailed database error messages in production.
- Configure secure error handling and logging.

---

### MGH-02 — Authentication Bypass Through SQL Injection

**Severity:** Critical  
**Affected Location:** `patient/login.php`  
**Category:** Authentication Bypass / SQL Injection

**Description:**

Further testing of the login functionality demonstrated that the SQL injection weakness could be used to bypass the application's authentication mechanism without valid login credentials.

This indicated that the application did not adequately separate user input from its database query logic.

**Security Impact:**

- Unauthorized access to the patient portal.
- Compromise of authentication controls.
- Potential access to information intended only for authenticated users.
- Increased risk of patient data exposure.

**Recommendation:**

- Use prepared statements for all database queries.
- Implement secure authentication logic.
- Apply server-side input validation.
- Introduce appropriate login monitoring and security logging.
- Conduct additional security testing after remediation.

---

### MGH-03 — Unauthorized Access to Confidential Patient PDF Reports

**Severity:** High  
**Affected Location:** `patient/portal.php`  
**Category:** Sensitive Data Exposure / Broken Access Control

**Description:**

Following the authentication bypass, the assessment revealed access to confidential patient PDF reports through the patient portal.

The finding demonstrated weaknesses in the application's protection of sensitive documents.

**Security Impact:**

- Exposure of confidential patient information.
- Potential compromise of patient privacy.
- Unauthorized access to medical documents.
- Possible regulatory and reputational consequences.

**Recommendation:**

- Enforce server-side authorization checks for every document request.
- Ensure patients can access only their own records.
- Store sensitive documents outside publicly accessible directories.
- Use secure, short-lived download links where appropriate.
- Maintain access logs for sensitive document retrieval.

---

### MGH-04 — Weak PDF Passwords Recoverable Through Password Cracking

**Severity:** High  
**Affected Location:** `patient_report_*.pdf`  
**Category:** Weak Password Protection

**Description:**

The assessment examined the password protection applied to patient PDF reports. Password hashes extracted from the documents were tested against available wordlists using the Networkwalks Password Cracker and John the Ripper.

The testing demonstrated that weak document passwords could be recovered through password-cracking techniques.

**Security Impact:**

- Unauthorized access to password-protected documents.
- Reduced effectiveness of PDF password protection.
- Increased exposure of confidential patient information.

**Recommendation:**

- Avoid relying on weak PDF passwords as the primary security control.
- Use strong, unique passwords where document encryption is necessary.
- Apply modern encryption standards.
- Enforce access controls at the application and storage levels.
- Review document-sharing and password-management practices.

---

### MGH-05 — Sensitive Internal Comment Exposed in PDF Metadata

**Severity:** Medium  
**Affected Location:** `patient_report_3.pdf`  
**Category:** Information Disclosure

**Description:**

PDF metadata analysis using ExifTool revealed an internal comment embedded within one of the patient report documents.

This demonstrated that document metadata could unintentionally expose information not intended for external recipients.

**Security Impact:**

- Disclosure of internal document information.
- Potential exposure of organizational details.
- Increased availability of information useful for further reconnaissance.

**Recommendation:**

- Remove unnecessary metadata before publishing or sharing documents.
- Review document properties before external distribution.
- Establish document sanitization procedures.
- Include metadata checks in document security reviews.

---

### MGH-06 — Exposed Backup Directory with Directory Listing Enabled

**Severity:** Critical  
**Affected Location:** `/old/`  
**Category:** Security Misconfiguration / Information Disclosure

**Description:**

The assessment identified an accessible backup directory with directory listing enabled.

This configuration allowed visitors to view files stored within the directory, including an old database backup.

**Security Impact:**

- Exposure of sensitive backup files.
- Unauthorized access to internal application data.
- Increased risk of data theft and information disclosure.
- Potential compromise of organizational confidentiality.

**Recommendation:**

- Disable directory listing on the web server.
- Remove obsolete backup files from publicly accessible locations.
- Store backups outside the web root.
- Restrict backup access through appropriate permissions and authentication.
- Regularly audit server directories for exposed files.

---

### MGH-07 — Confidential Staff Salary and Shareholder Data Exposed in Plain Text

**Severity:** Critical  
**Affected Location:** `old/mediroza_db_backup_2019.sql`  
**Category:** Sensitive Data Exposure

**Description:**

The exposed database backup contained confidential organizational information, including records relating to 30 hospital staff members and 10 company shareholders.

The data included personal and financial information that should not have been publicly accessible.

**Security Impact:**

- Exposure of employee personal and salary information.
- Disclosure of shareholder ownership information.
- Potential identity theft and financial privacy violations.
- Significant reputational and organizational damage.

**Recommendation:**

- Immediately remove the exposed backup from public access.
- Store database backups in secure, restricted locations.
- Encrypt sensitive backup files at rest.
- Apply least-privilege access controls.
- Review backup retention and handling procedures.
- Investigate potential unauthorized access and rotate any exposed credentials or secrets.

---

### Overall Vulnerability Assessment

The assessment demonstrated that the identified weaknesses were interconnected. In particular, the SQL injection vulnerability, authentication bypass, inadequate document access controls, and exposed backup directory contributed to a broader risk of unauthorized access and sensitive information disclosure.

Addressing these vulnerabilities requires a combination of secure application development, proper authentication and authorization, server hardening, and improved data protection practices.

## ⛓️ Attack Chain Analysis

The assessment revealed that multiple security weaknesses within the Mediroza General Hospital web application could be chained together to create a significant security compromise.

Starting from the publicly accessible login page, the assessment progressed through authentication weaknesses, patient report exposure, document security weaknesses, and ultimately an exposed database backup containing confidential organizational information.

### Attack Progression

**Stage 1 — Initial Access Point**

The assessment began with the publicly accessible patient portal login page.

- The login functionality was examined for weaknesses.
- A SQL syntax error was triggered through user-controlled input.
- This confirmed the presence of a potential SQL injection vulnerability.

**Related Finding:** MGH-01

**Stage 2 — Authentication Compromise**

Further validation demonstrated that the SQL injection weakness could be used to bypass the application's authentication mechanism.

- Valid login credentials were not required for the demonstrated bypass.
- The patient portal became accessible without normal authentication.

**Related Finding:** MGH-02

**Stage 3 — Patient Document Exposure**

Following the authentication bypass, confidential patient PDF reports were found to be accessible through the patient portal.

- Patient report access controls were examined.
- Weaknesses in the protection of confidential documents were identified.

**Related Finding:** MGH-03

**Stage 4 — PDF Password Weaknesses**

The assessment proceeded to evaluate the password protection applied to the PDF documents.

- Password hashes were extracted for security analysis.
- Wordlist-based password recovery was performed.
- John the Ripper was used for additional password analysis.
- Recovered passwords demonstrated weaknesses in document protection.

**Related Finding:** MGH-04

**Stage 5 — Document Metadata Exposure**

PDF metadata analysis revealed an internal comment embedded within one of the documents.

- ExifTool was used to inspect document properties.
- Information not intended for external recipients was identified.

**Related Finding:** MGH-05

**Stage 6 — Backup Directory Exposure**

Further examination of the web application's accessible paths revealed an exposed backup directory.

- Directory listing was enabled.
- An old database backup was identified within the directory.

**Related Finding:** MGH-06

**Stage 7 — Confidential Database Information Exposure**

The exposed database backup contained confidential organizational records.

The assessment identified information relating to:

- 30 hospital staff members.
- 10 company shareholders.
- Staff salary and personal information.
- Shareholder ownership information.

**Related Finding:** MGH-07

### Attack Chain Summary

The following sequence summarizes the relationship between the identified findings:

`Public Login Page`  
↓  
`SQL Injection Confirmation (MGH-01)`  
↓  
`Authentication Bypass (MGH-02)`  
↓  
`Patient Report Exposure (MGH-03)`  
↓  
`Weak PDF Password Protection (MGH-04)`  
↓  
`PDF Metadata Disclosure (MGH-05)`

**Additional exposure path:**

`Publicly Accessible Backup Directory`  
↓  
`Directory Listing Enabled (MGH-06)`  
↓  
`Database Backup Exposure (MGH-07)`  
↓  
`Confidential Staff and Shareholder Information`

### Overall Impact

The assessment demonstrated that weaknesses in authentication, document protection, and server configuration could collectively expose sensitive hospital and organizational information.

The findings emphasize the importance of implementing security controls at multiple layers rather than relying on a single authentication mechanism or document password to protect confidential data.

## ⚠️ Risk Assessment

The overall security posture of the Mediroza General Hospital web application was assessed as **CRITICAL** due to the combination of authentication weaknesses, inadequate access controls, and exposure of confidential information.

The assessment identified seven findings across three severity levels: Critical, High, and Medium.

### Risk Classification

| Severity | Number of Findings | Risk Description |
|---|---:|---|
| Critical | 4 | Vulnerabilities capable of enabling significant unauthorized access or exposure of highly sensitive information. |
| High | 2 | Vulnerabilities that could result in unauthorized access to confidential documents and compromise of document protection. |
| Medium | 1 | Vulnerabilities that could disclose internal information and support further reconnaissance. |

### Individual Risk Assessment

| Finding ID | Vulnerability | Severity | Potential Impact |
|---|---|---|---|
| MGH-01 | SQL Injection Confirmation | Critical | Database information disclosure and potential query manipulation. |
| MGH-02 | Authentication Bypass | Critical | Unauthorized access to the patient portal. |
| MGH-03 | Patient PDF Report Exposure | High | Compromise of confidential patient information. |
| MGH-04 | Weak PDF Password Protection | High | Unauthorized access to protected documents. |
| MGH-05 | PDF Metadata Information Disclosure | Medium | Exposure of internal document information. |
| MGH-06 | Exposed Backup Directory | Critical | Unauthorized discovery and access to backup files. |
| MGH-07 | Confidential Database Backup Exposure | Critical | Exposure of staff personal information, salary records, and shareholder data. |

### Impact on the CIA Triad

The findings affected the three fundamental principles of information security:

**1. Confidentiality**

Confidentiality was the most significantly affected security principle.

The assessment demonstrated exposure of patient reports, staff information, salary records, and shareholder details through weaknesses in authentication, document protection, and backup storage.

**2. Integrity**

The SQL injection weakness presented a potential risk to database integrity because insecure query handling could allow unauthorized manipulation of database operations, depending on the application's database permissions and query context.

**3. Availability**

Although denial-of-service testing was excluded from the assessment, weaknesses in the application's database query handling could potentially affect application stability if abused.

No availability compromise was established during this assessment.

### Business and Organizational Impact

The identified vulnerabilities could expose the hospital to:

- Patient privacy violations.
- Unauthorized disclosure of employee and shareholder information.
- Financial and reputational damage.
- Loss of trust among patients and business stakeholders.
- Potential legal and regulatory consequences.
- Increased exposure to further attacks.

### Overall Risk Evaluation

The combination of the identified vulnerabilities represents a serious security concern. In particular, the authentication weaknesses and publicly accessible database backup significantly increase the potential for unauthorized access to confidential information.

**Overall Risk Rating: CRITICAL**

Immediate remediation should prioritize SQL injection, authentication bypass, exposed backup files, and confidential database information. High and Medium findings should also be addressed to strengthen the application's overall security posture.

## 🛡️ Remediation Recommendations

Based on the findings of this assessment, the following remediation measures are recommended to address the identified vulnerabilities and strengthen the overall security posture of the Mediroza General Hospital web application.

### 1. Critical Priority

**MGH-01 — SQL Injection**

- Replace dynamically constructed SQL queries with parameterized queries or prepared statements.
- Implement server-side input validation.
- Disable detailed database error messages in production.
- Apply least-privilege permissions to database accounts.

**MGH-02 — Authentication Bypass**

- Review and redesign the affected authentication logic.
- Ensure authentication decisions are handled securely on the server side.
- Implement secure session management.
- Introduce appropriate login monitoring and security logging.
- Perform additional authentication testing after remediation.

**MGH-06 — Exposed Backup Directory**

- Immediately remove backup files from publicly accessible directories.
- Disable directory listing on the web server.
- Store backups outside the web root.
- Restrict backup access through appropriate permissions.
- Conduct regular checks for exposed files and directories.

**MGH-07 — Confidential Database Backup Exposure**

- Remove the exposed database backup from public access.
- Securely store database backups in restricted locations.
- Encrypt sensitive backup files at rest.
- Review backup retention and access policies.
- Investigate potential unauthorized access.
- Rotate any credentials or secrets found within exposed backup files.

### 2. High Priority

**MGH-03 — Confidential Patient PDF Report Exposure**

- Implement server-side authorization checks for every document request.
- Ensure patients can access only records assigned to their accounts.
- Store confidential documents outside publicly accessible directories.
- Use secure, controlled document delivery mechanisms.
- Maintain logs of sensitive document access.

**MGH-04 — Weak PDF Password Protection**

- Enforce strong, unique document passwords where encryption is required.
- Use modern PDF encryption standards.
- Avoid relying on PDF passwords as the only access-control mechanism.
- Protect sensitive documents through application-level authorization.
- Review document password management practices.

### 3. Medium Priority

**MGH-05 — Sensitive PDF Metadata Exposure**

- Remove unnecessary metadata from documents before external distribution.
- Review document properties and comments before publication.
- Implement document sanitization procedures.
- Include metadata inspection in document security reviews.

### 4. General Security Improvements

In addition to fixing the individual vulnerabilities, the following measures are recommended:

- Conduct regular web application security assessments.
- Apply security patches and updates promptly.
- Follow secure software development practices.
- Implement centralized security logging and monitoring.
- Enforce least-privilege access across application components.
- Perform periodic backup security reviews.
- Establish procedures for identifying and responding to data exposure incidents.

### 5. Recommended Remediation Order

| Priority | Findings | Recommended Action |
|---|---|---|
| Immediate | MGH-01, MGH-02, MGH-06, MGH-07 | Address SQL injection, authentication bypass, and exposed backup data. |
| High | MGH-03, MGH-04 | Strengthen patient document authorization and PDF protection. |
| Medium | MGH-05 | Remove sensitive metadata and introduce document sanitization. |

### Expected Outcome

Implementing these recommendations should significantly reduce the risk of unauthorized access, confidential data exposure, and further exploitation of the identified weaknesses.

A follow-up security assessment should be conducted after remediation to verify that the vulnerabilities have been properly addressed.

## 📝 Conclusion

The Mediroza General Hospital web application penetration testing assessment provided an opportunity to evaluate how multiple security weaknesses can affect the confidentiality and protection of sensitive organizational information.

Conducted as part of the **Networkwalks B084 Cybersecurity Internship – Week 4 Capstone Project**, the assessment identified seven security findings involving SQL injection, authentication bypass, unauthorized document access, weak PDF password protection, metadata disclosure, and exposed database backups.

The most significant discovery was how weaknesses in the application's authentication and server configuration could contribute to the exposure of confidential patient, staff, and shareholder information.

Throughout the assessment, tools such as cURL, Firefox, QPDF, ExifTool, and John the Ripper were used to investigate, validate, and document the identified security issues.

Beyond identifying vulnerabilities, this project reinforced the importance of secure input handling, proper authentication and authorization, secure document management, and adequate server configuration.

It also demonstrated the value of a structured penetration testing process — from reconnaissance and vulnerability discovery to controlled validation, evidence collection, risk assessment, and remediation planning.

**Ultimately, the assessment strengthened my practical understanding of web application security and the importance of identifying vulnerabilities before malicious actors can exploit them.**

This project represents another step in my cybersecurity learning journey and my commitment to developing the technical skills required to identify, understand, and help prevent security threats.
