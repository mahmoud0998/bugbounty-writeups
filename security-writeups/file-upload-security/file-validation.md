# File Validation

**Reference notes — no findings recorded in this document.**

The layers between "a file was uploaded" and "a file is safe to store and serve".

---

## Layers

| Layer | What it can check | What it cannot |
|---|---|---|
| Client-side | Extension, size | Anything the user controls |
| Transport | Size limits | Content |
| Extension check | Filename suffix | Actual content |
| MIME check | Declared `Content-Type` | Actual content |
| Magic-byte check | File signature | Whether the content is benign |
| Parser validation | Structure of a known format | Parser vulnerabilities |
| Re-encoding | Produces a clean output | Formats that cannot be re-encoded |

Client-side validation is a usability feature. It is never a security control.

---

## Common weaknesses

- Extension allowlist applied to the original filename but not to the stored name.
- `Content-Type` taken from the request and reused in the response.
- Double extensions handled inconsistently between the check and the web server.
- Validation applied on the primary upload route but not on import, paste, or URL-fetch routes.
- Archive handling that validates the container and not the contents.
- Filename used in a storage path without normalization.

---

## Response-side checks

Validation at upload is only half the problem. When the file is served:

- `Content-Type` should reflect the validated type, not the client's claim.
- `Content-Disposition: attachment` for anything that should not render inline.
- `X-Content-Type-Options: nosniff` to stop type sniffing.
- A separate origin for user content where the architecture allows it.

A file that passes validation and is then served as `text/html` from the application origin is a validation failure at the response layer.

---

## Testing approach

1. Upload a benign file of each accepted type and record the stored name and served headers.
2. Upload a file whose extension and content disagree, where the program permits it.
3. Compare the served `Content-Type` against the declared and detected type.
4. Check whether the file is reachable from the application origin.
5. Stop at the first layer that blocks the request — there is no value in pushing past a control that works.

Testing stays within what the program allows. Polyglot and parser-specific payloads are not used against production systems.
