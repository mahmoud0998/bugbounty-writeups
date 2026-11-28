# Quota Enforcement

**Reference notes — no findings recorded in this document.**

Quotas, plan limits, and rate limits share a failure mode: the count is checked in one place and the resource is created in another.

Related assessment record: [subscription-limit-enforcement.md](subscription-limit-enforcement.md).

---

## Where enforcement breaks

### Display-only limits

The limit exists in the interface. The API that creates the resource does not read the plan or the current count.

### Check-then-act

The handler reads the current count, decides, and then writes. Two concurrent requests can both pass the check before either write lands.

### Wrong counting scope

The count is per-user but the limit is per-team, or the count includes deleted records, or soft-deleted rows are excluded inconsistently between the check and the display.

### Client-supplied count

The remaining allowance is sent by the client and trusted by the server.

### Entitlement drift

The plan is read from a cached value that is not invalidated when the subscription changes.

### Bypass through an adjacent route

The primary creation endpoint enforces the limit; a bulk import, duplicate, or template endpoint does not.

---

## Test sequence

1. Establish the plan and the stated limit.
2. Reach the limit through the interface.
3. Capture the last successful creation request.
4. Replay it once, sequentially.
5. Observe the resource count server-side, not just the response.
6. If sequential replay is blocked, test a small parallel batch — only on an account and resource I own, and only where the program permits it.

Step 5 is the one that matters. A 200 response with no created resource is not a bypass.

---

## Notes on impact

Quota circumvention is an entitlement and authorization question, not automatically a financial one. The impact statement should describe what the caller obtained that their plan did not include, and stop there unless consumption cost was measured.

Concurrency tests are kept small deliberately. A quota bypass demonstrated with two requests is as valid as one demonstrated with two hundred, and it does not degrade the service.
