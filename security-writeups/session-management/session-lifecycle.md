# Session Handling During Account Creation — Eligibility Assessment

> **Status:** NOT APPLICABLE
> **Category:** Session management / session fixation assessment
> **Record:** R-08
> **Submitted:** May 24, 2026
> **Public disclosure:** Not authorized

---

## Overview

An assessment examined whether an existing session identifier could be reused during account registration and subsequently associated with a newly created account.

The test involved two accounts controlled by the researcher and separate browser contexts.

## Technical Observation

The reported behavior involved an existing session identifier being presented during the registration of another account.

Following registration, the original session context appeared to become associated with the newly created account.

This raised questions about session ownership validation and session regeneration during account creation.

## Testing Methodology

Two researcher-controlled accounts, separate browser contexts, and reuse of a captured session identifier in the registration request flow.

## Security Assessment

The observed behavior is documented as a session-management assessment.

It is not presented as an accepted or rewarded vulnerability.

## Program Outcome

The receiving organization explicitly stated that the submission was not eligible under its Bug Bounty Program terms.

The report was subsequently challenged for reconsideration based on the program's stated session-fixation category, but the available correspondence does not show acceptance.

That is the recorded outcome, and it is not reinterpreted here.

## Research Lesson

A technically interesting behavior and a program-eligible vulnerability are not necessarily the same thing.

Accurate scope interpretation and clear demonstration of security impact are essential parts of professional security research. In this case the behavior was real enough to report, and the program's scope decision was the deciding factor in the outcome.

## Evidence

Request captures and session values are withheld.

## Disclosure Status

**NOT APPLICABLE** under the receiving program's terms, as stated by the organization. Not authorized for public disclosure.
