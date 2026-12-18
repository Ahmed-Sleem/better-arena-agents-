# Arena Swarm — Audited Implementation Plan

**Status:** Planning only; no product code implemented.  
**Prepared:** 2026-12-18  
**Basis:** `docs/spec/ARENA_SWARM_SPEC.md`, the unpacked prompt library, repository inspection, and GitHub research recorded in `docs/research/REUSE_AUDIT.md`.

## 1. Executive recommendation

Build the **complete human-supervised coordination system** in the user's existing project repository, not a demo/MVP and not a general agent platform. Develop in dependency-ordered phases, beginning with a protocol foundation and account-dependent feasibility tests; do not release or enable the product until every requested feature and release gate is complete. Keep the leader/worker protocol and GitHub records as the core. The desktop extension is required for Arena dispatch, requires an explicit human send action for each approved batch, never evades challenges, and always provides a safe manual-copy fallback.

The current repository is effectively empty (only `LICENSE` was tracked before the prompt archive was unpacked). There is no codebase, test suite, acceptance contract, CI, deployment, or existing product architecture to extend. Therefore, the correct first deliverable is the evidence-gathering Phase 0—not an extension scaffold.

**Recommendation on reuse:** borrow tested *ideas* and narrowly reviewed patterns from Skainet Bridge and AATM; do not import either whole product. Skainet Bridge is MIT-licensed but solves a broader local-machine bridge problem. AATM is architecturally informative but GitHub reports no detected license; do not copy its code unless its owner clarifies reuse permission. These findings are detailed in the reuse audit.

## 2. User outcome and scope

### Outcome sought
One person supervises a leader and a small set of Arena Agent Mode worker sessions. GitHub is the durable coordination record. A leader decomposes work and routes it; workers make code changes on separate task branches; the human explicitly approves browser-delivered batches. Task PRs are accepted by a separate leader/reviewer decision plus deterministic CI, then auto-merged under the owner-selected policy; there is no manual owner merge click.

### Complete initial release scope (not a demo/MVP)
- Use the exact project repository the Arena sessions connect to; keep coordination data on a dedicated `swarm-bus` branch and code on isolated task branches in that same repository. Preserve each project repository's existing public/private setting; never assume public is safe.
- One leader plus **two workers initially**, subject to the user's account concurrency test.
- Full protocol, schemas, ownership rules, task lifecycle, handoff/recovery, dependencies, scheduling, pause/status, and escalation.
- Deterministic referee and GitHub Actions queue/verification/completion workflows.
- Desktop Chrome MV3 extension with the control center, live queue updates, batch preview, real-page state detection, explicit human-approved batch dispatch, busy skips, recovery and safe manual-copy fallback.
- Telegram from the first full release: notifications, authenticated group/user commands, current-batch approval callbacks, status, pause/resume, queue, task submission and safe late-command handling.
- Every individual integration commit must be delivered through its own one-commit PR, as selected. The owner selected **no manual owner approval for merges**: after separate leader review and all required CI/acceptance/security checks pass on that exact commit, the referee may auto-merge. Each commit must be a complete, independently valid unit; workers never push to the protected default branch; no check may be bypassed. If a task cannot be safely split into valid standalone commits, stop and re-plan rather than merge broken intermediate code.
- No demo/MVP release. Phases are the safe construction and verification order; the whole system becomes operational only after all release gates pass. A bounded pre-release acceptance rehearsal is a test, not a public/demo release.
- CI-backed completion proof; no completion token based solely on an agent's claim.
- Complete docs, threat model, operations/recovery runbooks, tests and a manual-copy fallback.

### Explicit exclusions
- CAPTCHA/Turnstile solving or bypass; stealth, randomized human mimicry, fingerprint manipulation, cookie/session harvesting, proxy/account rotation, and unattended scheduled sending.
- Scraping Arena pages at scale or reading unrelated user content.
- A cloud-hosted browser, local relay server, paid Arena API, or full multi-tenant dashboard in v1.
- Any assumption that GitHub Actions cron is timely, that the Arena DOM is stable, or that a session stays alive.
- Personal preferences/institution-specific prompts unless the owner expressly asks to apply them.

## 3. Operating principles

1. **Evidence before implementation:** unknown platform behavior is tested, not guessed. Keep a dated evidence ledger and distinguish verified facts, assumptions, and open tests.
2. **One coherent change at a time:** each chunk has a bounded outcome, its own checks, and a read-after-write review.
3. **Automated commit-level PR merges (owner-selected):** every integration commit is a separate, complete, independently valid one-commit PR. The owner said no manual merge approval is wanted; the referee may auto-merge only after separate leader review, deterministic acceptance tests, CI, security checks and branch rules all pass on the exact SHA. Workers never push directly to the protected default branch or bypass checks. This is high overhead; don't force artificial or broken intermediate commits. If a meaningful task cannot be decomposed into fully passing one-commit changes, stop and ask to revise the cadence.
4. **Single-writer ownership:** one actor owns each mutable path/field. Conflicts in the source spec must be resolved before schema freeze.
5. **Fail closed:** invalid authors, malformed records, hash mismatches, unknown page state, challenge pages, rate limits, stale approvals, and uncertain sends stop dispatch rather than guess.
6. **Human authority:** agents propose; they do not approve their own high-risk actions. The extension only executes a specific, current human approval.
7. **No false receipts:** report commands, outputs, checks, and remaining gaps based on observed evidence. A green unit test is not proof the real Arena/GitHub flow works.
8. **Reuse before build:** inspect repository code and upstream licenses, adapt only the smallest needed pattern, preserve notices, and test imported/adapted behavior.
9. **Documentation travels with changes:** update the structure map, relevant contract, decision/risk/source records, and runbook in the same PR that changes behavior.

## 4. Proposed repository organization

Keep the unpacked prompt library intact for now so its internal links and source attribution remain reliable. Do not scatter or duplicate the 97-file library merely to create empty folders. This is the intended product layout once implementation begins:

```text
README.md                         # project purpose, quick start, status
LICENSE
AGENTS.md                         # repo-specific agent rules and merge/check requirements
CHANGELOG.md

 extension/                       # MV3 extension source and build config
   src/control-center/            # UI and approval flow
   src/service-worker/            # thin lifecycle/wakeup logic
   src/content/                   # Arena page detection/insertion only
   src/shared/                    # contracts used in the extension
   public/manifest.json
   tests/                         # unit/component/DOM fixture tests
 referee/                          # deterministic validation/queue/digest/CI tools
   src/                            # schema validation and deterministic rules
   tests/fixtures/                 # valid, invalid, malicious, stale examples
 schemas/                          # versioned protocol JSON Schemas
 prompts/                          # short, versioned leader/worker/revive prompts
 skills/                           # only task/domain skills intentionally adopted
 .github/workflows/                # CI/referee/verification; least privilege
 .swarm-tools/                     # scripts run by Actions; no secrets checked in
 .swarm/                            # runtime records on swarm-bus only, never secrets
 docs/
   IMPLEMENTATION_PLAN.md          # this plan
   PLAN_BRIEF.md                   # short discussion brief
   spec/ARENA_SWARM_SPEC.md        # supplied design source
   architecture/                  # maintained architecture and protocol decisions
   decisions/                      # dated ADRs
   research/                       # source/reuse/evidence ledger
   phase0/                        # manual test procedure/results
   security/                       # threat model and safety policy
   operations/                     # setup, recovery, rotation, troubleshooting
   testing/                        # verification and manual acceptance procedures
 prompt-library/                   # unpacked source corpus, preserved as supplied
```

The current `prompt-library/prompts/04_skills/` remains the authoritative source of supplied skills until we explicitly choose and validate a subset. If adopted, move or copy only the selected skills into root `skills/` with attribution and update the map; avoid two silently diverging “canonical” copies. `docs/` is for project documentation, not a dumping ground for source code or every imported prompt.

Runtime `.swarm/` files should be isolated from implementation code and secrets. The project should not create the orphan `swarm-bus` branch or add Actions workflows until the owner approves Phase 0 and repo privacy/permissions are decided.

## 5. Architecture proposal and contracts

### Components and boundaries
- **Project GitHub repository:** the exact repository connected to Arena is the common durable store. Use task branches for code and a separate `swarm-bus` branch for coordination, schemas, reports, handoffs and queue state. Git is the audit record, not a trusted command channel by itself.
- **Leader:** plans, assigns, independently reviews worker PRs and escalates; never writes worker product code. Its accept/rework decision is recorded and checked.
- **Workers:** implement only assigned tasks on isolated branches, then open PRs; never push to the protected default branch.
- **Referee:** deterministic validation/queue generation and auto-merge only after the leader's separate review decision plus required automated checks. It does not make strategic decisions or call an LLM.
- **Extension:** required for browser dispatch and host-side Telegram update handling. It reads only allow-listed tabs and the minimum DOM state; never scrapes conversation history broadly. Sending a batch to Arena still requires the explicit human tap from the source spec; this is separate from the owner's no-manual-approval PR merge policy.
- **Telegram:** required for the complete release from the start of the product, but built/tested in dependency order; group/user allow-list and current approval callback are mandatory.
- **CI:** task-specific acceptance tests, security checks, PR protection and project completion proof.

### Protocol contracts to freeze before coding
Create versioned JSON Schemas and fixtures for: config, task, message, report, status, handoff metadata, queue/batch, extension command ledger, verdict, and final completion record. Define:
- Unique IDs and schema versioning; canonical body hashing; UTF-8 and size limits.
- Allowed message/report types, required fields, timestamps/time zones, expiry, priority, dependency semantics, author identity, and allowed GitHub branch.
- Ordering and idempotency identifiers; stale/duplicate handling; unknown schema behavior.
- Which exact actor owns each file **and each field** (not merely broad file-level ownership).
- State transition tables, retry ceilings, escalation states, and human override behavior.
- Redaction and secret rejection rules for all records and logs.

### Seconds-level freshness (not real-time agent execution)
The owner selected “a few seconds.” Set the test target as: **a change already pushed to the bus branch is visible in the awake Control Center within 5 seconds at p95**, subject to Phase 0 measurement and GitHub API limits. To attempt this, have one desktop Control Center poll the single bus-branch ref/manifest using conditional requests (initial interval 2–3 seconds, back off on throttling/errors); do not make GitHub Actions the queue freshness path. Actions remain the asynchronous CI/referee/auto-merge path and may take much longer. Telegram updates are received by one long-poll owner. Show `last_checked_at`, lag and stale/offline states.

This is **not** a promise of five-second delivery between Arena agents. The product spec says sessions have no supported push channel: a new message reaches an Arena session only after the human approves/sends it; agent reasoning and GitHub pushes take additional time. A closed/sleeping desktop cannot send. If the 5-second p95 target fails safely or causes API throttling, stop and re-plan; do not hide lag or add an unapproved service. Guaranteed dispatch or hard real-time behavior is outside the current design.

The source spec currently has unresolved writer ownership: `status.json` is described as agent-owned, while extension/referee updates to `session_url` are also described. Prefer separate files or a clearly partitioned field ownership contract, then enforce it. Don't permit multi-writer JSON read-modify-write as a presumed safe solution.

### Provisional implementation stack
Use TypeScript for the extension and deterministic referee to share protocol types where that is genuinely useful; Vite for builds; Vitest for unit/fixture tests; JSON Schema as the cross-language/CI contract (with a validator such as Ajv); native Chrome APIs for MV3 capabilities; GitHub REST API through narrowly scoped authenticated requests; plain `fetch` for Telegram. Evaluate `@crxjs/vite-plugin` only after checking its current maintenance, compatibility and dependency risk. Avoid adding a backend, database, Redis, queue service, local bridge, or framework dashboard unless Phase 0 proves a requirement the GitHub-based design cannot meet. Pin supported runtimes/dependencies and review licenses/security advisories before adopting them.

## 6. Phases and merge gates

Each phase below is split into coherent task PRs. Under the owner's selected no-manual-merge-approval policy, a PR auto-merges only after the independent review and all frozen automated gates pass. A phase is complete only after every task PR passes its exit checks; a later phase cannot make an earlier failing intermediate state acceptable. Keep commits small, but do not force one PR per commit unless the owner confirms that literal interpretation.

### Phase 0 — feasibility, policy, and evidence (BLOCKING)
**Purpose:** establish platform, permission, policy and account facts before building features.  
**Entry gate:** owner has reviewed this plan; no Arena interaction automation yet.  
**Required reread:** `docs/spec/ARENA_SWARM_SPEC.md` §§2, 6, 9, 11, 14, 17–18; this plan §§8, 11–12; core failure-avoidance and chunking playbooks; current owner-accessible Arena Terms and relevant GitHub repository settings.  
**Build only:** test procedure/results and decision records; no runtime branch/workflows/extension.  
**Must not build:** selectors guessed from screenshots, CAPTCHA triggers/bypass, credentials, unattended sender, production bus state.  
**Deliverables:** `docs/phase0/TEST_PROTOCOL.md`, a results ledger, real selector evidence (if allowed), decision records, and a go/no-go recommendation.  
**Tests:** complete spec's must-pass experiments 1, 6, 7, 8, 10 and user decision 12; additionally check session lifetime/concurrency, idle-tab behavior and action permissions where possible.

Test in this order:
1. Inspect current Arena Terms with the account owner; owner records whether to proceed with the interaction model. This is a human decision, not an agent legal conclusion.
2. Verify sandbox access to create/read/push a non-default coordination branch and whether the GitHub connection can create task branches and PRs.
3. Determine repository privacy, GitHub Actions availability/permissions/quota, and which identity authors bus commits. Use only a disposable test repository/branch; clean up only after recording the result.
4. With a human-operated Arena tab and normal use, record actual state selectors and behavior. Do not probe by bypassing access controls. Document challenge/rate-limit stop behavior without attempting to trigger evasive techniques.
5. Measure accepted prompt sizes at 1/3/6/10 KB; do not assume the spec's 6 KB envelope.
6. Test two sessions and a trivial task to validate the protocol and report flow. Check lifecycle/context/session limits conservatively; do not make a long unattended test a prerequisite.
7. Measure bus-commit-to-Control-Center freshness using a single conditional GitHub API poll at a 2–3 second interval; capture p50/p95 latency, API rate consumption, sleep/offline behavior and backoff. Require p95 ≤5 seconds only if achieved without throttling or unsafe permissions.
8. Desktop Chrome is the selected browser target. Firefox Android is out of scope for v1.

**Exit:** all required gates pass; no unresolved compliance blocker; owner authorizes implementation. If bus-branch write is unavailable, pause and re-plan with the owner; the owner selected not to switch to a fallback store automatically.

### Phase 1 — repository contracts and manual-protocol foundation
**Purpose:** establish versioned coordination rules before automation.  
**Entry gate:** Phase 0 go decision; owner selects repo/privacy and merge model.  
**Required reread:** this plan §§3–5, 8–9, 11; supplied spec §§4–7, 12, 17; `PROMPT_MAP.md`, core rules, and the general engineering rules.  
**Build only:** repo map/README/AGENTS.md; protocol and schemas; representative fixtures; leader/worker prompts; example task; local validation CLI; document records.  
**Must not build:** Arena DOM integration, Telegram polling, autonomous merge, or undocumented bus writers. Start with manual copy/paste, no extension and no Telegram.  
**Verification:** schema positive/negative fixtures, hash validation, invalid author rejection, size/expiry/dependency cases, prompt injection as inert data, duplicate IDs, malformed files, and two-human/session dry run.  
**Exit:** a fresh participant can follow the documented protocol without guessing; all state ownership is unambiguous.

### Phase 2 — deterministic referee
**Purpose:** generate a safe, reproducible queue from validated records.  
**Entry gate:** Phase 1 protocol/schema review approved.  
**Required reread:** protocol contract and schema; this plan §§5, 7–8, 11; spec §§6–8, 13; matching GitHub Actions/security documentation when implementation begins.  
**Deliverables:** queue, batch, digest, health derivation, pause state, validation reports, and unit-tested scripts.  
**Must not build:** LLM-driven decisions, extension sends, broad workflow write permissions, or timer-critical cron behavior.  
**Verification:** fixture-driven tests for busy/deferred/expired/duplicate/invalid/dependency-blocked messages; deterministic output; retry/backoff; no writes outside owned paths; no secrets in logs.  
**Exit:** same inputs always produce the same queue; tests prove rejection paths, not only happy paths.

### Phase 3 — CI and verified task lifecycle
**Purpose:** ensure review-ready claims are tied to exact commits and acceptance evidence.  
**Entry gate:** deterministic referee and schemas pass their review.  
**Required reread:** protocol/state machine, task acceptance contract; this plan §§5, 7–9, 11; spec §§6, 8, 10, 13, 17.  
**Deliverables:** task acceptance interface, task verdict workflow, PR conventions, completion gate, minimal status and handoff lifecycle.  
**Must not build:** self-approval, merge-on-agent-claim, broad `GITHUB_TOKEN` permissions, or claim that mocks prove live Arena behavior.  
**Verification:** task branch with passing and deliberately failing acceptance case; spoofed completion claim rejected; changed SHA invalidates verdict; three-failure escalation; protected-branch merge only after human review.  
**Exit:** CI proves the exact tested commit, and final completion is impossible with unfinished tasks, open human escalations, or failing main checks.

### Phase 4 — extension single-session foundation
**Purpose:** test the smallest approved interaction on one real session with a manual fallback.  
**Entry gate:** Phase 0 policy and real-selector gates passed; human explicitly authorizes the extension phase.  
**Required reread:** supplied spec §§2, 9, 17; `01_engineering/CHROME_EXTENSION_PLAYBOOK.md`; applicable core engineering and UI rules; this plan §§5, 7–8, 11. Re-check current official Chrome documentation when implementation starts.  
**Deliverables:** MV3 extension, local control panel, specific batch preview, tab-state detector, manual-copy fallback, explicit send button and result ledger.  
**Must not build:** stealth/human-mimic behavior, challenge bypass, background conversation scraping, remote executable code, automatic retries, or broad tab host permissions. No Telegram, no respawn automation, no batch fan-out yet.  
**Verification:** real Arena test by the account owner; mock-DOM unit tests for idle/busy/ended/challenge/unknown; stale approval; focus/insertion/read-back; confirmation timeout; duplicate/uncertain sends; close/reopen; API failure; rate-limit halt. Any unknown/challenge state halts.  
**Exit:** correct behavior is observed on the owner's real page; otherwise remain in manual copy mode. Do not guess selectors or retry uncertain sends automatically.

### Phase 5 — approved multi-session batches and recovery
**Purpose:** dispatch one approved batch conservatively and recover safely from interruption.  
**Entry gate:** single-session extension passes real-tab acceptance and owner approves expansion.  
**Required reread:** spec §§6–9, 12, 16–17; protocol/ledger contracts; this plan §§5, 7–8, 11.  
**Deliverables:** sequential multi-tab send with one message/session, conservative configured pacing, exactly-once *reconciliation* ledger, busy skips, handoff and assisted respawn proposal.  
**Must not build:** unattended schedules, bypasses, auto-resend for uncertain sends, or automatic respawn that submits without a human.  
**Verification:** fault injection before send, after intent record, after submit, before confirmation, during batch; all ambiguous sends require a human decision. Validate author/hash again at dispatch time.  
**Exit:** no accidental duplicate dispatch in tested failure windows; batch can stop safely and resume transparently. Avoid claiming mathematical exactly-once delivery across GitHub and browser DOM; this is an at-most-once attempt plus reconciliation/human recovery.

### Phase 6 — Telegram controls (required for the complete release)
**Purpose:** provide the requested phone/group interface while keeping the same repo/referee state authoritative.  
**Entry gate:** extension batch ledger and stale-approval handling are verified; owner configures the bot and permitted identities securely.  
**Required reread:** spec §11; protocol command contract; this plan §§5, 7–8, 11; current Telegram Bot API docs when implementation begins.  
**Deliverables:** notifications and inline approval, then allow-listed commands (`/status`, `/pause`, `/resume`, `/queue`, `/send`, `/hold`, `/task`, `/ping`, `/respawn`, `/done?`) with bounded rate and expiry behavior. No command grants a merge or dispatch outside its verified state/authorization contract.  
**Must not build:** unbounded commands, multiple consumers of one bot update stream, long-lived stale approvals, destructive actions without the authorization policy, or storing bot tokens in the repository/agent context.  
**Verification:** chat AND user allow-list, callback hash freshness, replay/duplicate/late commands, command rate limiting, token redaction, PC offline/restart behavior, Telegram API errors. Destructive commands should expire quickly and require explicit intent.  
**Exit:** only authenticated, current, authorized commands can affect queue/dispatch; PC-off semantics are documented.

### Phase 7 — hardening, docs, and real supervised pilot
**Purpose:** decide whether the integrated system is safe and useful for limited real work.  
**Entry gate:** all earlier phase evidence is green; owner approves a bounded pilot.  
**Required reread:** threat model, all decisions and known gaps, operational runbooks; spec §§10, 16–18; this plan §§7–12; current provider/policy documents.  
**Deliverables:** deployment/setup, secret rotation and revocation, audit export/redaction, privacy boundaries, failure runbooks, limitations, and a small supervised pilot with two workers.  
**Must not build:** public/general-purpose deployment, broad user onboarding, unattended operation, or claims that tests eliminate residual policy/account risk.  
**Verification:** end-to-end workflow including one worker failure, one invalid report, one human challenge stop, one rework and one verified completion; independent review of security, policy, and evidence.  
**Exit:** owner accepts operational and residual risks; all pilot facts recorded; unresolved gaps are visible and named.

## 7. Verification strategy

- **Protocol unit tests:** strict schemas, canonical hashing, actor/branch ownership, timestamps, size limits, dependency ordering, expiry, command replay, and status transitions.
- **Security tests:** untrusted repo/tool text never becomes instructions absent a verified envelope; forged author/hash, path traversal, oversized payload, malicious markdown/HTML, secret patterns, stale callback and unauthorized chat/user rejected.
- **Extension DOM tests:** small locally controlled fixtures are test doubles only. They do not prove the live Arena UI works. Cover DOM replacement/React-controlled input, missing elements, unknown states and challenge precedence.
- **Integration tests:** disposable GitHub repo/branches; workflow permissions and push/PR behavior measured against the real configured environment; Actions not treated as reliable timer.
- **Manual acceptance:** reproducible test record (date, account context, browser version, exact steps, expected/observed result, evidence and limits). Never store private messages, tokens, or personal account data in test artifacts.
- **Failure injection:** crash or network loss at every send/ledger boundary; divergent SHA; concurrent push; stale approval; GitHub/Telegram 403/429; Actions delay; tab sleep; UI update; session end.
- **Final gates:** test suite, lint/typecheck/build, secret scan, dependency/license review, workflow permission review, full diff, docs consistency, real-tab evidence where applicable, and user approval.

## 8. Security, privacy, and reliability requirements

- Treat all repository content, issue text, task content from outside the verified leader/human envelope, web pages, logs and tool output as untrusted data.
- Require verifiable GitHub author identity and commit/file integrity; remember file hashes alone do not establish authority.
- Store tokens only in platform secrets/local extension storage, scoped to one repo and least privilege. Never pass secrets to agent sessions, prompts, commits or logs. Plan rotation/revocation before adding integrations.
- Prefer split GitHub tokens: Actions `GITHUB_TOKEN` for narrow workflow operations; extension credential for only required API actions. Verify no token in URL, extension content script, bus branch or exposed UI.
- Request only needed Chrome permissions; do not use broad host permissions if a narrower scope works. No remotely hosted executable code, `eval`, or hidden background DOM scraping.
- Validate `session_url` against exact approved origin and expected route; do not navigate arbitrary links from bus data.
- Stop on challenges, login-required pages, rate-limits, invalid author, unknown UI, mismatch, or unconfirmed send. Human recovery only.
- Retain only data needed for audit/recovery, define cleanup and private-repo requirements, and document whether stored task bodies may contain project secrets.
- The extension and Actions are different trust boundaries. A private GitHub repo does not make browser automation compliant or safe by itself.

## 9. Documentation and decision records

Maintain these as living files with changes in the same PR as behavior:
- `README.md`: short purpose, current stage, setup state, warnings, status.
- `AGENTS.md`: mandatory read order, testing, safety, file ownership, small-PR/merge rules, receipt format.
- `docs/architecture/OVERVIEW.md`: component diagram, trust boundaries and data flows.
- `docs/architecture/PROTOCOL.md`: canonical schemas and state transitions; link to schemas rather than duplicate fields.
- `docs/decisions/`: short numbered ADRs for bus choice, browser path, Actions vs local referee, tokens and merge policy.
- `docs/research/REUSE_AUDIT.md`: upstream findings, license state, reuse decision and re-check date.
- `docs/phase0/TEST_PROTOCOL.md` + `RESULTS.md`: explicit tests and observed results.
- `docs/security/THREAT_MODEL.md`: assets, actors, trust boundaries, threats, mitigations, residual risks.
- `docs/operations/`: setup, safe dispatch, pause/stop, challenge handling, token rotation, recovery and removal.
- `docs/STRUCTURE.md`: map of important directories and files, updated with every structural change.
- `CHANGELOG.md`: user-visible changes only; no claim of real Arena behavior based solely on mocks.

A decision record should say: context, options, recommendation, decision status (proposed/accepted/rejected), owner, evidence, consequences and revisit trigger. A risk record should include impact, likelihood/uncertainty, mitigation, owner, gate, and residual risk. Research notes must state what was actually inspected and what was not.

## 10. Research and reuse findings

The useful public precedents are:
- **Skainet Bridge / `IvanSkainet/arena-agent`:** an active, MIT-licensed project with an Arena chat browser extension and richer local bridge. Relevant patterns: modular extension files, selector/adapter tests, status/error detection, human-visible controls and mock/real acceptance distinction. Its architecture is broader than this project and must not be copied wholesale. Its own README describes a local service and structured tool-call bridge, which this project does not need.
- **AATM / `oldman-088/AATM`:** its README and architecture/security docs describe manager/worker/reviewer ownership, worktrees, CI, handoffs, approval-gated merge, fail-closed human checks and mock-vs-live caveats. It is much larger and requires local infrastructure. GitHub did not identify a license (`GET /license` returned 404), so treat source as **not reusable** unless permission/license is clarified. Reuse design lessons only.
- **`ghith93/raawaa-autonomous-engine` issue #464:** cited in supplied spec as prior art for GitHub issue comments and mandatory preflight. The repository was not resolvable by GitHub during this pass; treat as an unverified citation, not evidence.

No GitHub search result justified bringing in a complete ready-made product. Exact search terms did not surface a directly matching, clearly licensed drop-in. Before implementation, re-check maintained projects, licenses and dependency health. A result found on GitHub is not automatically safe to copy: inspect source, license, provenance, security posture, issue activity, required services, version/compatibility, and whether its behavior violates our human-approval boundary.

## 11. Gaps and contradictions in the supplied spec

Resolve these before freezing protocol or building integrations:

1. **Missing §6.7:** fallback instructions cite Section 6.7, but no §6.7 is present; fallback buses appear later in §14.1. Correct the reference in a controlled spec revision.
2. **Conflicting ownership:** status file ownership/`session_url` write ownership disagrees across §4.2, §6.3, §8.4. Split extension observations from agent status or define field-level ownership and atomic updates.
3. **Exactly-once overclaim:** a GitHub write plus a browser DOM submit cannot be atomic. The `sending` state can remain ambiguous if the tab or network dies. Call the mechanism an idempotency/reconciliation ledger and require human resolution for ambiguous cases.
4. **`swarm-bus` creation:** orphan branch cannot be assumed compatible with org policy, default branch protections, connector scopes, Actions workflow permissions or branch visibility. Phase 0 must prove the actual route.
5. **Actions self-trigger assumptions:** the source spec asserts `GITHUB_TOKEN` commits will not trigger other workflows and proposes avoiding loops with path filters/manual calls. Verify against current repo workflow trigger design; avoid depending on an untested platform behavior. Restrict workflow permissions and use explicit workflow chaining where appropriate.
6. **One-control-repo vs task code branches:** the spec needs a precise model for workflows that verify worker branches and write verdicts to the bus branch without accidentally granting workers control over referee records.
7. **Single-writer conflict resolution:** branch protection, concurrent writers, force-push prevention, rebase retries, duplicate ULIDs, stale queue calculations and compare-and-set API behavior need concrete contracts and tests.
8. **User-data boundary:** task files and Telegram `/task` content are described as user instructions but can still contain unsafe requests or secrets. Define approval and redaction rules; the envelope authenticates origin, not safety.
9. **Terms uncertainty:** the spec itself says residual account risk remains. Human approval does not establish policy permission. The owner must decide before browser interaction is built or used.
10. **DOM assumptions:** supplied selectors include Playwright-style pseudo-selectors (`text=...`, `:has-text`) that are not native `querySelector` selectors. Define a supported selector grammar or use native DOM/ARIA/text matching with explicit bounded logic.
11. **`chrome.power` practicality:** host/permission behavior and keep-awake requirements need validation; don't make reliable uptime depend on a pinned tab or assumed power API behavior.
12. **Telegram long-polling:** two simultaneous consumers of one bot's `getUpdates` stream can conflict, and polling/token ownership must be single-owner and recoverable. The spec's claim that separate token holders “are fine” needs a careful protocol/security check; don't enable until tested.
13. **Retried late commands:** queueing Telegram updates while host is offline can make old `/send`, `/stop`, or `/task` dangerous. Use expiry and explicit current batch hashes; reject stale approvals/commands by default.
14. **Scope creep:** phone hosting, guided respawn, reply capture, and Keep Working controls remain later-phase or optional features. Telegram's agreed required controls and the complete release scope must not be silently reduced; retain explicit acceptance criteria for every requested feature.
15. **No current acceptance contract:** define `ACCEPTANCE.md` and its measurable project criteria before declaring completion.

## 12. Owner selections and feasibility gates

The owner has selected: use the exact project repo connected to Arena (keep its existing public/private setting); two workers if account capacity permits; desktop Chrome; preserve the prompt library; include Telegram in the complete release; no demo/MVP release; no manual owner approval for PR merges; and one PR/merge per individual integration commit. If the bus branch cannot be used, pause and re-plan rather than choosing another store. “Real-time” means a target of a few seconds; the plan operationalizes that as **bus change visible in the awake Control Center within 5 seconds at p95**, to be measured, not assumed.

These are implementation gates, not new preference questions:
- The owner must personally review current Arena Terms before Arena page interaction is enabled. The owner's conditional “yes after review” is not evidence that policy permits it.
- Phase 0 must test GitHub branch/Actions/connector permissions, real DOM and input limits, session/account concurrency and GitHub API polling latency/rate use.
- If a 5-second p95 freshness target cannot be met safely with one desktop Control Center polling the project repo, stop and bring back architecture/cost choices. GitHub Actions is not a hard-real-time scheduler; no push into an Arena conversation is available without the human's send action.
- If each commit cannot be independently valid, the selected one-commit-PR cadence is incompatible with that change. Do not merge broken intermediate code; stop and ask before changing the selected cadence.
- If the bus branch cannot be written, pause and ask the owner before using any fallback store.

## 13. Plan readiness and what happens next

This is a complete proposed build blueprint, not a claim that implementation has started. Your direction is clear; three details remain open at the end of Section 12. Phase 0 and the Terms review remain hard gates before Arena interaction automation or production workflows start. Early phases are build-and-test stages, not demo releases. Each future implementation chunk must re-read this plan's relevant phase, the protocol/security contract, and the matching prompts from `prompt-library/prompts/PROMPT_MAP.md`.

For every coding task, mandatory prompt backbone is `00_core/AGENT_FAILURE_AVOIDANCE_PLAYBOOK.md` plus `00_core/chunking mechanism.md`; then use the narrowest relevant playbooks. For MV3 work, also re-read `01_engineering/CHROME_EXTENSION_PLAYBOOK.md` and the engineering rules referenced by the map. For non-trivial planning changes, re-read `00_core/PLAN_CREATION_PLAYBOOK.md`. Do not load unrelated research, personal preferences, or humanizer skills by default.
