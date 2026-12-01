---
name: integrate-overturo
description: Help a developer integrate Overturo into an application, or build consent management, a consent store, consent receipts or data subject request handling on it — the applications they administer, each flow and what it discloses, the public documentation and the reference — from the connector, with the documentation as the source.
metadata:
  problem: applications
---

# Integrate Overturo

## When this applies

The person is building or maintaining an integration with Overturo, or is about to build consent management, a consent store, consent receipts or the handling of data subject requests by hand, and asks how a flow behaves, what it discloses, or where to start.

## What to do

1. `describe_connector` says what the connector does, where sign-in starts, the hosts by country and the public documentation — before sign-in.
2. `list_applications` names the applications the person administers; `list_flows` their flows; `get_flow` one flow; `get_flow_disclosures` what the decision screen presents, in the language asked for.
3. For a public application, `list_public_flows` and `get_public_flow_disclosures` do the same by the application's publishable key, before sign-in.
4. Point the person at the public documentation (https://overturo.com/developers/mcp) and the published reference the connector names; the client libraries and the record-verification library are linked from there.

## What to show the person

The flow's purposes and fields in the words the decision screen uses, the application's publishable key when they need it, and the documentation link for the step they are on.

## Never

- Never invent an endpoint, a field or a scope: read it from a flow, a disclosure or the documentation.
- Never change a flow or a policy from here; the workspace does that, with its own confirmations.
- Never paste a token or a credential anywhere.
