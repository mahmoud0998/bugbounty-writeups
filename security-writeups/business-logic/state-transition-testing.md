# State Transition Testing

**Reference notes — no findings recorded in this document.**

Modeling a workflow as a state machine, and testing the transitions the product does not intend.

---

## Building the model

For each core feature, write down:

| Element | Example |
|---|---|
| States | invited, active, suspended, removed |
| Actors | owner, admin, member, anonymous |
| Transitions | invite → accept, member → admin, active → suspended |
| Guards | who may trigger the transition, from which state |
| Effects | what the transition grants or revokes |

The model does not have to be exhaustive. It has to be explicit enough that "this transition should not be possible" is a statement about the product rather than a guess.

---

## What to test

### Guard coverage

Every transition is tested by an actor who should not be allowed to trigger it, and from a state where it should not apply.

### Terminal states

Does a removed or suspended actor retain any capability? Sessions, tokens, and cached permissions are the usual survivors.

### Reversibility

Does reversing a transition restore the previous permissions exactly, or leave residue — a retained role, a still-valid invitation, an unrevoked key?

### Idempotency

Does repeating a transition produce a second effect — a duplicate record, a doubled entitlement, a second notification?

### Parallel transitions

Two conflicting transitions issued at once. Whether the outcome is deterministic is the question; a race that produces an impossible state is a finding.

---

## The evidence rule

A state machine finding is about committed state.

- The transition must be observable on the server afterwards.
- The actor's resulting capability must be checked, not inferred from the response.
- A UI that shows the new state while the backend retains the old one is a display bug until proven otherwise.

This is the same rule that separates a workflow observation from a workflow vulnerability, and it is the reason two records in this portfolio are labeled as client-side effects rather than authorization bypasses.

---

## Notes

Parallel transition tests are kept to two requests unless the program permits more. A non-atomic guard usually shows up immediately; there is no need to hammer the endpoint.
