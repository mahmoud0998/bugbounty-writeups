# Stored XSS in a Document Management Workflow

> **Status:** UNDER REVIEW
> **Category:** Stored Cross-Site Scripting (file upload)
> **Record:** R-02
> **Submitted:** April 10, 2026
> **Public disclosure:** Not authorized

---

## Overview

An assessment of a document-management workflow identified unsafe handling of uploaded PDF content during document preview.

A crafted document was used to demonstrate JavaScript execution when viewed through the application.

## Affected Functionality

Document upload and preview within a document-management workflow, where an uploaded file is rendered for other users of the workspace.

## Technical Analysis

The investigation examined the relationship between document upload, server-side handling, and browser rendering.

The central security concern was the execution of active content within the application's origin instead of rendering the uploaded document within an appropriately isolated environment.

A controlled proof of concept demonstrated script execution through the document preview workflow.

## Security Impact

Script execution in an authenticated application's origin can potentially expose users to unauthorized actions within their existing application privileges.

The actual impact depends on the application's authorization model, browser security configuration, session protections, and the privileges of the affected user.

No claim of session theft or account takeover is made here. Those outcomes were not demonstrated.

## Testing Methodology

Controlled upload of a crafted document, followed by opening it through the standard preview path in a session belonging to a second account. The observation of interest was execution in the application's origin rather than in an isolated context.

## Evidence

Sanitized evidence is withheld pending disclosure authorization.

## Remediation Recommendations

- Render uploaded documents in a sandboxed environment.
- Prevent active content from executing in the application's trusted origin.
- Apply strict content-type handling.
- Review document-preview components for origin isolation weaknesses.

## Disclosure Status

**UNDER REVIEW.** The receiving security team stated that the issue was already known, was under review, and had been queued for remediation.

That response confirms the organization acknowledged the reported behavior as a known issue. It does not establish that I was its original discoverer, and it does not establish that remediation was completed. No fix is claimed.

This record remains private until the receiving organization permits publication.
