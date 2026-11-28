# Authorization Testing

**Reference notes — no findings recorded in this document.**

How I structure access control testing so that results are attributable and reproducible.

---

## Setup

| Requirement | Reason |
|---|---|
| Two accounts I control | Horizontal comparison without touching another user's data |
| Separate browser contexts | Prevents session crossover between identities |
| Objects created by each account | Ownership is known rather than assumed |
| A third identity in another tenant, where applicable | Tenant boundary testing |
| A recorded baseline per endpoint | Distinguishes authorization failure from a broken request |

---

## The matrix

For each operation, record the expected result and the observed result per role.

| Operation | Owner | Same-role other user | Higher role | No session |
|---|---|---|---|---|
| Read object | Allow | Deny | Allow | Deny |
| Update object | Allow | Deny | Allow | Deny |
| Delete object | Allow | Deny | Allow | Deny |
| Invite member | Allow | ? | Allow | Deny |
| Change role | Deny | Deny | Allow | Deny |

The `?` cells are where the product's model has to be established before the result can be judged. Guessing at intent produces false positives.

---

## Test order

1. **Baseline.** Legitimate request, correct identifier, expected success.
2. **Horizontal.** Same request, identifier owned by the second account.
3. **Vertical.** Same operation from a lower-privileged role.
4. **Tenant.** Same request with a foreign tenant or team scope.
5. **Method variation.** Repeat with `PUT`, `PATCH`, `DELETE` where the API accepts them.
6. **Nested object.** Substitute a child identifier inside an authorized parent request.

Each step changes one variable. If two change at once, a failure tells me nothing.

---

## Reading the result

| Observation | Interpretation |
|---|---|
| 403 with a legitimate identifier | The request is malformed or the role model differs from my assumption — fix the control first |
| 200 with a foreign identifier, same body as the control | Candidate finding; confirm ownership of the returned object |
| 200 with an empty body | Possibly filtered, possibly authorized; inspect the actual content |
| 404 for foreign, 200 for own | Consistent with correct authorization |
| 401 without a session, 200 with one | Authentication is working; says nothing about authorization |

---

## Common mistakes

- Treating a 200 as access without checking what was returned.
- Testing with an identifier that turns out to belong to the same account.
- Using a role that has broader permissions than assumed.
- Forgetting that some APIs return `200` with an error object in the body.
- Reporting a UI-level restriction as a server-side bypass.

---

## Evidence

For a confirmed case: the request pair, the ownership proof for both identifiers, and the returned content with any third-party data redacted. The control request is part of the evidence, not optional context.
