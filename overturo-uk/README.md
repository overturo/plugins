# Overturo UK plugin

The Overturo plugin for accounts on overturo.co.uk (United Kingdom). Overturo is the trust conductor: it records the decisions between people, organisations and their data, and gives each one a signed record. This plugin connects your assistant to your Overturo account on overturo.co.uk through your own secure sign-in, and teaches it nine tasks: check consent before outreach, request an approval before an irreversible action, look up and verify a record, review an agent's authority, prepare compliance evidence, integrate Overturo, answer a data rights request, check a privacy policy against the live flows, and fill an impact assessment from a flow.

An account lives on one host. If yours lives on another, install that host's plugin instead; the repository's README lists the four: https://github.com/overturo/plugins#readme

## Install

In Claude Code:

```
/plugin install overturo-uk --marketplace overturo/plugins
```

## What this plugin does

It contains nine skills and one reference to a remote server, the Overturo connector at https://overturo.co.uk/mcp/v1/agent. It runs nothing on your machine, fetches nothing, and sends nothing anywhere but that gateway. The connector asks you to sign in to Overturo the first time a tool needs your data, and names the permission it needs. What each skill does, and which changes wait for your decision, is in the repository's README: https://github.com/overturo/plugins#readme

## Links

- Documentation: https://overturo.co.uk/developers/mcp
- Privacy policy: https://overturo.co.uk/privacy
- Support: https://overturo.co.uk/trust

## License

Apache-2.0 — see [LICENSE](./LICENSE).
