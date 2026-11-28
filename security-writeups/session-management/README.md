# Session Management

Assessment records and reference notes covering how an application binds a session identifier to an identity, and what happens when that identity changes.

A session identifier is a claim. The security properties that matter are how strongly the claim is bound to an account, when the binding is regenerated, and what invalidates it.

## Contents

| Document | Type | Status |
|---|---|---|
| [session-rebinding.md](session-rebinding.md) | Assessment record — session ownership rebinding during registration | UNDER REVIEW |
| [session-lifecycle.md](session-lifecycle.md) | Assessment record — session handling during account creation | NOT APPLICABLE |
| [session-validation.md](session-validation.md) | Assessment record — bearer-cookie behavior on profile updates | EXPECTED BEHAVIOR |

## How to read these

Each document is a separate assessment and is kept separate deliberately. The first two concern session behavior around account creation but were submitted as distinct reports with different outcomes; merging them would misrepresent both.

## The recurring question

When an authentication state changes, does the session change with it? A session that persists across an identity change, or that is silently reassigned to a different account, is worth examining. Whether it is a vulnerability depends on how the application defines and documents its session model — which is exactly where two of these assessments ended.

## Status definitions

See [../disclosure-status/disclosure-policy.md](../disclosure-status/disclosure-policy.md).
