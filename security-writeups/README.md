# Security Research Portfolio

Practical web application security research focused on how applications enforce identity, authorization, and business rules.

**Author:** Mahmoud — third-year Informatics Engineering student, Syrian Private University (SPU)
**Repository visibility:** Private. Nothing in this repository is cleared for public disclosure.

---

## About

I am a third-year Informatics Engineering student at Syrian Private University with a working interest in web application security. My research is hands-on: I map a workflow, identify where the application is supposed to enforce a trust boundary, and then test whether that boundary is enforced on the server rather than only in the browser.

Most of my work sits in areas where the interesting question is not "does this endpoint exist" but "what state does the server actually commit". That makes authentication, session handling, access control, and subscription logic the core of what I test. File upload and document rendering are a secondary focus because they combine parsing, storage, and browser execution in ways that are easy to get wrong.

I write up what I test, including the cases that turned out to be expected behavior or fell outside a program's scope. Negative results are part of the record here, not something to hide.

---

## Research focus

| Area | What I examine |
|---|---|
| Authentication security | OTP and verification flows, recovery tokens, MFA enrollment, registration state |
| Session management | Session-to-account binding, regeneration on privilege change, token lifecycle |
| Broken access control | Role boundaries, object ownership, tenant separation, privilege management APIs |
| Business logic | Subscription entitlements, quotas, workflow ordering, state transitions |
| API security | Server-side enforcement of rules that the UI presents as fixed |
| File upload and document processing | Validation, storage, preview isolation, active content in rendered documents |
| SaaS security testing | Multi-tenant models, team roles, invitation and entitlement flows |

---

## Methodology

My working method is described in [research-overview/methodology.md](research-overview/methodology.md), with the request/response side in [research-overview/testing-approach.md](research-overview/testing-approach.md).

The short version:

1. Map the workflow end to end before testing any single request.
2. Identify the security decision the server is supposed to make.
3. Test that decision with controlled accounts and owned objects.
4. Require a server-side state change as evidence, not a UI transition.
5. Re-test with negative controls before calling anything a finding.

A modified HTTP response that changes what the browser displays is not, by itself, evidence of a server-side authorization bypass. Several entries in this portfolio exist specifically to document that distinction.

---

## Portfolio navigation

| Section | Contents |
|---|---|
| [Research overview](research-overview/) | Methodology, testing approach, research focus, severity assessment |
| [Authentication](authentication/) | OTP verification, password recovery, registration, MFA enrollment |
| [Session management](session-management/) | Session rebinding, lifecycle, token validation |
| [Access control](access-control/) | Broken access control, role management, authorization testing |
| [Business logic](business-logic/) | Subscription limits, quota enforcement, workflow and state transitions |
| [File upload security](file-upload-security/) | PDF-rendered XSS, document processing, file validation |
| [Disclosure status](disclosure-status/) | Policy, confirmed findings, items under review, outcomes |

---

## Research record at a glance

| Status | Count |
|---|---|
| CONFIRMED | 0 |
| FIXED | 0 |
| UNDER REVIEW | 2 |
| SUBMITTED — UNCONFIRMED | 6 |
| NOT REPRODUCIBLE | 0 |
| NOT APPLICABLE | 2 |
| EXPECTED BEHAVIOR | 1 |
| DISCLOSURE NOT AUTHORIZED | 11 |

Eleven separate assessment records are held in this repository. None is currently classified as CONFIRMED. The full breakdown, including what each status means in practice, is in [disclosure-status/assessment-outcomes.md](disclosure-status/assessment-outcomes.md).

---

## Responsible disclosure

Reports in this repository are sanitized research records. They are published here only after a disclosure review, and the default state is private.

What is deliberately excluded:

- Organization, customer, and product names.
- Production domains, endpoints, and internal identifiers.
- Request captures, tokens, cookies, session values, and personal data.
- Working exploit payloads and step-by-step reproduction against a live system.

What is retained: the security mechanism involved, the reasoning, the evidence standard applied, and defensive recommendations that are useful without pointing at a specific deployment.

The rules I follow are written down in [disclosure-status/disclosure-policy.md](disclosure-status/disclosure-policy.md).

---

## Education

**Informatics Engineering** — Syrian Private University (SPU)
Third year, in progress.

Coursework is in software engineering and information systems. Security research is self-directed and practical, done against systems I am authorized to test.

---

## Contact

- GitHub: [@mahmoud0998](https://github.com/mahmoud0998)

I am reachable through GitHub for questions about the methodology or the research notes. I do not publish an email address here.

---

## Scope note

Everything in this repository describes general application behavior patterns. No entry identifies a target, and no entry should be read as a claim of a confirmed vulnerability unless its status line says CONFIRMED.
