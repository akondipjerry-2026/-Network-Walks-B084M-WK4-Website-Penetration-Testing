Week 4 Project: Website Penetration Testing

Training: NetworkWALKS
Batch: B084M
Week: 4
Project Focus: Website Penetration Testing

1. Project Overview

This project involved a practical website penetration-testing exercise focused on identifying security weaknesses and understanding how vulnerabilities can expose sensitive information.

The assessment followed four main milestones, starting with initial reconnaissance and authentication testing, followed by PDF security analysis, deeper reconnaissance, and the preparation of a penetration-testing report.

2. Project Objectives

The main objectives of this project were to:

1. Understand the importance of reconnaissance during penetration testing.
2. Identify authentication weaknesses and username enumeration.
3. Understand SQL injection and its potential impact on website security.
4. Learn how PDF hashes are extracted and password recovery is performed using wordlists.
5. Examine PDF metadata using ExifTool.
6. Understand the risks associated with directory listing and exposed database backups.
7. Document security findings and recommend remediation measures.

3. Project Activities

3.1 Milestone 1: Initial Access and Reconnaissance

The first stage focused on website reconnaissance and examining publicly available information about the website's structure.

Activities included:

1. Inspecting the website's "robots.txt" file.
2. Identifying directory paths relevant to the assessment.
3. Locating the patient portal login page.
4. Studying username enumeration through differences in authentication responses.
5. Examining SQL injection as an authentication security weakness.
6. Understanding how authentication weaknesses can expose protected resources.

3.2 Milestone 2: PDF Security and Password Recovery

The second milestone focused on the security of PDF documents made available during the exercise.

Activities included:

1. Extracting PDF hashes using the NetworkWALKS Hash Calculator.
2. Understanding the role of wordlists in password recovery.
3. Attempting password recovery with the provided wordlists.
4. Learning about John the Ripper wordlists.
5. Using "qpdf" to create an unlocked copy of a password-protected PDF for further examination after password recovery.

3.3 Milestone 3: Deep Reconnaissance

This stage explored how information contained within documents and exposed server resources can reveal additional security weaknesses.

Activities included:

1. Inspecting PDF metadata using ExifTool.
2. Understanding how document metadata can reveal information about authorship and internal processes.
3. Connecting metadata clues with information discovered during initial reconnaissance.
4. Studying the risks of publicly accessible directories.
5. Examining how exposed database backups can reveal confidential organisational information.

3.4 Milestone 4: Penetration Testing Report

The final milestone involved bringing the findings together in a structured penetration-testing report.

The report covered the identified security weaknesses, their potential impact, and recommendations for improving the website's security.

4. Tools and Technologies

No.| Tool| Purpose
1| Linux Terminal| Command-line operations
2| Web Browser| Website inspection
3| NetworkWALKS Hash Calculator| PDF hash extraction
4| NetworkWALKS Password Cracker| Wordlist-based password recovery exercise
5| John the Ripper| Password recovery with wordlists
6| "qpdf"| PDF decryption
7| ExifTool| Metadata inspection
8| "wget"| File retrieval

5. Key Learning Outcomes

Through this project, I gained a better understanding of:

1. How reconnaissance helps identify potential security exposure.
2. How username enumeration can reveal information about user accounts.
3. How SQL injection can affect authentication security.
4. The relationship between PDF hash extraction and password recovery.
5. How document metadata can expose information that should not be publicly available.
6. Why directory listing and exposed database backups create serious security risks.
7. The importance of connecting individual findings when preparing a penetration-testing report.

6. Security Recommendations

The exercise highlighted several important security practices:

1. Use parameterised queries or prepared statements to prevent SQL injection.
2. Display consistent authentication error messages.
3. Enforce proper access controls for sensitive documents.
4. Use strong, unique passwords to protect encrypted files.
5. Remove unnecessary metadata from sensitive documents.
6. Disable public directory listing.
7. Store database backups outside publicly accessible web directories.
8. Restrict access to confidential organisational information.

7. Security and Privacy Notice

This repository documents an educational cybersecurity training exercise.

Sensitive documents, patient information, passwords, personal records, and confidential database contents are intentionally excluded.

Screenshots and other supporting materials should be reviewed and redacted before publication. All security testing must be performed only in environments where explicit authorisation has been granted.

8. Acknowledgements

Special thanks to Sir Waqas Karim (CCEI) and the NetworkWALKS team for their guidance and the opportunity to gain practical cybersecurity experience.
