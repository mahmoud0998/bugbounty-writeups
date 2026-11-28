# Stored Cross-Site Scripting Through PDF Task Attachments

> **Status:** SUBMITTED — UNCONFIRMED
> **Category:** Stored Cross-Site Scripting (file upload)
> **Record:** R-01
> **Submitted:** March 22, 2026
> **Public disclosure:** Not authorized

---

## Overview

During an assessment of a collaborative project-management workflow, I investigated how user-uploaded PDF attachments were processed and displayed to other project members.

The assessment identified behavior in which active content embedded within a crafted PDF was executed when the attachment was opened through the application's task interface.

## Affected Functionality

Task attachments in a multi-user project workspace: the upload path, the document preview, and the rendering context in which the attachment is opened by another project member.

## Technical Analysis

The investigation focused on the interaction between three components:

- File upload and storage.
- Document preview and rendering.
- Browser-side execution context.

The key observation was that the uploaded document was not treated as fully isolated, untrusted content during preview.

A controlled proof of concept demonstrated JavaScript execution when the uploaded attachment was opened.

## Security Impact

If confirmed to execute within the application's trusted origin, this behavior could expose users who have access to the affected project to script execution initiated through content uploaded by another project member.

The potential consequences depend on browser isolation, application permissions, and the security controls protecting sensitive operations.

No claim of account takeover, session theft, or data exfiltration is made. Those outcomes were not demonstrated.

## Testing Methodology

The assessment examined the complete document lifecycle rather than treating the upload endpoint as an isolated component. The analysis followed how uploaded content moved from storage to rendering, and whether the preview mechanism preserved the required security boundary.

## Evidence

The proof of concept and any captured request/response pairs are withheld pending disclosure authorization. This record describes the mechanism and the observation, not a reproduction procedure.

## Remediation Recommendations

- Isolate document previews from the application's trusted origin.
- Disable active PDF content where it is not required.
- Apply appropriate sandboxing and content-security controls.
- Serve untrusted documents from a separate origin where feasible.

## Disclosure Status

Submitted March 22, 2026. No technical response was received, and no triage decision is recorded.

The behavior is documented as an unconfirmed observation. It is not classified as a confirmed vulnerability, and no severity rating is assigned.
