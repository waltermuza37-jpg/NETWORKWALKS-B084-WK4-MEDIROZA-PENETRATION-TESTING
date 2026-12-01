# NETWORKWALKS-B084-WK4-MEDIROZA-PENETRATION-TESTING
Networkwalks B084 Week 4 – Mediroza Hospital penetration testing, SQL injection, vulnerability assessment and security reporting using Kali Linux.


# WEEK 4 – MEDIROZA GENERAL HOSPITAL
## Penetration Testing Report

**Assessment:** Networkwalks Cybersecurity Internship – B084  
**Target:** medirozahospital.com  
**Assessment environment:** Kali Linux  
**Assessment period:** November 2026  
**Author:** Murambiwa Walter Muzanenhamo 
**Classification:** Confidential – Training Assessment

---

## 1. Executive Summary

A penetration-testing assessment was conducted against the Mediroza General Hospital web application as part of the Networkwalks Cybersecurity Internship B084 programme. Written permission for the assessment was granted.

The assessment identified weaknesses involving information disclosure, exposed confidential database records, weak protection of encrypted patient reports, and SQL injection in the patient login functionality.

The investigation established that:

- Public directory listings exposed application files and directory structures.
- Three encrypted patient pathology reports were recovered through password-cracking techniques. All three were successfully decrypted.
- A publicly accessible SQL database backup exposed employee salary information and shareholder records.
- SQL injection testing against the patient login endpoint produced behaviour consistent with authentication bypass, allowing access to the patient report listing without valid credentials.
- The application disclosed MySQL database error information in response to specially crafted input.

These findings demonstrate weaknesses in access control, sensitive data protection, database security and information disclosure.

**Overall assessment:** High risk.

## 2. Scope and Methodology

### 2.1 Scope

The assessment focused on the authorised Mediroza General Hospital web application:

- Target domain: `medirozahospital.com`
- Patient portal and login functionality
- Publicly accessible directories and files
- Patient pathology report protection
- Database backup exposure
- SQL injection testing

Testing was limited to the authorised training engagement.

### 2.2 Methodology

The assessment followed a structured penetration-testing approach:

1. Reconnaissance and information gathering.
2. Identification and examination of exposed resources.
3. Retrieval and analysis of encrypted patient reports.
4. Confidential database exposure analysis.
5. SQL injection testing.
6. Evidence collection, risk assessment and remediation recommendations.

### 2.3 Tools Used

- Kali Linux
- Web browser
- `curl`
- `grep`
- `cat`
- `find`
- `awk`
- Networkwalks Hash Calculator
- Networkwalks Password Cracker
- Online PDF Hash Extractor
- John the Ripper (JTR)

## 3. Findings and Proof of Exploitation

### Finding 1: Public Directory Listing

**Affected locations:**
- `/patient/`
- `/staff/`

**Description:**

Directory browsing was enabled on parts of the web application. Requests to the patient and staff directories returned HTTP 200 responses and displayed directory contents.

The patient directory listing revealed application resources, including:

- `reports/`
- `download.php`
- `login.php`
- `logout.php`
- `portal.php`
- `error_log`

The staff directory listing also exposed its login application file.

Although the reports subdirectory returned HTTP 403 during testing, the parent directory listing disclosed application structure and resource names.

**Evidence:**
- `old-directory-listing.txt`
- `patient-directory-listing.txt`
- `staff-directory-listing.txt`

**Impact:**

An attacker could use exposed directory structures and filenames to identify application functionality and plan further attacks.

The presence of an error-log filename was observed; the contents of that log were not retrieved.

**Risk rating:** Medium.

### Finding 2: Recovery of Encrypted Patient Reports

**Affected functionality:** Patient pathology report files.

**Description:**

Three encrypted patient pathology reports were identified through the patient portal investigation.

Password-recovery techniques were applied to the encrypted PDF files.

The following results were achieved:

| Report | Recovery tools | Result |
|---|---|---|
| Patient Report 1 | Networkwalks Hash Calculator and Password Cracker | Successfully decrypted |
| Patient Report 2 | Networkwalks Hash Calculator and Password Cracker | Successfully decrypted |
| Patient Report 3 | Online PDF Hash Extractor and John the Ripper (JTR) | Successfully decrypted |

All three reports were successfully decrypted and their contents examined.

**Impact:**

Successful recovery exposed confidential pathology report information, demonstrating that the PDF password protection could be defeated using the recovery methods applied during the assessment.

The exposure of medical information presents a serious confidentiality risk.

**Risk rating:** High.

### Finding 3: Publicly Accessible Database Backup

**Affected resource:** `mediroza_db_backup_2019.sql`

**Description:**

A publicly accessible SQL database backup was discovered through directory reconnaissance.

The backup was retrieved without authentication.

The HTTP response confirmed:

- HTTP status: 200
- Content type: `text/x-sql`
- Downloaded size: 6,346 bytes
- Server: LiteSpeed

The database backup contained staff and shareholder records.

#### Employee salary analysis

The staff table contained 30 employee records.

| Metric | Result |
|---|---:|
| Employee records | 30 |
| Total monthly payroll represented | R2,027,000 |
| Average monthly salary | R67,566.67 |
| Lowest monthly salary | R19,000 |
| Highest monthly salary | R160,000 |

These figures represent the records in the discovered backup and do not establish the hospital's current payroll.

#### Shareholder analysis

The shareholders table contained 10 records.

| Metric | Result |
|---|---:|
| Shareholder records | 10 |
| Total shares represented | 1,000,000 |
| Combined ownership | 100% |
| Largest individual holding | 18% |
| Smallest individual holding | 4% |
| Ordinary shareholding | 88% |
| Preferential shareholding | 12% |

The backup contained confidential employee and shareholder information. Personal identifiers and individual names are excluded from this report.

**Evidence:**
- `old-directory-listing.txt`
- `M3-E04-salary-analysis.txt`
- `M3-E05-shareholder-analysis.txt`
- `M3-E06-http-retrieval.txt`
- `M3-E07-individual-salary-schedule.txt`
- `M3-E08-individual-shareholder-schedule.txt`
- `M3-Evidence-Register.txt`
- `M3-E06-http-retrieval.png`

**Impact:**

An unauthorised party could retrieve confidential organisational information, including employee salaries, shareholder ownership details and personal information stored in the database.

**Risk rating:** High.

### Finding 4: SQL Injection – Patient Login Authentication Bypass

**Affected endpoint:**

`https://medirozahospital.com/patient/login.php`

**Description:**

SQL injection testing was performed against the patient login functionality.

A specially crafted username input was submitted:

`admin'-- -`

The password field contained an arbitrary value.

The application returned the patient portal reports page instead of the normal login page.

The resulting page displayed three pathology report entries.

Ordinary unauthenticated requests to patient portal resources redirected users to the login page. This contrast supports the conclusion that the injected login request bypassed the normal authentication process.

**Proof of exploitation:**

The successful test produced the following page elements:

- My Reports
- My lab reports
- Three pathology report entries

A screenshot of the resulting page was preserved.

**Evidence:**
- `M4-E01-login-bypass-test.txt`
- `M4-E02-patient-report-listing.png`
- `M4-E03-successful-login-bypass.txt`
- `M4-Evidence-Register.txt`

**Impact:**

An attacker could potentially bypass authentication and access patient portal resources without legitimate credentials.

This creates a significant risk to patient confidentiality and application access control.

**Risk rating:** High.

### Finding 5: SQL Error Disclosure

**Affected endpoint:**

`https://medirozahospital.com/patient/login.php`

**Description:**

A second SQL injection test used the input:

`' OR '1'='1`

The application returned a MySQL syntax error referencing `mysqli_query()`.

The error disclosed database implementation details in the application response.

The test did not produce a successful authentication bypass.

**Evidence:**
- `M4-E04-sql-error-disclosure.txt`
- `M4-Evidence-Register.txt`

**Impact:**

Database error disclosure can assist attackers in understanding the underlying database technology and refining further injection attempts.

**Risk rating:** Medium.

## 4. Risk Rating

The following ratings reflect the demonstrated impact and evidence collected during the assessment.

| Finding | Risk |
|---|---|
| Public directory listing | Medium |
| Encrypted patient report recovery | High |
| Public database backup exposure | High |
| SQL injection authentication bypass | High |
| SQL error disclosure | Medium |

**Overall risk: HIGH**

The most significant concerns are the publicly accessible database backup, successful recovery of confidential patient reports, and SQL injection affecting patient portal authentication.

## 5. Recommendations and Remediation

### 5.1 Disable Public Directory Listing

- Disable directory browsing on the web server.
- Restrict access to sensitive application directories.
- Remove unnecessary files and backups from public web directories.
- Review web server configuration for both patient and staff directories.

### 5.2 Strengthen Patient Report Protection

- Use strong encryption for confidential PDF documents.
- Enforce strong, unique passwords for protected reports.
- Avoid relying on easily recoverable PDF passwords as the primary security control.
- Implement authenticated, authorised report access.
- Consider storing sensitive documents outside the public web root.

### 5.3 Protect Database Backups

- Remove database backups from publicly accessible directories.
- Store backups in restricted locations.
- Encrypt backups at rest.
- Apply strict access controls to backup files.
- Establish a backup retention and secure disposal policy.
- Review whether exposed information requires a data-breach response.

### 5.4 Prevent SQL Injection

- Replace dynamically constructed SQL queries with parameterised queries or prepared statements.
- Validate input on the server side.
- Avoid building SQL statements directly from user-controlled input.
- Apply least-privilege database permissions.
- Conduct security testing of authentication functionality after remediation.

### 5.5 Prevent Database Error Disclosure

- Disable detailed database errors in production responses.
- Display generic error messages to users.
- Store technical error details securely in server-side logs.
- Restrict access to application logs.

### 5.6 Strengthen Authentication and Monitoring

- Implement secure session management.
- Apply appropriate login rate limiting.
- Monitor suspicious authentication attempts.
- Review access logs for unusual activity.
- Conduct regular vulnerability assessments and penetration tests.

## 6. Conclusion

The Week 4 penetration-testing assessment identified several security weaknesses in the Mediroza General Hospital web application.

The investigation demonstrated that publicly accessible resources exposed internal application structure and confidential database records. Three encrypted patient pathology reports were successfully decrypted using password-recovery techniques.

Most importantly, SQL injection testing produced behaviour consistent with authentication bypass in the patient portal, demonstrating a serious weakness in the application's authentication controls.

The identified issues could compromise patient confidentiality, employee privacy and organisational information.

It is strongly recommended that the organisation prioritise remediation of the SQL injection vulnerability and public database backup exposure, followed by improvements to patient document protection, directory access controls and application error handling.

**Final Assessment: HIGH RISK**

---

## Evidence Handling Notice

This report intentionally excludes patient names, patient identification numbers, medical results, employee personal identifiers and individual shareholder names.

Original evidence files contain confidential information and should remain in restricted storage. Any version submitted for external review should be appropriately redacted.

**END OF REPORT**
