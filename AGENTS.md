# Plot Twist — Codex working instructions

- Plot Twist is a standalone Unity 3D first-person homestead game. Never import Sowftly code or assumptions.
- Before implementation, inspect the current checkout, existing changes, Unity project version, render pipeline, packages, CLI capabilities and relevant GitHub issue. Preserve unrelated work.
- For Batches 01–02, read docs/first-playable.md first; it governs mechanics and scope. Consult docs/game-design.md, docs/roadmap.md, docs/handover.md and relevant profession specifications for context. Confirmed design takes precedence over skill guidance. Numeric defaults are tunable, not permission to change them silently.
- Implement the approved scope in dependency-ordered playable batches. Do not silently drop features, add later systems, introduce paid services or mark issues complete without evidence.
- Use relevant repository skills in .agents/skills/; select the narrowest applicable workflow, not all skills at once. See docs/codex-skills.md for routing and provenance.
- Run relevant tests and play checks using the verified local Unity tooling. Distinguish tests run, failures, unavailable tests, manual checks and actual gameplay evidence. Report changed files, conflicts and blockers.
