# Skills

The supplied, ready-to-load skills are currently maintained in the unpacked source library:

- General prose: [`../prompt-library/prompts/04_skills/humanizer.md`](../prompt-library/prompts/04_skills/humanizer.md)
- Q1 academic prose: [`../prompt-library/prompts/04_skills/academic-humanizer-q1.md`](../prompt-library/prompts/04_skills/academic-humanizer-q1.md)

These skills are unrelated to the current swarm planning task and should not be loaded automatically. The prompt map explicitly says not to mix the general humanizer with the academic-humanizer. Adopt a skill into this folder only when the project has a real use for it; preserve its source/license/provenance and update `docs/STRUCTURE.md` and the prompt map at the same time. Do not copy them here yet, because duplicate canonical versions can drift.
