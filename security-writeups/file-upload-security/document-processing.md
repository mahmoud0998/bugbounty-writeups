# Document Processing

**Reference notes — no findings recorded in this document.**

How uploaded documents move from storage to a user's browser, and where the trust boundary is usually lost.

Related assessment records: [stored-xss-pdf.md](stored-xss-pdf.md), [stored-xss-document-workflow.md](stored-xss-document-workflow.md), [upload-assessment-unverified-xss.md](upload-assessment-unverified-xss.md).

---

## The chain

```
upload → validation → storage → processing → preview → browser render
```

Each stage makes an assumption about the next. The defects I look for are the assumptions that do not hold.

| Stage | Assumption that fails |
|---|---|
| Validation | The declared type matches the content |
| Storage | The file stays inert once written |
| Processing | The parser is not attacker-controlled input in disguise |
| Preview | The document is displayed, not executed |
| Render | The browser treats the document as data, not as a page |

---

## Preview isolation

The preview stage is where most of the interesting failures sit.

Questions:

- Is the preview rendered in the application's origin, or in a separate one?
- Is the document converted to a safe format (image, sanitized HTML) or served as-is?
- Are `Content-Type`, `Content-Disposition`, and `X-Content-Type-Options` set correctly on the response?
- Is the preview framed, and with what sandbox attributes?
- Does a PDF viewer plugin run with the page's origin and session?

A preview that renders untrusted documents inside the authenticated origin gives the document the session's authority.

---

## Active content in documents

PDF and office formats support scripting, embedded files, and external references. Whether that content executes depends on the viewer, the browser, and the response headers — not on the upload validation alone.

---

## Safe defaults

- Serve user documents from a separate origin.
- Force download for formats that do not need inline rendering.
- Sanitize or rasterize before preview.
- Sandbox any embedded viewer.
- Apply a restrictive `Content-Security-Policy` to the preview surface.

---

## Notes

Rendering behavior is viewer-dependent and changes with browser and plugin versions. A conclusion about execution context should be tied to the specific rendering path observed, not to a general claim about the file format.
