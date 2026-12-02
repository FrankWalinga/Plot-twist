---
name: plottwist-gameplay-testing
description: Verify Unity gameplay changes, deterministic fixtures, regressions, playable milestones and release acceptance.
---

# plottwist-gameplay-testing

1. Derive a test matrix from the issue and approved spec: happy path, invalid input, boundaries, repeat actions, interruptions, pause and save/load where relevant.
2. Inspect installed Unity version, test packages and supported CLI commands. Use Edit Mode tests for pure rules and Play Mode tests for scene/input/integration behavior; add focused deterministic fixtures without contaminating normal saves.
3. Run relevant tests with actual supported commands; record command, results and environment. Do not claim a green build or headless test proves first-person feel.
4. Verify in a playable scene or standalone build when available: launch, controls, interaction feedback, inventory, core loop, save/continue and settings. For first-playable acceptance follow the spec including relaxed and active economy paths and zero-capital recovery.
5. Report expected/actual, reproduction, severity, evidence and untested paths. If no interactive Unity access, say so and provide a short manual checklist. Never fabricate screenshots or close a milestone on missing evidence.
