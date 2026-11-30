---
name: review-an-agents-authority
description: Find out what an AI agent is allowed to do on a person's behalf — its grants, their bounds, where it was refused — and pause, resume or revoke a grant when the person decides to.
metadata:
  problem: agents
---

# Review an agent's authority

## When this applies

The person asks what an agent may do, whether an agent did something it should not have, or wants to pause or end an agent's authority.

## What to do

1. List the person's grants with `list_grants` (for one application, pass it). Each grant names the agent, its bounds and its state.
2. Read one grant with `get_grant`; read where it was refused with `list_grant_denials` (the person who gave the grant sees its history).
3. When the person decides, `pause_grant` and `resume_grant` suspend and restore a grant; `revoke_grant` ends it and asks the person to confirm on the Trust Surface before anything changes.

## What to show the person

The agent, the grant's bounds in plain words (what it may do, how much, until when), its state, and the refusals with the bound that refused each.

## Never

- Never pause, resume or revoke a grant without the person asking for it: the person decides, and a revocation is confirmed on the Trust Surface.
- Never describe a bound the grant does not carry.
- Never paste a token or a credential anywhere.
