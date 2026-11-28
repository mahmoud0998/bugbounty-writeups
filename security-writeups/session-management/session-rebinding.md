# Session Ownership Rebinding During Account Registration

> **Status:** UNDER REVIEW
> **Category:** Session management / authentication state integrity
> **Record:** R-05
> **Submitted:** June 6, 2026
> **Public disclosure:** Not authorized

---

## Overview

An assessment of an account-registration workflow identified unexpected behavior involving an existing authenticated session.

The reported behavior showed that a session previously associated with one account could be reused during the registration of another account, resulting in a change to the account context associated with that session.

## Affected Functionality

Account registration and session establishment: the point where a newly registered account is bound to a session identifier.

## Technical Analysis

The investigation examined session lifecycle management during a sensitive authentication-state transition.

The test involved two researcher-controlled accounts and isolated browser contexts.

The observed sequence was:

1. Authenticate an initial account.
2. Establish a separate registration context.
3. Reuse the existing session identifier during the registration workflow.
4. Complete registration of a second account.
5. Observe the session state in the original browser context.

The reported result was that the existing session became associated with the newly registered account, while the original account session was invalidated.

## Security Significance

This behavior raises concerns about session-to-account binding and the integrity of authentication-state transitions.

A session identifier should not be reassigned across account identities without a deliberate and secure session lifecycle operation.

## Security Impact

The demonstrated effect is a change in which account a session represents, on accounts controlled by the researcher. No cross-user impact was demonstrated, because the accounts involved were both mine.

The impact of this behavior in a real deployment depends on whether an attacker can influence the session identifier presented during registration — which is the open question this record does not resolve.

## Testing Methodology

Two researcher-controlled accounts, isolated browser contexts, and deliberate reuse of a captured session identifier during the registration workflow. The observation was made in the original browser context after registration completed.

## Evidence

Session identifiers and request captures are withheld. No session value is reproduced here.

## Remediation Recommendations

- Regenerate session identifiers after authentication-state changes.
- Prevent an authenticated session from being silently rebound to another account.
- Validate session ownership during registration and login workflows.
- Ensure that session invalidation and account binding are performed consistently.

## Disclosure Status

**UNDER REVIEW.** The receiving security team acknowledged the submission and indicated that it would undergo triage.

The available correspondence does not establish final acceptance, reproducibility by the organization, or remediation. No fix or reward is claimed.

## Related record

A later assessment of a similar session behavior during account creation is documented separately in [session-lifecycle.md](session-lifecycle.md). It is a distinct submission with a different outcome and is not merged with this one.
