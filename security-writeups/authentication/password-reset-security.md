# Password Recovery Token Persistence After Email Address Change

> **Status:** SUBMITTED — UNCONFIRMED
> **Category:** Authentication / password recovery logic
> **Record:** R-04
> **Submitted:** June 5, 2026
> **Public disclosure:** Not authorized

---

## Overview

An assessment of an account-recovery workflow identified a potential weakness in the relationship between password-reset tokens and changes to an account's registered email address.

The reported behavior involved a previously issued recovery link remaining usable after the account's email address had been changed and the replacement address verified.

## Affected Functionality

Account recovery: the issuance of password-reset tokens, and the account settings flow that changes the registered email address.

## Technical Analysis

The investigation focused on the lifecycle of password-reset tokens and the events that should invalidate them.

A secure recovery workflow should account for changes to the identity and recovery attributes associated with an account.

The important security question was whether an existing recovery token remained authorized after the email address to which it had originally been issued was no longer associated with the account.

## Security Impact

If an old recovery token remains valid after an email ownership change, a person retaining access to the previous email account may retain a recovery capability that the account owner reasonably expects to have been revoked.

Under the relevant conditions, this could create an account recovery and account integrity risk.

The impact described is conditional on the token remaining valid, which is the behavior under assessment. No account takeover was demonstrated.

## Testing Methodology

The assessment focused on state transitions rather than the password-reset endpoint alone. It examined whether a security-sensitive change to the account identity was reflected consistently in previously issued recovery credentials.

Testing used accounts under my control, with the email change performed through the normal settings flow.

## Evidence

The request sequence and any token values are withheld. No token, link, or credential is reproduced in this repository.

## Remediation Recommendations

- Invalidate outstanding recovery tokens after an email change.
- Bind recovery tokens to the account and the relevant recovery state.
- Enforce token expiration and single-use semantics.
- Revalidate account recovery state when the password change is committed.
- Invalidate outstanding recovery tokens after other critical account-security changes.

## Disclosure Status

Submitted June 5, 2026. No technical outcome is confirmed in the available correspondence.

The record remains SUBMITTED — UNCONFIRMED and is not authorized for public disclosure.
