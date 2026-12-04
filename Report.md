Website Penetration Testing Report

Project: Week 4 – Website Penetration Testing
Training Programme: NetworkWALKS
Batch: B084M
Assessment Type: Educational Penetration Testing Exercise
Prepared by: Akondip Jerry Ebai
Date: Friday 4th December 2026


1. Introduction

This report presents the activities and findings from a website penetration-testing exercise carried out as part of the NetworkWALKS Cybersecurity Training Programme.

The purpose of the exercise was to understand how weaknesses in a web application, file protection, and server configuration could expose sensitive information.

The assessment followed a sequence of activities, beginning with reconnaissance and initial access testing, followed by PDF password-security testing, metadata analysis, and the identification of an exposed backup directory.

The exercise helped demonstrate how separate security weaknesses can be connected and how they may contribute to a larger security risk.

2. Objectives

The main objectives of the assessment were to:

1. Perform reconnaissance to identify publicly discoverable website information and directories.
2. Examine the login functionality for weaknesses such as username enumeration and SQL injection.
3. Understand the security of password-protected PDF documents.
4. Examine document metadata for information that could reveal internal details.
5. Identify risks associated with exposed directories and database backup files.
6. Document the findings and provide appropriate security recommendations.

3. Scope of Assessment

The assessment focused on the authorised training environment and the website components included in the Week 4 practical exercise.

The areas examined included:

- Publicly accessible website information.
- Patient portal login functionality.
- Password-protected PDF documents provided through the exercise.
- PDF metadata.
- Server directory configuration.
- Exposure of database backup files.

The exercise was conducted for educational purposes within the scope authorised by the training programme.

4. Methodology

The assessment followed a structured approach based on the four milestones provided in the training exercise.

4.1 Reconnaissance and Initial Access

The first stage involved gathering information about the website and identifying directories that could provide useful information for the assessment.

The website's "robots.txt" file was examined because it can contain directory paths that search engines are instructed not to index.

The identified login area was then examined to understand how the application responded to different login inputs.

Username enumeration and SQL injection weaknesses were investigated as part of the authorised lab exercise.

Reason for this approach: Reconnaissance helps identify possible entry points before further testing. Examining login behaviour helps determine whether the application reveals account information or handles user input insecurely.

4.2 PDF Password-Security Assessment

The second stage focused on the password protection applied to PDF documents supplied in the exercise.

PDF hashes were extracted using the NetworkWALKS Hash Calculator. Password-recovery tools and wordlists were then used in the training exercise to assess whether the document passwords were sufficiently strong.

An unlocked copy of a document was prepared for the next stage of analysis.

Reason for this approach: Extracting a hash allows password-strength testing without directly changing the original protected document. This exercise demonstrated why common or predictable passwords provide weak protection.

4.3 Deep Reconnaissance and Metadata Analysis

The third stage involved examining document metadata using ExifTool.

Metadata can contain information such as an author's name, software details, and comments. In the training exercise, metadata provided a clue about a potentially forgotten backup directory.

This clue was compared with information identified during the earlier reconnaissance stage.

The exercise also examined the risk created by directory listing and publicly exposed backup files.

Reason for this approach: Files can contain information that is not immediately visible when opened normally. Metadata analysis can reveal internal information, while reviewing directory configuration helps identify files that should not be publicly accessible.

4.4 Reporting and Remediation

The final stage involved organising the identified vulnerabilities, assessing their severity, and proposing security recommendations.

The purpose was to communicate the risks clearly and explain how the identified weaknesses could be addressed.

5. Findings and Vulnerability Analysis

The following findings are based on the results documented in the training solution. The descriptions below are generalised for this learning report.

5.1 Username Enumeration

Description:
The login application returned different error messages depending on whether the username existed. This behaviour could allow an unauthorised person to identify valid user accounts.

Potential Impact:
An attacker could use the information to identify valid usernames and make further attempts against those accounts.

Risk Severity: Medium

Recommendation:
Use a consistent login error message for incorrect usernames and passwords. Avoid revealing whether an account exists.

5.2 SQL Injection

Description:
The login functionality was found to handle user input insecurely. The training exercise demonstrated that this weakness could affect the application's database query and allow the login process to be bypassed.

Potential Impact:
SQL injection can expose or manipulate database information and may allow unauthorised access to application functions or data.

Risk Severity: Critical

Recommendation:
Use prepared statements and parameterised queries. Validate input appropriately and avoid constructing database queries by directly combining them with user input.

5.3 Inadequate Protection of PDF Documents

Description:
The exercise showed that PDF documents available through the portal were protected by passwords, but the surrounding access controls and password strength required further examination.

Potential Impact:
If document access controls are weak, confidential documents may be exposed to people who should not have access to them.

Risk Severity: High

Recommendation:
Apply proper access controls to sensitive documents. Store them outside publicly accessible web directories where possible and use strong, unique passwords where password protection is required.

5.4 Weak PDF Passwords

Description:
The password-security exercise demonstrated that some PDF passwords could be recovered using wordlists. This indicated that the passwords were predictable.

Potential Impact:
Unauthorised individuals who obtain the protected files may be able to recover their passwords and access their contents.

Risk Severity: High

Recommendation:
Use strong, unique passwords that are not based on common words or predictable patterns. Review how sensitive documents are protected and distributed.

5.5 Sensitive PDF Metadata

Description:
Metadata analysis revealed internal information within a PDF document, including author-related information and a comment referring to a backup location.

Potential Impact:
Metadata may reveal internal names, technical details, or information about the organisation's systems. Such information could assist further reconnaissance.

Risk Severity: Medium

Recommendation:
Review and remove unnecessary metadata from documents before distributing them externally.

5.6 Exposed Backup Directory

Description:
The exercise identified a backup directory where directory listing was enabled. This configuration allowed the contents of the directory to be viewed.

Potential Impact:
Exposed directories may reveal backup files and other resources that were not intended for public access.

Risk Severity: Critical

Recommendation:
Disable directory listing on web servers. Remove old backup files from public web directories and store backups in secure locations with restricted access.

5.7 Exposure of Confidential Database Information

Description:
The training solution demonstrated that a database backup file was accessible through the exposed directory. The backup contained confidential organisational information.

Potential Impact:
Exposure of database backups can lead to unauthorised disclosure of sensitive records and other confidential information.

Risk Severity: Critical

Recommendation:
Never store database backups in publicly accessible web directories. Restrict access to backup files, remove unnecessary copies, and protect stored backups appropriately.

6. Overall Security Assessment

The exercise demonstrated how multiple weaknesses can combine to create a serious security problem.

The most significant risks identified in the training solution were SQL injection, an exposed backup directory, and the exposure of confidential database information. Other findings included username enumeration, weak PDF passwords, inadequate document protection, and sensitive metadata.

The findings show why web application security should not focus on only one component. Login functionality, document protection, metadata, and server configuration all contribute to the overall security of a system.

7. Conclusion

The Week 4 penetration-testing exercise provided practical experience in website reconnaissance, identifying web application weaknesses, examining PDF password protection, analysing metadata, and understanding the risks associated with exposed backup files.

It also demonstrated the importance of documenting vulnerabilities, explaining their potential impact, assigning appropriate severity levels, and recommending corrective measures.

Overall, the exercise strengthened my understanding of how different security weaknesses can be connected and how a structured penetration-testing process can help organisations identify and address security risks.

8. Acknowledgements

I would like to appreciate Sir Waqas Karim (CCEI) and the NetworkWALKS team for providing the training materials, guidance, and practical exercises that supported this learning experience.

Security and Privacy Note: This report is a learning document based on an authorised training exercise. Sensitive files, credentials, personal information, and confidential database records have intentionally been excluded.
