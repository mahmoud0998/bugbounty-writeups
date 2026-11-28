# Broken Access Control

**Reference notes — no findings recorded in this document.**

A working set of failure patterns I check for. This is the class where a report is most likely to be wrong, because the difference between "the UI hid it" and "the server allowed it" is easy to miss.

---

## Failure patterns

### Missing object-level check

The endpoint authenticates the caller and then acts on an identifier from the request without verifying that the object belongs to them.

Typical shape: `GET /resource/{id}` returns any record to any authenticated user.

### Missing function-level check

The endpoint is only reachable from an administrative interface, but the route itself does not verify the role.

Typical shape: an admin action callable by a standard user who knows the path.

### Role check in the wrong place

The check exists in the route handler for the interface, but not in the API the interface calls — or the reverse.

### Trusting a client-supplied scope

The tenant, team, or organization is read from a header, cookie, or body parameter and used for authorization without confirming the caller's membership.

### Inconsistent enforcement across methods

`GET` is protected; `PATCH` and `DELETE` on the same resource are not.

### Identifier substitution in nested resources

The parent object is checked; the child identifier inside it is not.

---

## Why these persist

- Authorization is written per-endpoint and one endpoint is missed.
- A framework default provides authentication but not authorization.
- The frontend hides the control and the backend assumes the UI is the boundary.
- A shared middleware covers the documented API but not a newer internal route.

---

## Reporting discipline

For any of the above, the report needs:

1. A control request that succeeds with a legitimate identifier.
2. The same request with an identifier belonging to another account.
3. Confirmation that the response contains that account's data or that a state change was committed.
4. The role or ownership relationship stated explicitly.

Without all four, the observation stays an observation.

---

## Notes

This file is background for [role-management.md](role-management.md) and for the authorization matrix in [authorization-testing.md](authorization-testing.md).
