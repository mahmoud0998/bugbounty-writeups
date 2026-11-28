# OTP Workflow and Product-Creation Authorization Assessment

> **Status:** SUBMITTED — UNCONFIRMED
> **Category:** Authentication workflow / business logic
> **Record:** R-07
> **Submitted:** March 26, 2026
> **Public disclosure:** Not authorized

---

## Overview

An assessment of an email-verification workflow examined whether an account that had not completed OTP verification could proceed through a restricted product-creation process.

The original testing involved submitting an invalid verification code and manipulating the corresponding client-visible response.

## Technical Analysis

The key distinction in this assessment is between changing the browser's interpretation of a response and changing the server's actual authorization state.

A modified HTTP response may cause the frontend to proceed to another screen. However, this does not establish that the server accepted the invalid OTP or authorized the protected operation.

The original report described successful progression through the product-creation workflow and the appearance of a publicly accessible product.

However, the available written evidence does not independently establish that the backend committed the protected operation without a valid verification state.

## Security Assessment

The finding therefore remains unconfirmed as a server-side OTP bypass.

The decisive evidence would be a successful server-side creation or authorization result while the server's OTP verification state remained invalid. That evidence was not obtained.

## Testing Methodology

Invalid verification code submission, followed by modification of the client-visible response to observe how far the workflow could be advanced, and observation of the resulting product state.

The step that was missing — confirming the server's verification state at the moment of creation — is the reason this record is not a confirmed finding.

## Evidence

Withheld. The record does not present the modified response as proof of a server-side bypass.

## Remediation Recommendations

- Enforce OTP verification on the server.
- Validate account verification state at the protected operation itself.
- Never use a client-visible success flag as an authorization decision.
- Bind verification state to the account and the intended operation.

## Research Lesson

This assessment highlights an important distinction in application security testing: a client-side workflow bypass is not automatically an authorization bypass.

The security impact must be demonstrated at the server-side state transition.

## Disclosure Status

Submitted March 26, 2026. Server-side impact was not independently established. Not authorized for public disclosure.

A separate MFA enrollment assessment with a comparable client-side observation and a definitive organization response is recorded in [two-factor-authentication.md](two-factor-authentication.md).
