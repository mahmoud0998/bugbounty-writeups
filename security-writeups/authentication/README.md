# Authentication

Assessment records and reference notes covering how an application establishes and verifies identity.

Authentication is the first trust decision in any session, and the one most likely to be spread across several steps: registration, verification, enrollment, recovery. Each step has its own state, and the defects worth finding usually sit in the handoff between them.

## Contents

| Document | Type | Status |
|---|---|---|
| [otp-verification.md](otp-verification.md) | Assessment record — OTP workflow and product-creation authorization | SUBMITTED — UNCONFIRMED |
| [password-reset-security.md](password-reset-security.md) | Assessment record — recovery token persistence after email change | SUBMITTED — UNCONFIRMED |
| [two-factor-authentication.md](two-factor-authentication.md) | Assessment record — SMS verification and MFA enrollment | NOT APPLICABLE |
| [account-registration.md](account-registration.md) | Reference notes — registration flow checks | No findings recorded |

## How to read these

Assessment records describe a specific assessment: what was tested, what was observed, and what the evidence supports. Reference notes are checklists and background — they are not findings and should not be read as such.

## What these records have in common

Two of the four entries concern the same underlying question: whether a verification step is enforced by the server at the operation it protects, or only by the client before it. In both cases the honest conclusion depended on checking the server's committed state rather than the browser's behavior.

## Status definitions

See [../disclosure-status/disclosure-policy.md](../disclosure-status/disclosure-policy.md) for what each label means.
