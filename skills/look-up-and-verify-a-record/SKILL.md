---
name: look-up-and-verify-a-record
description: Verify a signed consent record or receipt against Overturo's published keys for whoever holds one (the person it is about, an auditor, a regulator, a counterparty), before sign-in when the document is at hand; and, after sign-in, read a record, the person's own consents and their own data rights requests.
metadata:
  problem: personal
---

# Look up and verify a record

## When this applies

Someone holds a record reference, a receipt or a signed record document and wants to know whether it is genuine and what it says: the person it is about, an auditor or a regulator checking an organisation's records, or a counterparty that was given one. No Overturo account is needed for that. Or the person needs the record behind a consent decision, or wants to see, make or cancel a data rights request of their own.

## What to do

1. A signed record document (the receipt and its signature, as a person downloads it or an integration exports it) is verified with `verify_signed_record` — before sign-in and without an account, storing nothing. The answer says whether the signature verifies against the published key for its version, and why not if it does not.
2. A record the person holds in Overturo is read with `get_consent_record` and, for a verification reference on a receipt, checked with `verify_record`.
3. For a public application's flow, `list_public_flows` and `get_public_flow_disclosures` read what the decision screen presents, by the application's publishable key, before sign-in.
4. The person's own records, from their personal account: `list_my_consents` names the organisations holding a consent of theirs, `get_my_consent` reads what they agreed to with one of them, `get_my_data_home` names their data's legal home, and `withdraw_consent` withdraws one — the person decides on the Trust Surface before a withdrawal is written.
5. The person's own data rights requests, from their personal account: `list_my_data_requests` lists them with their state, their deadline and, once answered, the answer's ground and whether the organisation wrote a message, which the person reads on their request page, not here; `file_my_data_request` files one with an organisation that holds a record about them, of a kind the request form offers, naming the record by its id (from `get_my_consent`), and the consent on it, when the request is about one — a consent is named only with its record; `cancel_my_data_request` cancels one still open. Filing and cancelling wait: the person decides on the Trust Surface, and the organisation hears of a filing only after that. A description of the request is added on the request form, not here.

## What to show the person

Whether the record verifies, the key version it was signed with, what the record says (the purposes, the decision, the date), and the reference to quote. For a request of their own: its kind, the organisation, its state and its deadline, and, once answered, where to read the organisation's message.

## Never

- Never call a record genuine when the verification failed or the key version is unknown.
- Never alter a document before verifying it.
- Never file or cancel a request the person did not ask for, and never put their words into one.
- Never paste a token or a credential anywhere.
