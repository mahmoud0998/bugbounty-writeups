# Session Validation and Bearer-Cookie Behavior Assessment

> **Status:** EXPECTED BEHAVIOR
> **Category:** Session management / authentication tokens
> **Record:** R-10
> **Submitted:** March 13, 2026
> **Public disclosure:** Not authorized

---

## Overview

An assessment examined how an application associated profile-update requests with an account when a valid account-associated cookie was supplied.

The initial concern was that changing the cookie value could change the account context used by the request.

## Technical Analysis

The assessment focused on the relationship between a client-held authentication token and the identity used by the backend.

The receiving security team explained that granting access when a valid token is supplied is expected behavior for the system, and that the reported issue did not qualify for a bounty.

## Corrected Security Conclusion

A bearer credential is designed to represent authority through possession of the credential.

The ability to use a valid token is not, by itself, evidence of broken access control.

A valid security finding would require demonstrating an unauthorized way to obtain, predict, forge, reuse, or exploit the credential beyond its intended security model.

## What would have made this a finding

- Obtaining a valid token for an account I do not control.
- Predicting or forging a token.
- Reusing a token after it should have been invalidated.
- Using a token outside its intended scope or binding.

None of these was demonstrated.

## Research Lesson

This case reinforced the importance of distinguishing authentication-token behavior from an actual authorization vulnerability. Presenting a valid credential and receiving the access that credential grants is the system working as designed.

## Disclosure Status

**EXPECTED BEHAVIOR**, as explained by the receiving security team. Not accepted as a vulnerability and not authorized for public disclosure.
