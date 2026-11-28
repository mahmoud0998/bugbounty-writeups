# Access Control

Assessment records and reference notes covering authorization: whether the server independently decides what a caller may reach.

Access control defects are the most commonly reported web vulnerability class and the one most often misreported. The distinction that matters is between authentication (who is calling) and authorization (what this caller may do to this object).

## Contents

| Document | Type | Status |
|---|---|---|
| [role-management.md](role-management.md) | Assessment record — team role management API | SUBMITTED — UNCONFIRMED |
| [broken-access-control.md](broken-access-control.md) | Reference notes — failure patterns | No findings recorded |
| [authorization-testing.md](authorization-testing.md) | Reference notes — test matrix and method | No findings recorded |

## How to read these

The assessment record is deliberately incomplete. The original technical report and evidence were not available when the entry was written, so the document states what is known and lists what would be required to complete it. It does not describe a privilege escalation path.

The reference notes describe how I approach the class generally.

## Test requirements

Any access control claim in this repository has to satisfy the same conditions:

- Two accounts I control.
- An object owned by one account and requested by the other.
- A control request with a legitimate identifier that succeeds.
- Confirmation that the response contains the other account's data or that a state change was committed.

## Status definitions

See [../disclosure-status/disclosure-policy.md](../disclosure-status/disclosure-policy.md).
