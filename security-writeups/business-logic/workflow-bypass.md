# Workflow Bypass

**Reference notes — no findings recorded in this document.**

Multi-step workflows assume the steps happen in order. The security question is which of those assumptions the server actually enforces.

---

## Patterns

### Step skipping

Calling step three directly, without steps one and two. The endpoint may not check that the prerequisite state exists.

### Step repetition

Replaying a step that should be single-use — applying a discount twice, re-verifying an already verified attribute, re-triggering a provisioning action.

### Out-of-order execution

Completing a later step before an earlier one, where the later step writes state that the earlier step was supposed to validate.

### State resurrection

Returning to a completed step and re-running it against the current state, producing a combination the product never intended.

### Cross-workflow contamination

Starting workflow A, then workflow B, and having A's partial state satisfy B's precondition.

### Abandoned-flow reuse

A partially completed flow leaves a token or record that remains valid longer than the flow does.

---

## Method

1. Write the intended sequence down, with the state each step is supposed to establish.
2. For each step, identify what the server would need to check to know the previous step happened.
3. Call each step in isolation with a valid session.
4. Replay each step once.
5. Compare the resulting server-side state against the intended end state.

The comparison in step 5 is the test. A workflow that advances in the browser while the backend refuses to commit is a client-side effect, and several of the records in this repository exist because that distinction was initially missed.

---

## Where it matters most

- Anything that grants entitlement: trials, upgrades, credits, invitations.
- Anything that changes identity: email, password, MFA, recovery.
- Anything that provisions access: sharing, team membership, API keys.

---

## Notes

Reordering and repetition tests are low-volume by design. The goal is to establish whether a state check exists, not to stress the workflow.
