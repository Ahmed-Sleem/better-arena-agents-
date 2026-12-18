# Repository Structure

## Current layout

```text
LICENSE
prompt-library/                 # Unmodified unpacked prompt archive; source of supplied prompts/skills
  prompts/
    00_core/                     # Mandatory reliability, chunking, planning, reuse rules
    01_engineering/              # Platform/engineering playbooks
    02_design/                   # Design guidance
    03_research/                 # Research workflows
    04_skills/                   # Supplied YAML skills (source of truth for now)
    05_business_and_study/
    06_references/
    07_scripts/
    08_personal/                 # Use only when explicitly requested
    _archive/
docs/
  IMPLEMENTATION_PLAN.md         # Full phased plan, contracts, blockers, questions
  PLAN_BRIEF.md                  # Short version for discussion
  STRUCTURE.md                   # This map
  DECISIONS.md                   # Proposed decisions and evidence status
  RISK_REGISTER.md               # Initial risk/gap owners and gates
  spec/ARENA_SWARM_SPEC.md       # Supplied project specification
  research/REUSE_AUDIT.md        # GitHub research and reuse/licensing decisions
skills/README.md                 # Entry point to supplied skill files; no duplicated copies
prompts/README.md                # Purpose of future project-specific swarm prompts
```

## Source-of-truth rules

- `prompt-library/prompts/PROMPT_MAP.md` is the routing index for the supplied prompt corpus. Read the named source prompt, not just the map.
- Supplied skill files live under `prompt-library/prompts/04_skills/` until selected and adopted. `skills/README.md` points to these originals; do not maintain duplicate versions.
- The future swarm role prompts belong under `prompts/` and are project-specific. They are not the same as the imported general prompt corpus.
- Project plans, decisions, research, protocols, test procedures, security and operations documentation belong in `docs/`.
- Do not create runtime `.swarm/` data or product-code directories until Phase 0 is approved and implementation begins.

## Planned implementation layout

The plan proposes adding `extension/`, `referee/`, `schemas/`, `.github/workflows/`, `.swarm-tools/`, and runtime `.swarm/` records on the dedicated bus branch. These are not created yet. See `docs/IMPLEMENTATION_PLAN.md` for ownership boundaries and phase gates.
