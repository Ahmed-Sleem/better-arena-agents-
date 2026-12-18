# Arena Swarm — Discussion Brief

**Status: full-system plan; implementation has not started.**

## Your selected direction

- Use the **same project repository connected to Arena** for code and coordination. Preserve that project's existing public/private setting.
- Start with one leader and two workers, only if account concurrency allows.
- Use desktop Chrome.
- Include Telegram in the complete release from the beginning.
- Do not release a demo or MVP. Phases are internal construction and verification; launch only when the complete system passes its gates.
- No manual owner approval for PR merges. **Every individual integration commit gets its own one-commit PR**; auto-merge only after separate leader review and all required tests/security checks pass. Workers never push to the default branch.
- If the `swarm-bus` branch cannot be used, pause and re-plan; don't silently switch to another store.
- You will review Arena's current Terms before any browser interaction.
- Target “a few seconds” for live status; the plan measures that as a bus change appearing in the awake desktop Control Center within **5 seconds at p95**.

## Simple architecture

The connected project repo is the shared record: application changes use isolated task branches; messages, queue and handoffs use `swarm-bus`. The desktop extension checks that branch every few seconds with conditional GitHub API requests. GitHub Actions handle CI/referee/auto-merge, but are not the low-latency status path. Telegram provides group commands and notifications, with one polling owner.

**Important limit:** this can make repository status fresh within seconds if testing confirms it. It cannot make Arena conversations push messages to agents. A human still has to approve/send a batch into Arena, and the desktop browser must be open and awake. Agent thinking, commits, Actions and networks add delay; hard real-time is not promised.

## Safe auto-merge rule

Workers only open PRs; they never push directly to the protected default branch. Each integration commit must be complete and independently valid. A PR can auto-merge only after a separate leader/reviewer decision and all exact-SHA acceptance, CI and security checks pass. No bypass or merge of broken intermediate code. This is stricter than “merge on completion” and adds substantial overhead, but follows your per-commit choice.

## Main blockers

1. Test Arena/GitHub branch access, Actions permissions, real Arena selectors and prompt limits in the actual connected repository/account.
2. Measure the 5-second p95 status-freshness target and API cost/rate usage; if it cannot be met safely, stop and bring back alternatives.
3. Resolve the spec's conflicting status-file ownership and replace “exactly once” with a safe reconciliation process for ambiguous sends.
4. Your Terms review must happen before Arena DOM interaction is enabled.
5. A completed task often needs multiple dependent changes. If each integration commit must independently pass, plan the change as one self-contained commit or stop rather than merging an incomplete intermediate state.

## Best reuse

Use Skainet Bridge as a reference for extension organization and selector tests; its MIT license allows carefully attributed reuse, but its broad local-machine bridge is unnecessary. Use AATM only for design lessons; GitHub found no license, so do not copy its code without permission. Details: `docs/research/REUSE_AUDIT.md`.

Your selected options and remaining evidence gates are recorded in `docs/DECISIONS.md`, `docs/RISK_REGISTER.md`, and the full `docs/IMPLEMENTATION_PLAN.md`.
