# Testing Approach

How I work with HTTP traffic, authentication flows, authorization boundaries, and application state.

---

## Reading a request

For every request I care about, I record:

| Element | Why it matters |
|---|---|
| Method and path | Identifies the operation and its family |
| Authentication context | Which credential is presented, and what identity it maps to |
| Authorization inputs | Role, tenant, team, or ownership parameters |
| Body parameters | Which values the client controls |
| Server response | Status, body, and any state-changing side effect |

The interesting part is usually the gap between what the client sends and what the server is willing to trust.

---

## Baseline and comparison

A single response proves little. I capture a baseline, change one variable, and compare.

- Status code and response length.
- Presence or absence of specific fields.
- Whether the object returned belongs to the caller.
- Whether a record was created, modified, or deleted.

Comparisons are only meaningful when the accounts, objects, and sessions involved are known and controlled. A 200 response to a request I expected to fail is a prompt to look closer, not a conclusion.

---

## Authentication flows

Authentication is treated as a state machine rather than a set of endpoints.

Questions I ask:

- What state does the server believe the account is in at each step?
- Is the verification step bound to the account, or to a client-held value?
- Can a step be skipped by calling the next endpoint directly?
- Does completing a step regenerate the session?
- Does a security-sensitive change (email, password, MFA) invalidate outstanding credentials?

A flow that can be walked through in the browser is not evidence that the server accepted the transition. The check is always whether the protected operation itself validates state.

---

## Authorization boundaries

Authorization testing compares what a role or owner is *supposed* to reach with what the server permits.

| Boundary | Test shape |
|---|---|
| Horizontal (same role, different user) | Request another user's object with my own credential |
| Vertical (different role) | Attempt a privileged operation with an unprivileged credential |
| Tenant | Present a tenant or team identifier that is not mine |
| Object ownership | Modify an identifier inside a request I am otherwise allowed to make |
| Function-level | Call an endpoint the UI never exposes to my role |

Each test needs a control: the same request with a legitimate identifier must succeed, otherwise a failure tells me nothing about authorization.

---

## Application state

State transitions are where most of my interest sits.

For a state-changing operation I want to know:

1. What precondition does the server check?
2. Is the precondition checked at the operation, or only earlier in the UI?
3. Is the check atomic, or can parallel requests slip past it?
4. What is the resulting state, and is it observable?

The distinction that matters most:

| Layer | What it means |
|---|---|
| Client-side state | What the browser displays or believes |
| Server-side state | What the application has authorized and committed |

Editing a response to move the UI forward changes the first and says nothing about the second.

---

## Concurrency and quotas

Limits that are counted rather than locked are worth testing twice: once sequentially, once in parallel.

A quota check that reads the current count and then writes is vulnerable to concurrent requests unless the check and the write are atomic. I test this only on accounts and resources I own, and I keep the request volume small.

---

## Tooling

- Burp Suite for capture, replay, and comparison.
- Browser developer tools and isolated profiles for session separation.
- Manual requests where a proxy would obscure the exact bytes sent.

Automated scanners are used for coverage, not for conclusions. A scanner result is a hypothesis with a request attached.

---

## Evidence handling

- Screenshots and captures are stored outside the repository until disclosure is settled.
- Credentials, tokens, cookies, and session values are redacted before anything is retained.
- Evidence is tied to a specific request pair so that a reader can see what changed.
- Where evidence is incomplete, the record says so instead of reconstructing it.

---

## What I do not treat as proof

- A successful page transition.
- A modified response body.
- A hidden button becoming visible.
- An endpoint returning data without an ownership check being confirmed.
- A valid token working as designed.
