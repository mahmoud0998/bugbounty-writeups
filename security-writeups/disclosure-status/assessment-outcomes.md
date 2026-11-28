# Assessment Outcomes

The complete status table for every assessment record in this repository.

Status labels are defined in [disclosure-policy.md](disclosure-policy.md). A label reflects what the supplied report or correspondence supports — nothing is upgraded by inference.

---

## Summary

| Status | Count |
|---|---|
| CONFIRMED | 0 |
| FIXED | 0 |
| UNDER REVIEW | 2 |
| SUBMITTED — UNCONFIRMED | 6 |
| NOT REPRODUCIBLE | 0 |
| NOT APPLICABLE | 2 |
| EXPECTED BEHAVIOR | 1 |
| **Total records** | **11** |

No record is authorized for public disclosure.

---

## Full table

| Record | Assessment | Category | Status | Evidence available |
|---|---|---|---|---|
| R-01 | [PDF task attachment XSS](../file-upload-security/stored-xss-pdf.md) | File upload / Stored XSS | SUBMITTED — UNCONFIRMED | PoC withheld; no response received |
| R-02 | [Document management preview XSS](../file-upload-security/stored-xss-document-workflow.md) | File upload / Stored XSS | UNDER REVIEW | Withheld; known issue, queued for remediation |
| R-03 | [Unverified upload XSS record](../file-upload-security/upload-assessment-unverified-xss.md) | File upload | SUBMITTED — UNCONFIRMED | Original report and PoC unavailable |
| R-04 | [Recovery token persistence](../authentication/password-reset-security.md) | Authentication | SUBMITTED — UNCONFIRMED | Withheld; outcome not confirmed |
| R-05 | [Session ownership rebinding](../session-management/session-rebinding.md) | Session management | UNDER REVIEW | Withheld; acknowledged, triage pending |
| R-06 | [Free-plan member limits](../business-logic/subscription-limit-enforcement.md) | Business logic | SUBMITTED — UNCONFIRMED | Withheld; no response received |
| R-07 | [OTP workflow and product creation](../authentication/otp-verification.md) | Authentication | SUBMITTED — UNCONFIRMED | Server-side impact not established |
| R-08 | [Session handling in account creation](../session-management/session-lifecycle.md) | Session management | NOT APPLICABLE | Withheld; program eligibility decision |
| R-09 | [SMS verification and MFA enrollment](../authentication/two-factor-authentication.md) | Authentication | NOT APPLICABLE | Reviewed; client-side effect only |
| R-10 | [Bearer-cookie session validation](../session-management/session-validation.md) | Session management | EXPECTED BEHAVIOR | Reviewed; valid token use by design |
| R-11 | [Team role management API](../access-control/role-management.md) | Access control | SUBMITTED — UNCONFIRMED | Original report unavailable |

---

## What each outcome means

**UNDER REVIEW** — the receiving team has engaged and the item has an open triage or remediation thread. It does not mean the issue is confirmed by me, and it does not mean it is fixed.

**SUBMITTED — UNCONFIRMED** — the report was sent, but the evidence available to me does not meet the standard for a confirmed finding, or no technical response was received.

**NOT APPLICABLE** — the receiving organization determined the report did not qualify, either because the impact was not established or because it fell outside program terms. The determination is theirs.

**EXPECTED BEHAVIOR** — the observed behavior is how the system is designed to work.

---

## Negative results

Three records document assessments that did not become vulnerabilities: R-08, R-09, and R-10. Two of them (R-09, R-10) turned on the same distinction — a client-side effect was mistaken for a server-side result — and the receiving team's explanation corrected that.

They are kept in the portfolio because the correction is the useful part.
