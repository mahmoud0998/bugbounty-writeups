# Methodology

A practical approach to web application security testing, written from how I actually run assessments rather than as an abstract framework.

The process is sequential, but the work is iterative: findings in one phase routinely send me back to an earlier one.

---

## 1. Scope and authorization

Before any request is sent:

- Confirm the target is in scope and that testing is authorized.
- Record what is explicitly out of scope: third-party integrations, shared infrastructure, other tenants.
- Identify the program's rules on automated scanning, rate limits, and data handling.
- Decide what evidence may be retained.

Testing outside scope is not a methodology problem, it is a stop condition. If scope is ambiguous, the assessment does not start.

---

## 2. Functionality mapping

The goal is to understand what the application is for before looking for defects.

| Step | What I collect |
|---|---|
| Surface discovery | Routes, API families, authentication entry points |
| Workflow mapping | The intended sequence of steps for each core feature |
| Role model | Which roles exist and what each is meant to reach |
| Data model | Which objects belong to a user, a team, or a tenant |
| Trust boundaries | Where the client stops being trusted and the server must decide |

Traffic capture, JavaScript inspection, and manual navigation all feed this step. The output is a map of workflows, not a list of URLs.

---

## 3. Hypothesis formation

Each hypothesis names a specific security decision and a specific way it could fail.

Weak: "the invitation endpoint might be broken."
Useful: "the member limit is enforced in the UI; the invitation API may not re-check the current member count, so a direct request could exceed the plan quota."

A hypothesis is only worth testing if I can describe the observation that would confirm it and the observation that would reject it.

---

## 4. Controlled testing

- Two accounts that I own, in separate browser contexts, for anything involving identity or ownership.
- Objects created by me, so that access tests do not touch another user's data.
- Requests captured and replayed deliberately, one variable at a time.
- A baseline request recorded before any manipulation, so that differences are attributable.

Where a test could change state, I prefer the smallest change that answers the question, and I avoid destructive operations entirely.

---

## 5. Evidence standards

An observation becomes a finding only when it meets the standard below.

| Observation | Sufficient as a finding? |
|---|---|
| UI advances to the next screen | No |
| Client-side flag or response field edited | No |
| Request returns 200 instead of 403 | Only with a control and a state check |
| Data belonging to another account is returned | Yes, if ownership is confirmed |
| Server commits an operation the caller was not authorized for | Yes |
| Token or session accepted outside its intended binding | Yes, if the binding is documented or clearly implied |

The recurring failure mode in application security reporting is treating a client-side effect as a server-side authorization result. Several records in this portfolio were written specifically to correct that mistake.

---

## 6. Validation

Before writing anything up:

1. Reproduce from a clean session.
2. Repeat with a negative control (an unauthenticated or unprivileged request) to show the difference is caused by the factor under test.
3. Confirm the affected object is one I control.
4. Check whether the behavior is documented, intended, or covered by the program's exclusions.
5. Re-read the evidence and remove anything that is inference rather than observation.

If step 5 leaves the case short of the standard, the record is labeled unconfirmed rather than promoted.

---

## 7. Reporting

A report states what was tested, what was observed, what the server did, and what the impact is within the evidence. It does not state what the impact could be in a scenario that was not demonstrated.

Sections that are not supported by evidence are omitted rather than filled with speculation. Severity is assigned from demonstrated impact, following [severity-assessment.md](severity-assessment.md).

---

## 8. Disclosure

Findings are shared with the receiving organization first. Public documentation follows only when disclosure is permitted. The rules are in [../disclosure-status/disclosure-policy.md](../disclosure-status/disclosure-policy.md).

---

## Limitations

This methodology is suited to workflow-driven web applications and APIs. It is not a substitute for source code review, infrastructure testing, or formal threat modeling, and it does not cover every vulnerability class. Where a case required a technique outside this process, the report says so.
