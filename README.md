# FUTURE_CS_03 — API Security Risk Analysis

**Intern:** MADHUPRIYA
**CIN ID:** FIT/JUN26/CS9330
**Organisation:** Future Interns
**Track:** Cyber Security — Task 3

## Task Overview
API Security Risk Analysis following the OWASP API 
Security Top 10 framework. Tested using Kali Linux 
with curl on JSONPlaceholder public test API.

## Findings Summary
| # | Vulnerability | OWASP Ref | Risk |
|---|--------------|-----------|------|
| 1 | Broken Authentication | API2 | 🔴 HIGH |
| 2 | Broken Object Level Authorization | API1 | 🔴 HIGH |
| 3 | Mass Assignment | API6 | 🔴 HIGH |
| 4 | Excessive Data Exposure | API3 | 🟠 MEDIUM |
| 5 | Missing Rate Limiting | API4 | 🟠 MEDIUM |
| 6 | Missing Security Headers | API8 | 🟠 MEDIUM |
| 7 | Technology Stack Disclosure | API8 | 🟡 LOW |
| 8 | Improper Error Handling | API8 | 🟡 LOW |

## Tools Used
- Kali Linux (WSL on Windows)
- curl — HTTP request testing
- OWASP API Security Top 10 framework

## Files
- API_Security_Risk_Analysis_MADHUPRIYA.docx
- screenshots/
