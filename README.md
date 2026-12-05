# Mediroza General Hospital – Web Penetration Testing

**NetworkWalks Cybersecurity Training | Week 4 Practical Assignment**

## Project Overview

This project documents a web penetration-testing exercise conducted against the Mediroza General Hospital training environment as part of the NetworkWalks cybersecurity programme.

The purpose was to identify potential security weaknesses, examine exposed information, assess risks and recommend practical security improvements.

## Objectives

- Perform basic reconnaissance and information gathering.
- Examine the website for potential security weaknesses.
- Investigate exposed files and database backup information.
- Assess the possible impact of information disclosure.
- Document findings and recommend security improvements.

## Scope

The assessment focused on the Mediroza General Hospital training website and the materials made available for the Week 4 practical assignment.

Testing was conducted for educational purposes within the authorised training environment.

## Methodology

The assessment followed these general stages:

1. **Reconnaissance:** Gather information about the target environment.
2. **Website Enumeration:** Examine accessible website resources and functionality.
3. **Security Testing:** Investigate potential weaknesses in the application.
4. **File Analysis:** Examine available documents, metadata and backup files.
5. **Risk Assessment:** Consider the potential impact of identified security issues.
6. **Reporting:** Document findings and provide recommendations.

## Tools Used

Add only the tools you actually used during your assessment.

Examples include:

- WHOIS – Domain information gathering.
- NSLookup – DNS information gathering.
- DNSRecon – DNS enumeration.
- WhatWeb – Website technology identification.
- WAFW00F – Web application firewall detection.
- cURL – HTTP request testing.
- PDF analysis tools – Document and metadata inspection.
- Browser developer tools – Website inspection.

## Key Findings

### 1. Exposed Database Backup

A supplied SQL backup file contained information relating to:

- 30 staff records.
- 10 shareholder records.
- Employee details and salary information.
- Shareholder information and ownership percentages.

**Risk:** Exposure of confidential organisational and personal information.

**Recommendation:** Restrict access to database backups, remove publicly accessible copies and apply appropriate access controls.

### 2. Additional Application Security Testing

Other areas investigated included:

- Website authentication and login security.
- Accessible PDF documents.
- PDF metadata.
- Potential information disclosure.

Only report a vulnerability as confirmed when supported by screenshots, testing results or other evidence.

## Security Recommendations

- Prevent public access to database backups.
- Apply strong authentication and password policies.
- Implement appropriate access controls.
- Remove unnecessary sensitive information from documents.
- Review PDF metadata before publishing documents.
- Keep website software and server components updated.
- Conduct regular vulnerability assessments.
- Monitor website activity and investigate suspicious requests.

## Repository Structure

```text
mediroza-web-penetration-testing/
│
├── README.md
│
├── report/
│   └── Mediroza_Penetration_Test_Report.pdf
│
├── evidence/
│   ├── reconnaissance.png
│   ├── website-enumeration.png
│   ├── login-testing.png
│   ├── pdf-analysis.png
│   ├── metadata-analysis.png
│   └── database-backup.png
│
└── findings/
    └── security-findings.md
```

Replace the example filenames with your actual files. Do not include evidence files that you did not collect.

## Learning Outcomes

Through this practical exercise, I gained experience in:

- Understanding the penetration-testing process.
- Performing basic reconnaissance and enumeration.
- Investigating exposed files and information.
- Analysing SQL database backup contents.
- Identifying potential information disclosure risks.
- Documenting security findings.
- Developing recommendations to improve security.

## Disclaimer

This project was completed for educational purposes as part of NetworkWalks cybersecurity training.

Testing was limited to the authorised training environment.

**Sensitive information has been excluded from this repository.** Do not upload raw database backups, personal identification numbers, employee contact details, salary records or other confidential information.

## Author

**Cybersecurity Student**  
NetworkWalks – Week 4 Practical Assignment

**Project:** Mediroza General Hospital Web Penetration Testing
