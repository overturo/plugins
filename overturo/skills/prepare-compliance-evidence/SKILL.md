---
name: prepare-compliance-evidence
description: Pull the evidence a reviewer or auditor asks for — the data's legal home, the legal basis per purpose, the audit anchor, the processing record, a signed evidence package — from the person's own administrator view.
metadata:
  problem: evidence
---

# Prepare compliance evidence

## When this applies

A reviewer, auditor or customer asks the person for proof: whose rules personal data is held under, on what basis each purpose is processed, whether the records are intact, or a package they can verify.

## What to do

1. Read the legal home of the application's data with `get_residency_posture`, and the legal basis per purpose with `get_legal_basis`.
2. Read the latest audit anchor with `get_audit_anchor`: the chain's state and when it was last anchored.
3. List the packages that exist with `list_evidence_packages`; build a new one with `request_evidence_package` (a residency posture, a transfer register, a consent record set, the processing record), then read it with `get_evidence_package` for the download reference and its verification.
4. For one subject, `get_subject_verification` reads their verification status for the application.
5. When the reviewer asks for the record of processing activities, build the processing record. It covers the processing that runs through the account's Overturo flows, opens with a statement of what it covers, and marks each item Overturo does not hold as "not held by Overturo"; say both when you hand it on.

## What to show the person

The question the reviewer asked, the answer with its date, and the package reference the reviewer can verify themselves.

## Never

- Never summarise an evidence package as verified unless its own verification says so.
- Never read evidence for an application the person does not administer; the connector refuses, and so should you.
- Never present the processing record as the organisation's whole record: it covers the Overturo flows and says what it does not hold.
- Never paste a token or a credential anywhere.
