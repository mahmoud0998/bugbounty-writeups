# Business Logic

Assessment records and reference notes covering rules that are commercial or procedural rather than technical.

Business logic defects are valid requests that should not have succeeded. Nothing is malformed, no parser is confused, and a scanner has nothing to match on. The rule lives in the product's intent, and the test is whether the server enforces that intent.

## Contents

| Document | Type | Status |
|---|---|---|
| [subscription-limit-enforcement.md](subscription-limit-enforcement.md) | Assessment record — free-plan member limits | SUBMITTED — UNCONFIRMED |
| [quota-enforcement.md](quota-enforcement.md) | Reference notes — counting, concurrency, entitlement checks | No findings recorded |
| [workflow-bypass.md](workflow-bypass.md) | Reference notes — step skipping and ordering | No findings recorded |
| [state-transition-testing.md](state-transition-testing.md) | Reference notes — modeling a workflow as a state machine | No findings recorded |

## How to read these

One assessment record and three reference notes. The reference notes exist because the class needs a method, not because there is additional unpublished research to imply.

## Why this area

Entitlement and quota logic sits at the intersection of authorization and revenue. It is also frequently implemented in the interface first, which makes the server the interesting place to look.

## The recurring question

Is the rule enforced where the action is processed, or only where it is displayed? A limit shown in the UI and enforced nowhere is a suggestion.

## Status definitions

See [../disclosure-status/disclosure-policy.md](../disclosure-status/disclosure-policy.md).
