# Research Focus

The areas I concentrate on, and the specific questions that keep bringing me back to them.

---

## Web application security

The general discipline. Most of my work assumes an authenticated application with multiple users, roles, and at least one multi-step workflow. That shape covers a large part of what is deployed as a SaaS product, and it is where logic and authorization defects tend to survive automated scanning.

---

## Authentication security

Authentication is the first trust decision an application makes, and it is usually the most stateful.

Questions:

- Is verification bound to the account, or to something the client can set?
- Can a protected operation be reached while verification is incomplete?
- Do recovery and enrollment flows invalidate what they should?
- Is an OTP or recovery token single-use, expiring, and scoped to its purpose?

---

## Session management

A session identifier is a claim about identity. The security question is how strongly that claim is bound.

Questions:

- Does the identifier change when the authenticated identity changes?
- Can a session established for one account end up associated with another?
- What invalidates a session: logout, password change, email change, MFA change?
- Are tokens validated server-side, or only assumed from presence?

---

## Broken access control

The most consistently productive area in my testing, and the one where reports are most often wrong.

Questions:

- Does the server check ownership, or only authentication?
- Is the role check applied at the function, or only in the interface?
- Can a tenant or team identifier be substituted?
- Are privileged operations reachable from a non-privileged role through the API?

Access control testing requires discipline: two accounts I control, objects I created, and a control request that is known to succeed.

---

## Business logic

Rules that are commercial or procedural rather than purely technical. These are rarely caught by scanners because nothing is malformed — the request is valid and simply should not have been allowed.

Questions:

- Are subscription entitlements enforced on the server?
- Can a quota be exceeded through direct API calls or parallel requests?
- Can workflow steps be reordered, repeated, or skipped?
- Does the state machine allow transitions the product does not intend?

---

## API security

Most of the applications I look at are API-driven, so the API is where the real authorization model lives. I treat the web client as one consumer among several and test the API on its own terms.

Questions:

- Which rules exist only in the client?
- Are identifiers accepted from the client without an ownership check?
- Does the API return more than the interface displays?
- Are errors consistent, or do they leak existence and role information?

---

## File upload and document processing

Upload features combine storage, parsing, and rendering, and the security boundary between them is easy to lose.

Questions:

- Is uploaded content treated as untrusted at every stage, including preview?
- Can active content execute in the application's origin?
- Is validation based on extension, content type, or actual content?
- Are documents served from an isolated origin with restrictive headers?

---

## SaaS security testing

Multi-tenancy adds a second dimension to every authorization question: not just "is this user allowed" but "is this user allowed in this tenant".

Questions:

- Is the tenant derived from the session, or accepted from the client?
- Do team roles map cleanly to permissions on the server?
- Are invitation, removal, and role-change operations authorized consistently?
- Can an entitlement from one plan or workspace be applied to another?

---

## What I am not claiming

These are areas of study and practice, not a statement of professional seniority. I am a third-year student; the depth here reflects the assessments I have run and the write-ups I have done, including the ones that ended as expected behavior.
