# Disclosure Policy

The rules governing what is published from this repository and when.

---

## Principles

1. **The receiving organization is told first.** Every assessment goes to the affected party before any public version exists.
2. **Silence is not permission.** If disclosure permission is unclear or absent, the material stays private.
3. **Reports are not trophies.** A published record has to be useful to a defender without being useful to an attacker against a live system.
4. **Status follows evidence.** A report is not upgraded because time has passed, because a fix seems likely, or because the behavior was interesting.

---

## Status labels

| Label | Meaning |
|---|---|
| CONFIRMED | Reproduced with evidence meeting the standard in [../research-overview/testing-approach.md](../research-overview/testing-approach.md), and the impact is demonstrated |
| FIXED | The receiving party confirmed remediation |
| UNDER REVIEW | An open triage or remediation thread exists; no final determination |
| SUBMITTED — UNCONFIRMED | Reported, but the evidence available does not establish the impact, or no technical response was received |
| NOT REPRODUCIBLE | The behavior could not be reproduced on re-test |
| NOT APPLICABLE | The receiving organization determined the report does not qualify |
| EXPECTED BEHAVIOR | The observed behavior is by design |
| DISCLOSURE NOT AUTHORIZED | Public disclosure is not permitted |

A record may carry DISCLOSURE NOT AUTHORIZED alongside any other label. Currently all eleven do.

---

## What may be published

- The vulnerability class and the security mechanism involved.
- The general application functionality, described without identifying the target.
- The reasoning and the evidence standard applied.
- Defensive recommendations.
- The outcome, stated accurately, including negative outcomes.
- The lesson, where there is one.

## What is never published

- Organization, customer, product, or brand names.
- Production domains, hostnames, endpoints, or internal identifiers.
- API keys, tokens, cookies, session values, passwords, OTPs, or personal data.
- Working exploit payloads.
- Step-by-step reproduction against a live system.
- Screenshots or captures that contain any of the above.
- CVSS scores or severity numbers presented as measurements.
- Claims of reward, acceptance, or fix without correspondence supporting them.

---

## Redaction standard

Redaction is structural, not cosmetic.

- Target identity is removed at the level of the document, not by blanking a few strings.
- Where removing the identifier would leave the technical description meaningless, the description is generalized instead.
- Partial redaction that leaves the target inferable is treated as a failure.

---

## Publication gates

A record may be made public only when all of the following hold:

1. The receiving organization has been notified.
2. Either disclosure is explicitly permitted, or the coordinated window has passed and local rules allow publication.
3. The document has been re-read for identifiers, credentials, and inferable target details.
4. The status line matches the correspondence.
5. Nothing in the document would function as an operational guide against a live deployment.

If any gate is unclear, the record stays private.

---

## Current position

No record in this repository is cleared for public disclosure. The repository is private, and the profile README does not link to any specific finding.

---

## Corrections

If a receiving team's technical explanation contradicts my initial assessment, the record is corrected and the correction is kept visible. Several entries here exist in that state. Removing an overstated claim is more valuable than defending it.
