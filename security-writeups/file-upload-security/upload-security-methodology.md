# Upload Security Methodology

**Reference notes — no findings recorded in this document.**

How I approach an upload feature as a whole, rather than as a single endpoint.

---

## 1. Map the feature

Before testing anything, establish:

- Which entry points accept files (form, API, import, URL fetch, clipboard).
- Which formats are accepted, and where that is enforced.
- Where files are stored and under what naming scheme.
- Which components read the file afterwards (preview, thumbnail, OCR, indexing, chatbot, export).
- Who can see a file once uploaded — the uploader, a team, a tenant, anyone with the link.

The last two are usually the interesting ones.

---

## 2. Trace one file

Upload a single benign file and follow it.

| Question | How to answer |
|---|---|
| What is stored? | Compare the uploaded bytes with what is served back |
| Under what name and path? | Observe the download URL |
| With which headers? | Inspect the serving response |
| From which origin? | Check host and scheme of the download URL |
| Who else can reach it? | Request it from a second account |
| What processes it? | Observe asynchronous jobs or derived artifacts |

---

## 3. Test the boundaries

In order of value:

1. **Access to the stored file.** Can another account fetch a file it should not see? Is the URL unguessable, and is that the only control?
2. **Rendering context.** Is the file served inline from the application origin? Does it execute?
3. **Validation consistency.** Do all entry points apply the same checks?
4. **Processing behavior.** Does a derived artifact (thumbnail, extracted text, preview) handle hostile content safely?

---

## 4. Evidence standard

An upload finding needs the stored artifact and the serving response.

- "The upload succeeded" is not a finding.
- "The file is served from the app origin with `text/html`" is a finding only if the content executes or is interpreted.
- "Another account retrieved the file" is a finding if ownership is confirmed.

Screenshots of a payload executing are only useful alongside the response headers and the origin they executed in.

---

## 5. Stop conditions

- The program prohibits file upload testing: do not upload.
- The first validation layer blocks the attempt: record it and stop.
- A parser crash occurs: stop and report the crash rather than escalating it.
- The file would be visible to real users: do not upload it.

---

## Notes

Upload testing has a higher chance than most classes of affecting other users, because uploaded content is often shared by design. The scope check before the first upload matters more here than anywhere else.
