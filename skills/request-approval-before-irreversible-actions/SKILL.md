---
name: request-approval-before-irreversible-actions
description: Before an action that cannot be undone on an organisation's behalf, request an approval through Overturo, wait for the decision, and keep the record it leaves.
metadata:
  problem: decisions
---

# Request approval before irreversible actions

## When this applies

The person is about to do something on an organisation's behalf that cannot be undone — send a campaign, delete records, change a policy, sign off a release — and the organisation's rules, or the person, call for an approval first.

## What to do

1. Describe the action in one sentence a reviewer can decide on.
2. Call `request_approval` with the application, the action and the approvers. Name the people the person asks for, by the email they use on the account or their member id. Ask "admins", every administrator of the account, only when the person asks for the administrators. A request that names only the person asks for their own confirmation; on an account where no one else can decide, the refusal names their member id.
3. Wait for the decision with `wait_for_decision`, or read it later with `get_decision`. The person's own pending decisions are listed by `list_pending_decisions`.
4. If the request is no longer needed and the person decides so, `cancel_approval_request` ends it. It cannot be reopened, and it runs at once unless the account asks for a confirmation: ask the person before calling it.
5. Act only once the decision says approved, and keep the decision id with the record of the action.

## What to show the person

The request's state, who is to decide, the deadline, and — once decided — the outcome and the decision id.

## Never

- Never approve, deny or counter a request yourself: the person decides, on the Trust Surface.
- Never proceed on a pending, denied, expired or cancelled decision.
- Never paste a token or a credential anywhere.
