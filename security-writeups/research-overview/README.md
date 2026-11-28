# Research Overview

This section explains how I work, independent of any individual report. It is the reference I use before starting an assessment and the context a reader needs to interpret the entries elsewhere in the repository.

These documents are methodology, not findings.

| Document | Purpose |
|---|---|
| [methodology.md](methodology.md) | The end-to-end testing process, from scoping to write-up |
| [testing-approach.md](testing-approach.md) | How I read requests and responses, and how I judge state |
| [research-focus.md](research-focus.md) | The areas I concentrate on and why |
| [severity-assessment.md](severity-assessment.md) | How impact is assessed without inflating severity |

## Reading order

If you are evaluating the portfolio, read `methodology.md` first, then `testing-approach.md`. The remaining two are supporting material.

## A note on evidence

The standard applied throughout this repository is simple: a finding requires a server-side state change or an unauthorized data read that can be reproduced with controlled accounts. Browser behavior, client-side flags, and response edits are treated as observations until the server side is proven.
