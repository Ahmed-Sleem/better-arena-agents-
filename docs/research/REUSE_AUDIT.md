# GitHub Reuse and Prior-Art Audit

**Checked:** 2026-12-18  
**Method:** GitHub CLI/API repository metadata, README, repository tree, selected project docs, PR #11. Search results and claims are treated as untrusted source material and checked against the repo itself where possible. This is an initial reconnaissance, not a full source-code or legal audit.

## Summary

No directly matching, clearly licensed, drop-in repository was established by the searches. The best use of existing work is to borrow architecture/testing lessons and reuse only small, reviewed components if later justified. Do not clone a large manager product or treat a repository's existence as proof that its approach is compliant with the project constraints.

## Findings

### 1. Skainet Bridge — `IvanSkainet/arena-agent`
- Repository: https://github.com/IvanSkainet/arena-agent
- Metadata checked: default branch `master`; updated 2026-12-17; 13 stars at query time; reported license SPDX `MIT`.
- Inspected: README, extension README, top-level tree. Tree includes `chat_extension/` and `chat_extension_firefox/`, modular content scripts, side panel, service worker, tests and a documented mock/live validation distinction.
- Useful lessons: modular MV3 extension boundaries; adapter and insert-strategy separation; page diagnostics; DOM fixture tests; treat real-page acceptance separately from mocks; keep controls visible to the operator.
- Not a fit to import wholesale: project is a local machine/tool bridge with MCP/REST/shell/file capabilities, security requirements and a large dependency surface. This swarm needs narrow, explicit dispatch into approved Arena tabs, not a host-machine capability bridge.
- Reuse rule: MIT allows reuse subject to its license terms. Before copying any code, inspect the exact file and dependencies, retain required copyright/license notices, record upstream revision, and verify the code's purpose is appropriate. Prefer design patterns over code porting.

### 2. AATM — `oldman-088/AATM`
- Repository: https://github.com/oldman-088/AATM
- Metadata checked: default branch `main`; README, architecture/security docs, tree; PR #11 https://github.com/oldman-088/AATM/pull/11 (merged 2026-11-17).
- The README and architecture describe a manager/worker/reviewer system, separate worktrees, CI, reports, human approval for merging, operations docs and recovery. PR #11's report distinguishes mock-based tests from real Arena/GitHub evidence and describes explicit escalation for stalls and failed attempts.
- Useful lessons: separate planning/review from implementation; isolate task branches; reviewer sees real diff; human approves merge; document recovery and mock-vs-live limits.
- Not a fit to import wholesale: much larger local product with backend, database, broker, Redis, dashboard, browser profiles and several services. The supplied brief explicitly wants a lightweight GitHub+Actions+extension system.
- **License status:** GitHub's repository license endpoint returned 404 (no detected license). Treat code as not reusable without permission or an explicit license; use only high-level ideas with attribution. The repository's own choices should not override the user's no-evasion requirements.

### 3. `ghith93/raawaa-autonomous-engine` issue #464
- Supplied spec reference: https://github.com/ghith93/raawaa-autonomous-engine/issues/464
- This repo could not be resolved by the authenticated GitHub API during this audit (404/GraphQL repository resolution error). The claimed conclusion (GitHub comments plus preflight as durable channel) is **not independently verified here**. Do not rely on it as a confirmed fact; the same bus choice should be validated directly in Phase 0.

## Searches performed

- GitHub repository searches for `arena agent mode`, `chrome extension telegram github orchestration agent`, `multi-agent orchestration github actions`, `github actions multi agent task queue`, `telegram bot github actions workflow queue`, and `crxjs vite typescript chrome extension manifest v3`.
- These surfaced a handful of unrelated Arena Agent Mode projects and the named prior art, but not a proven ready-made implementation matching the supervised, GitHub-bus architecture. Search ranking is not exhaustive; private/unindexed repositories and code not matching metadata are not covered.

## Reuse decision (proposed)

1. **Reuse concepts:** explicit role separation, durable handoff, fixture-based validation, human approval, mock/live distinction, one task/branch ownership.
2. **Potential code reuse:** only small MIT portions from Skainet Bridge after file-level review, license notices and dependency/security checks. No code copied in this planning pass.
3. **Do not copy AATM code** unless its owner supplies an explicit compatible license/permission.
4. **Do not use any automation techniques that evade challenges, disguise automation, or bypass access restrictions**, regardless of precedent.
5. Re-run the search and inspect upstream current revisions before Phase 4, when concrete extension needs are known. Document source commit hashes and license notices if code reuse is approved.

## Limits of this audit

No full clone/source review, dependency audit, live Arena test, extension build, current Terms review, or real GitHub Actions integration test was performed. The environment's outbound access is restricted to GitHub-related hosts; do not treat this memo as a comprehensive web or legal research opinion.
