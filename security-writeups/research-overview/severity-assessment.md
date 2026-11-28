# Severity Assessment

How impact is judged in this portfolio, and why no numeric scores are published.

---

## Position on scoring

No CVSS vector or numeric score is assigned to any entry in this repository.

A score implies a measured set of conditions: attack vector, complexity, privileges required, user interaction, and impact on confidentiality, integrity, and availability. Producing one honestly requires the affected deployment's configuration and the receiving organization's own assessment. Without that, a score is a guess presented as a measurement.

What this repository uses instead is a qualitative impact description tied to what was demonstrated.

---

## Impact factors

Each assessment weighs the following.

| Factor | Question |
|---|---|
| Preconditions | What must be true before the issue is reachable? |
| Required access | Unauthenticated, any user, a specific role, or an administrator? |
| Affected scope | One account, a team, a tenant, or every user of the feature? |
| Demonstrated effect | What did the server actually do or disclose? |
| Persistence | One request, or a lasting state change? |
| Existing mitigations | Session binding, origin isolation, rate limits, server-side re-checks |
| Reproducibility | Confirmed once, or consistently, with controls? |

---

## Qualitative levels

Used for internal comparison between assessments, not as a public rating.

| Level | Description |
|---|---|
| Informational | Behavior worth recording; no security boundary crossed |
| Low | Limited effect, strong preconditions, or narrow scope |
| Medium | A real boundary crossed with meaningful preconditions or limited blast radius |
| High | A boundary crossed with broad effect or minimal preconditions |
| Critical | Reserved for demonstrated, wide-impact compromise |

A case is placed at the level the evidence supports, not the level the vulnerability class suggests. A stored XSS with an unproven execution context is not automatically High; a quota bypass is not automatically Low because it "is only business logic".

---

## Evidence and severity

Severity follows evidence, in this order:

1. What the server did, observed directly.
2. What the caller was authorized to do, established by a control request.
3. What data or state was affected, confirmed by ownership.
4. What the consequence is, limited to the demonstrated path.

If step 1 is missing, the entry is unconfirmed and carries no severity claim at all.

---

## Client-side versus server-side

The single most common source of inflated severity in web application reporting is treating a client-side effect as a server-side result.

| Observed | Severity implication |
|---|---|
| UI advanced after a response edit | None on its own |
| Server rejected the invalid step but UI continued | None |
| Server accepted an invalid step | Depends on what the step authorized |
| Server committed a protected operation | Assess from the committed effect |

Several entries in this portfolio are recorded as EXPECTED BEHAVIOR or NOT APPLICABLE for exactly this reason.

---

## Language discipline

- "Could allow" is used only where the mechanism is demonstrated and the consequence is conditional on stated factors.
- "Allows" is used only where the operation was performed.
- "Account takeover" is not used unless control of another account was demonstrated.
- "Privilege escalation" is not used unless a privilege level actually changed.
- "Data exposure" is not used unless data belonging to another party was returned.

Where a receiving team classified the report, that classification is quoted as theirs, not adopted as my own conclusion.
