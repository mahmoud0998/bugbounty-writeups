# Business Logic Assessment of Free-Plan Member Limits

> **Status:** SUBMITTED — UNCONFIRMED
> **Category:** Business logic / authorization / subscription enforcement
> **Record:** R-06
> **Submitted:** March 22, 2026
> **Public disclosure:** Not authorized

---

## Overview

An assessment of subscription-plan enforcement identified a potential inconsistency between the member limit presented in the user interface and the backend invitation workflow.

The application presented a maximum member allowance for free-tier accounts. However, the invitation functionality appeared to remain accessible through its underlying API after the displayed limit had been reached.

## Affected Functionality

Team membership invitations and the free-tier member allowance: the interface that displays the limit, and the API that processes an invitation.

## Technical Analysis

The assessment focused on whether subscription entitlements were enforced by the backend or merely reflected in the frontend interface.

The testing process involved:

- Establishing a free-tier test account.
- Reaching the displayed member limit.
- Inspecting a legitimate member-invitation request.
- Examining whether the backend independently enforced the plan's member quota.
- Repeating the request with a different invitation address.

The submitted report stated that additional invitations were accepted beyond the displayed limit.

## Security Significance

Subscription restrictions are authorization and entitlement controls.

If the backend does not independently enforce those restrictions, users may be able to access functionality that should be limited by their subscription tier.

Potential consequences include unauthorized resource consumption and circumvention of commercial plan restrictions.

The impact is stated at the level of entitlement circumvention. No financial or data impact was demonstrated.

## Testing Methodology

Comparison of frontend restriction with backend behavior: the UI block was observed first, then the corresponding request was replayed directly against the API with a different invitation address, on a free-tier account I created.

## Evidence

Request captures are withheld pending disclosure authorization.

## Remediation Recommendations

- Enforce subscription entitlements on the server.
- Validate current membership counts before processing invitations.
- Apply quota checks atomically to prevent concurrent requests from exceeding limits.
- Return consistent authorization errors when a plan limit is reached.

## Disclosure Status

Submitted March 22, 2026. No technical response was received.

The record remains SUBMITTED — UNCONFIRMED. The behavior is described as reported; it is not presented as a confirmed authorization defect, and no severity rating is assigned.

## Related reference notes

The general pattern — limits enforced in the interface rather than at the operation — is discussed in [quota-enforcement.md](quota-enforcement.md).
