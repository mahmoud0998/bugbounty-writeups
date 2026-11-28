# File Upload Security

Assessment records and reference notes covering upload, storage, processing, and rendering of user-supplied files.

Upload features chain several trust decisions: what is accepted, how it is stored, how it is processed, and how it is shown to another user. A defect anywhere in that chain can turn a document into active content in someone else's session.

## Contents

| Document | Type | Status |
|---|---|---|
| [stored-xss-pdf.md](stored-xss-pdf.md) | Assessment record — PDF task attachments | SUBMITTED — UNCONFIRMED |
| [stored-xss-document-workflow.md](stored-xss-document-workflow.md) | Assessment record — document management preview | UNDER REVIEW |
| [upload-assessment-unverified-xss.md](upload-assessment-unverified-xss.md) | Research record — evidence incomplete | SUBMITTED — UNCONFIRMED |
| [document-processing.md](document-processing.md) | Reference notes — preview and rendering isolation | No findings recorded |
| [file-validation.md](file-validation.md) | Reference notes — validation layers | No findings recorded |
| [upload-security-methodology.md](upload-security-methodology.md) | Reference notes — assessment method for upload features | No findings recorded |

## How to read these

Three separate assessments and three reference notes.

The three assessments concern similar behavior in different contexts and are kept as three documents. They were submitted separately, at different times, with different outcomes, and one of them is explicitly not presented as a confirmed vulnerability because the underlying evidence was not available.

## The recurring question

Is the uploaded file treated as untrusted content at the point where it is rendered to another user? Upload validation answers a different question than preview isolation, and passing the first does not imply the second.

## Status definitions

See [../disclosure-status/disclosure-policy.md](../disclosure-status/disclosure-policy.md).
