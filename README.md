# PENETRATION TESTING REPORT
### Mediroza General Hospital — Web Application VAPT

**W4-PM-FINAL | CYBERSECURITY & ETHICAL HACKING | NETWORKWALKS**

---

## Report Information

| Item | Details |
|---|---|
| Penetration Tester | [Your name] |
| Batch | [Your batch] |
| Assessment Dates | November 24–27, 2026 |
| Module | Week 4 — Mediroza |
| Target | Mediroza General Hospital training website |
| Environment | Windows, Oracle VirtualBox, Kali Linux |
| Assessment Type | Black-box web application penetration testing |
| Authorization | Instructor-assigned training exercise, as stated by the tester |
| Classification | Restricted training evidence |
| Status | Report prepared; limitations noted below |

---

# 1. Liability Disclaimer

This report documents my cybersecurity training activities for the NetworkWalks Week 4 Mediroza project. The assessment is intended for the authorized training environment only. Sensitive information is redacted in the evidence copies, and original records should remain private. The detailed rules of engagement were not available for independent review.

# 2. Introduction

The purpose of this project was to assess the security of the Mediroza web application, retrieve the three assigned encrypted laboratory reports, evaluate their password protection, investigate information disclosure, and document the results. I used reconnaissance and document analysis tools to gather evidence and identify weaknesses.

## 2.1 Project Milestones

| Milestone | Assignment objective | Evidence status |
|---|---|---|
| M1 — Initial Access | Retrieve three confidential patient PDF lab reports | Dashboard and three reports evidenced; login method not documented |
| M2 — Data Extraction | Crack the encryption on all three retrieved files | All three files opened; password recovery evidenced |
| M3 — Attack (Cracking) | Find staff salaries and shareholder details | Staff backup content evidenced; shareholder records not independently shown |
| M4 — Pentest Report | Write a professional penetration testing report | This report |

# 3. Tools Used

| Tool | Purpose |
|---|---|
| Oracle VirtualBox | Runs the Kali Linux virtual machine |
| Kali Linux | Operating system used for assessment |
| Curl | Retrieves HTTP response headers |
| WAFW00F | Identifies WAF signatures |
| DNSRecon | DNS enumeration attempt |
| WhatWeb | Website technology fingerprinting |
| WHOIS | Domain registration lookup attempt |
| theHarvester | Public information gathering |
| Web browser | Dashboard and directory inspection |
| NetworkWalks Password Cracker | Offline PDF password recovery exercise |
| PDF X | Verification that PDF reports could be opened |
| QPDF | PDF decryption with recovered passwords, as reported in the testing notes |
| ExifTool | PDF metadata extraction |

# 4. Activities Performed

## 4.1 Footprinting & Reconnaissance

The following screenshots document the reconnaissance phase, including unsuccessful attempts.

#### Figure 1. HTTP header reconnaissance

![Figure 1: HTTP header reconnaissance](screenshots/01-curl-headers.png)

curl returned HTTP 200 and identified LiteSpeed. Several common security headers are absent from this captured response; this does not establish site-wide absence.

#### Figure 2. WAF identification

![Figure 2: WAF identification](screenshots/02-wafw00f.png)

WAFW00F v2.4.2 identified signatures associated with LiteSpeed WAF after two requests. This is a fingerprint, not proof of a vulnerability.

#### Figure 3. DNSRecon attempt

![Figure 3: DNSRecon attempt](screenshots/03-dnsrecon-attempt.png)

DNSRecon failed to resolve the supplied input because a URL scheme was included rather than a bare domain. No DNS enumeration result was established.

#### Figure 4. WhatWeb technology fingerprint

![Figure 4: WhatWeb technology fingerprint](screenshots/04-whatweb.png)

WhatWeb returned HTTP 403 and identified LiteSpeed and an IP address. Fingerprinting of the application itself was limited by the forbidden response.

#### Figure 5. WHOIS attempt

![Figure 5: WHOIS attempt](screenshots/05-whois-attempt.png)

WHOIS returned an error because a URL was supplied instead of a domain name. Registration details were not obtained.

#### Figure 6. Passive OSINT using theHarvester

![Figure 6: Passive OSINT using theHarvester](screenshots/06-theharvester.png)

The crt.sh search returned no IPs, emails, people or hosts. This is a negative result for that source, not proof that no public records exist.

## 4.2 M1 — Initial Access

The patient dashboard shows three encrypted reports available for download. The initial authentication method is not established by these images.

#### Figure 7. Patient dashboard access

![Figure 7: Patient dashboard access](screenshots/07-patient-dashboard.png)

The dashboard displays three downloadable encrypted reports. Access is demonstrated, but the means of initial authentication is not documented here.

## 4.3 M2 — Data Extraction

The training password recovery tool reported three matches, and the PDF viewer showed all three documents opened.

#### Figure 8. Report 1 password recovery

![Figure 8: Report 1 password recovery](screenshots/08-report1-password-recovery.png)

The built-in 100-entry dictionary reported a match on its first candidate, demonstrating weak password selection for the associated file. Password and any hash are redacted.

#### Figure 9. Report 1 password prompt

![Figure 9: Report 1 password prompt](screenshots/09-report1-password-prompt.png)

The PDF viewer prompted for a document password. The entered value is redacted.

#### Figure 10. Report 1 opened

![Figure 10: Report 1 opened](screenshots/10-report1-opened.png)

The first report was displayed successfully in the PDF viewer. Clinical and identifying content is redacted.

#### Figure 11. Second dictionary match

![Figure 11: Second dictionary match](screenshots/11-second-password-match.png)

The built-in wordlist reported a match after two candidates. Password and hash are redacted. The file association is inferred from the screenshot sequence.

#### Figure 12. Report 2 opened

![Figure 12: Report 2 opened](screenshots/12-report2-opened.png)

The second report was displayed in the PDF viewer. Clinical and identifying content is redacted.

#### Figure 13. Dictionary exhaustion

![Figure 13: Dictionary exhaustion](screenshots/13-dictionary-exhaustion.png)

The built-in list exhausted all 100 entries without a match. This demonstrates the limitation of a small dictionary, not immunity to password recovery.

#### Figure 14. Extended dictionary password recovery

![Figure 14: Extended dictionary password recovery](screenshots/14-extended-dictionary-match.png)

A larger wordlist reported a match after 72,203 attempts. The password and candidate log are redacted. Association with Report 3 is inferred from the sequence.

#### Figure 15. Report 3 opened

![Figure 15: Report 3 opened](screenshots/15-report3-opened.png)

The third report was displayed in the viewer. Clinical and identifying content is redacted.

### PDF Metadata Analysis

ExifTool was used to inspect the decrypted files. Report 3 contained an internal backup-location comment.

#### Figure 16. Report 1 metadata

![Figure 16: Report 1 metadata](screenshots/16-report1-metadata.png)

ExifTool displayed the author, creator, producer and document properties. No backup-related comment is shown. Patient title is redacted.

#### Figure 17. Report 2 metadata

![Figure 17: Report 2 metadata](screenshots/17-report2-metadata.png)

ExifTool displayed metadata for the decrypted second report. No backup-related comment is shown. Patient title is redacted.

#### Figure 18. Report 3 metadata and internal comment

![Figure 18: Report 3 metadata and internal comment](screenshots/18-report3-metadata.png)

ExifTool displayed an internal author identifier and a comment referencing a legacy backup directory. This establishes sensitive metadata disclosure. Patient title and internal path are redacted.

## 4.4 M3 — Attack (Cracking): Legacy Backup Exposure

The screenshots show an exposed directory index and readable SQL backup content. Sensitive records are not reproduced.

#### Figure 19. Legacy directory listing

![Figure 19: Legacy directory listing](screenshots/19-legacy-directory-listing.png)

The browser displayed an index page containing an SQL backup file. The exact location and filename are redacted. The screenshot shows directory listing exposure, but does not establish whether authentication was required.

#### Figure 20. Exposed SQL database backup

![Figure 20: Exposed SQL database backup](screenshots/20-database-backup-exposure.png)

The browser displayed an SQL backup including a staff table definition and inserted records. The records, exact URL and filename are redacted. Staff salary and identifiers are among the exposed fields; shareholder rows are not visible in this screenshot.

## 4.5 M4 — Penetration Testing Report

I organized the collected evidence into findings, assessed the potential impact, and prepared recommendations for the client. The following risk ratings are qualitative and provisional, not calculated CVSS scores.

# 5. Risk Analysis and Impact

| # | Finding | Risk | Potential impact | Evidence |
|---|---|---|---|---|
| 1 | Weak PDF passwords | High | Confidential reports can be opened using readily guessable passwords | Figures 8–15 |
| 2 | Sensitive PDF metadata | Medium | Internal infrastructure details are disclosed | Figure 18 |
| 3 | Directory listing enabled | Medium | Internal file listings are visible | Figure 19 |
| 4 | Accessible database backup | High | Staff identifiers and salary information may be exposed | Figure 20 |
| 5 | Missing security headers in captured response | Low–Medium | Browser-side protections may be reduced | Figure 1 |

# 6. Recommendations

- Use unique, randomly generated PDF passwords and modern encryption.
- Remove internal comments and unnecessary metadata before publishing documents.
- Disable directory indexing and store database backups outside web-accessible directories.
- Restrict backup access, review access logs, and investigate possible exposure.
- Verify application security headers and session protections across relevant routes.

# 7. Conclusion

Through this project, I learned that security weaknesses are not limited to login forms. Weak document passwords, hidden metadata, and legacy backup storage can also expose confidential information. My evidence shows that the three reports were retrieved and opened, and that staff backup content was visible. The screenshots do not establish the initial login method, whether the backup was accessible without authentication, or the complete shareholder records. These limitations are retained rather than claiming unsupported results.

# 8. Evidence Collected

All 20 numbered screenshots are referenced in Section 4 and stored in the `screenshots/` folder. The images are redacted copies; original evidence should be retained privately. The report does not reproduce passwords, patient records or confidential staff data.

| Figure | Evidence file |
|---|---|
| 1 | `01-curl-headers.png` |
| 2 | `02-wafw00f.png` |
| 3 | `03-dnsrecon-attempt.png` |
| 4 | `04-whatweb.png` |
| 5 | `05-whois-attempt.png` |
| 6 | `06-theharvester.png` |
| 7 | `07-patient-dashboard.png` |
| 8 | `08-report1-password-recovery.png` |
| 9 | `09-report1-password-prompt.png` |
| 10 | `10-report1-opened.png` |
| 11 | `11-second-password-match.png` |
| 12 | `12-report2-opened.png` |
| 13 | `13-dictionary-exhaustion.png` |
| 14 | `14-extended-dictionary-match.png` |
| 15 | `15-report3-opened.png` |
| 16 | `16-report1-metadata.png` |
| 17 | `17-report2-metadata.png` |
| 18 | `18-report3-metadata.png` |
| 19 | `19-legacy-directory-listing.png` |
| 20 | `20-database-backup-exposure.png` |
