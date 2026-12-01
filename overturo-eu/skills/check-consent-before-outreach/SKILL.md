---
name: check-consent-before-outreach
description: Before emailing, calling or messaging people on an organisation's behalf, check each recipient's consent for the purpose and show the record behind every answer.
metadata:
  problem: consent
---

# Check consent before outreach

## When this applies

The person is about to contact people on behalf of an organisation that uses Overturo — a mailing, a call list, a message to customers — and asks whether they may, or asks you to prepare the outreach.

## What to do

1. Find the application the outreach belongs to with `list_applications`; if several match, ask which one.
2. Read the application's purposes (the `overturo://applications/{application_id}/purposes` resource) and pick the purpose that matches the outreach, or ask.
3. Call `check_consent` with the application, the purpose and the recipients (email addresses or public ids). It answers per recipient: permitted, not permitted, objected, or unknown, with the legal basis and the record reference.
4. For a recipient the person wants to understand, read the record with `get_consent_record`.
5. When a notice was shown outside a flow (by mail, in a call, on paper) for a purpose that needs no consent, the organisation may record it with `record_notice`; an objection a person raised is recorded with `record_objection`, and the person decides on the Trust Surface before it is written. Neither creates consent.

## What to show the person

The list of recipients by answer, the purpose checked, and the record reference for each answer. Say plainly which recipients may not be contacted and why.

## Never

- Never treat "unknown" as permitted.
- Never record a notice or an objection the person did not describe to you.
- Never paste a token or a credential anywhere.
