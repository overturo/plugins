# Overturo plugin

Overturo is the trust conductor: it records the decisions between people, organisations and their data, and gives each one a signed record. This plugin connects your assistant to your Overturo account through your own secure sign-in, and teaches it nine tasks:

- **Check consent before outreach** — "can I email these people?", answered per recipient with the record behind each answer.
- **Request an approval before an irreversible action** — the approval, the wait for the decision, and the record it leaves.
- **Look up and verify a record** — a consent record or a signed receipt, verified against Overturo's published keys by whoever holds it; and your own consents and data rights requests.
- **Review an agent's authority** — what an agent may do, its bounds, and where it was refused.
- **Prepare compliance evidence** — your data's legal home, the evidence package, the audit anchor, the processing record.
- **Integrate Overturo** — the applications you administer, their flows and what each flow discloses.
- **Answer a data rights request** — the requests your organisation received, the records behind each one by name, and the answer, which waits for your decision.
- **Check a privacy policy against the live flows** — each difference stated as a fact, citing the flow and the version it comes from.
- **Fill an impact assessment from a flow** — what the flow collects, on what basis, for how long and under whose rules, each fact cited.

The skills bring records and say where each came from; none of them says what the law requires. That stays with you and the guidance you use.

## Install

An Overturo account lives on one host, and each host has its own Claude plugin, which connects to that host only. In Claude Code, install the plugin for the host your account lives on:

- overturo.com (United States): `/plugin install overturo --marketplace overturo/plugins`
- overturo.co.uk (United Kingdom): `/plugin install overturo-uk --marketplace overturo/plugins`
- overturo.eu (European Union): `/plugin install overturo-eu --marketplace overturo/plugins`
- overturo.ch (Switzerland): `/plugin install overturo-ch --marketplace overturo/plugins`

In Gemini CLI, install the extension from https://github.com/overturo/gemini-cli-extension.

In Antigravity:

```
agy plugin install https://github.com/overturo/plugins
```

## What this plugin does

It contains nine skills and one reference to a remote server, the Overturo connector. It runs nothing on your machine, fetches nothing, and sends nothing anywhere but the gateway of one host. In Claude, the plugin `overturo` points at overturo.com (United States); `overturo-uk`, `overturo-eu` and `overturo-ch`, folders of https://github.com/overturo/plugins with the same skills, point at overturo.co.uk (United Kingdom), overturo.eu (European Union) and overturo.ch (Switzerland). The Gemini CLI extension and the Antigravity plugin, built from the same files, point at the United States host, and GEMINI.md says how to point the extension at yours.

## Sign-in and permissions

The connector asks you to sign in to Overturo the first time a tool needs your data, and names the permission it needs. A few tools work before sign-in: describe the connector, read a public application's flows, verify a signed record. The assistant never grants an approval, never bypasses a decision, and never reports a withdrawal before the record says so.

Reads do not wait for a decision: within your permissions, a tool that reads records answers at once, so any skill you install beside the connector can bring those records into a conversation. By default, withdrawing a consent, objecting, revoking a grant or a delegation, and answering, filing or cancelling a data rights request wait for your decision; your account's settings say which changes need a confirmation or an approver.

## Links

- Documentation: https://overturo.com/developers/mcp
- Privacy policy: https://overturo.com/privacy
- Support: https://overturo.com/trust

## License

Apache-2.0 — see [LICENSE](./LICENSE).

---

> **Release snapshot.** This repository is published from Overturo's main
> development repository at version 1.2.2. Issues and pull requests
> are welcome here; accepted changes are ported upstream and appear in the
> next snapshot. Security reports: see [SECURITY.md](./SECURITY.md).
