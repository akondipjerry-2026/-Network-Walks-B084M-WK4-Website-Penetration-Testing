
Week 4 Penetration Testing Report

1. Introduction

This report documents the findings from the NetworkWALKS Week 4 website penetration-testing exercise.

The assessment focused on identifying website security weaknesses, examining their potential impact and understanding how multiple vulnerabilities can connect to expose sensitive information.

2. Assessment Objectives

The main objectives were to:

1. Examine the website's publicly discoverable structure.
2. Assess authentication security.
3. Understand SQL injection vulnerabilities.
4. Examine the security of password-protected PDF documents.
5. Inspect document metadata.
6. Identify risks associated with exposed directories and database backups.
7. Recommend appropriate security improvements.

3. Methodology

The assessment followed four milestones:

3.1 Initial Access and Reconnaissance

This stage involved examining publicly available website information, locating the login interface and evaluating authentication weaknesses.

The exercise covered username enumeration and SQL injection risks.

3.2 PDF Security Analysis

This stage focused on PDF hash extraction and password recovery using wordlists.

It also involved using "qpdf" to create an unlocked PDF copy for further examination.

3.3 Deep Reconnaissance

This stage involved inspecting document metadata with ExifTool and examining the security implications of publicly accessible directories and database backups.

3.4 Reporting

The final stage involved documenting the identified weaknesses, assessing their potential impact and preparing security recommendations.

4. Summary of Findings

The following findings were identified in the training exercise:

No.| Identified Vulnerability| Risk Level
1| Username enumeration| Medium
2| SQL injection affecting login authentication| Critical
3| Unauthorised exposure of protected PDF reports| High
4| Weak PDF passwords| High
5| Sensitive information in PDF metadata| Medium
6| Exposed backup directory and directory listing| Critical
7| Confidential information exposed through a database backup| Critical

5. Potential Security Impact

The identified weaknesses demonstrated several potential security consequences:

1. Authentication weaknesses can expose account information and undermine access controls.
2. SQL injection can compromise the security of database-backed applications.
3. Weak document passwords can make protected files vulnerable to password recovery attempts.
4. Document metadata can unintentionally reveal internal information.
5. Publicly accessible backup files can expose confidential organisational records.
6. Multiple weaknesses can combine to create a much greater security risk than individual findings suggest.

6. Security Recommendations

The following measures are recommended:

No.| Vulnerability| Recommended Remediation
1| Username enumeration| Use consistent authentication error messages.
2| SQL injection| Implement parameterised queries and prepared statements.
3| PDF exposure| Enforce proper document access controls.
4| Weak PDF passwords| Use strong, unique passwords and appropriate encryption.
5| Metadata exposure| Remove unnecessary metadata before distributing documents.
6| Directory listing| Disable directory listing and remove unnecessary public files.
7| Database backup exposure| Store backups outside publicly accessible directories and restrict access.

7. Conclusion

The Week 4 exercise demonstrated how weaknesses in authentication, document security, metadata handling and server configuration can connect to create serious security exposures.

It also reinforced the importance of structured reconnaissance, vulnerability assessment, risk analysis and clear reporting in penetration testing.

The exercise provided practical exposure to several cybersecurity tools and techniques while highlighting the importance of protecting sensitive information.

8. Learning Outcome

This project strengthened my understanding of how to approach a website penetration-testing assessment systematically, identify security weaknesses, evaluate their potential impact and recommend appropriate remediation measures.

Training: NetworkWALKS
Batch: B084M
Week: 4

9. Acknowledgements

Special thanks to Sir Waqas Karim (CCEI) and the NetworkWALKS team for their guidance and practical cybersecurity training.

---

Security Notice: This report is an educational summary. Confidential documents, patient information, passwords, personal records and database contents are intentionally excluded. Testing must only be conducted with explicit authorisation.
