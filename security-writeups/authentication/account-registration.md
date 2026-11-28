# Account Registration

**Reference notes — no findings recorded in this document.**

Registration is where an account, a session, and a verification state are created together. Most of the defects I look for here are about the order in which those three are bound.

Related assessment records: [session-rebinding.md](../session-management/session-rebinding.md) and [session-lifecycle.md](../session-management/session-lifecycle.md).

---

## What to check

### Identity creation

- Can an account be created with an email that already belongs to another account, and what happens to the original?
- Is the email normalized consistently (case, whitespace, plus-addressing, unicode) across registration, login, and recovery?
- Can the same address be registered repeatedly in a way that creates duplicate identities?

### Session binding

- Is a new session identifier issued at registration, or is a pre-existing one reused?
- If an identifier is presented during registration, is its ownership validated?
- Does completing registration invalidate any session that was authenticated as a different account?

### Verification state

- Is the account usable before email verification, and to what extent?
- Is the verification state stored server-side and checked at each protected operation?
- Can verification be completed for one account using a token issued for another?

### Enumeration

- Do error messages distinguish "address in use" from "registration failed"?
- Is the difference visible without authentication, and does it matter for the application's threat model?

---

## Evidence requirements

Any claim from this area needs the resulting account state observed on the server, not just a successful redirect. A registration flow that completes in the browser while the backend rejects the record is a client-side effect.

---

## Notes

Registration behavior is frequently intended and documented. Confirm the product's model before treating an unusual binding as a defect — two of the session assessments in this repository ended on exactly that question.
