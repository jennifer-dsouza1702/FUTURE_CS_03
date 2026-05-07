# FUTURE_CS_03
API Security Risk Analysis
---

## Overview
This repository contains my API Security Risk Analysis report, 
completed as part of the Future Interns Cybersecurity Internship 
(Task 3). The analysis was performed on the JSONPlaceholder public 
test API using Node.js scripts in VS Code.

---

## Tools Used
- Node.js v22 + Axios library
- VS Code Terminal
- Browser DevTools
- OWASP API Security Top 10 (2023) as reference framework

---

## Scope
- Read-only testing only
- No exploitation or data modification
- Public/demo API only (JSONPlaceholder)
- Endpoints tested: /users, /users/:id, /posts, /posts/:id

---

## Methodology
1. Endpoint discovery and documentation review
2. Authentication check — tested all endpoints without any token
3. Response data review — checked for excessive data exposure
4. Security headers inspection
5. Rate limiting test — 10 rapid requests
6. IDOR test — accessed sequential user IDs
7. Input validation — tested invalid and edge case IDs

---

## Findings Summary

| # | Risk | Severity |
|---|------|----------|
| 1 | No authentication on endpoints | High |
| 2 | IDOR — broken object-level authorization | High |
| 3 | No rate limiting | Medium |
| 4 | Missing security headers | Medium |
| 5 | Inconsistent input validation | Low |

---

## Files in This Repository
- `API_Security_Risk_Analysis.pdf` — Full report
- `screenshots/` — Terminal output evidence (Figures 1–5)

---

## References
- OWASP API Security Top 10: https://owasp.org/API-Security/
- JSONPlaceholder: https://jsonplaceholder.typicode.com
- API Security Checklist: https://github.com/shieldfy/API-Security-Checklist
