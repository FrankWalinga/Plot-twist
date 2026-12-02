# Plot Twist — Codex skills

These repository-scoped skills are implementation workflows, not a replacement for approved game design. Codex discovers them in `.agents/skills/` when working in the checkout. Start a new session after pulling the commit and check discovery; select the narrowest applicable skill. Reference with `$plottwist-gameplay-testing` (or its matching name) where explicit invocation is supported.

## Initial set

| Skill suffix (prefix plottwist-) | Use |
|---|---|
| gameplay-architecture | Implement or refactor Plot Twist gameplay systems, shared interactions, data definitions and playable batches. |
| gameplay-testing | Verify Unity gameplay changes, deterministic fixtures, regressions, playable milestones and release acceptance. |
| save-persistence | Implement or change persistent world state, save versions, migrations and active simulation time. |
| inventory-transactions | Implement spatial inventory, tool belt, hotbar, pickup, storage, trade or item transfer rules. |
| asset-pipeline | Choose, create or integrate stylized models, textures, icons, prefabs and imported or procedural game assets. |
| world-design | Author terrain, starter regions, parcel layouts, routes, natural materials and environmental lighting. |
| game-feel | Create or tune tactile interaction animations, sound effects, particles, ambient audio and action feedback. |
| construction | Implement placeable decorations, well, shelter, construction footprints, upgrades and later modular structures. |
| performance | Profile and improve Unity frame time, memory, rendering and large-scale crop or production simulation. |
| game-ui | Design and implement first-person interaction prompts, hotbar, inventory, trade, discovery journal and settings UI. |
| farming-simulation | Implement crop lifecycle, continuous soil moisture, multi-tile planting, companion discovery and harvest quality. |
| economy-balancing | Evaluate crop prices, quality revenue, first-hour progression, purchases, trade and economic recovery. |

Foundation: architecture, testing, save persistence, asset pipeline, performance. First playable: inventory, world, farming, economy, UI, construction and game feel. These workflows do not add gameplay to the approved scope.

Later, add focused skills when needed: production chains, equipment progression, character assets, livestock/wildlife, procedural regions/mines, logistics/automation, and release management. Avoid speculative scaffolding and redundant skills. Character generators, external scripts, plugins and paid services are deliberately excluded.

## Provenance and license

Adapted principles from [Meng To's Skills game-development collection](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development), MIT, copyright (c) 2026 Meng To. Source workflows: build-isometric-arpg (slice principles only), test-playable-web-games, build-game-inventory, build-hybrid-game-assets, author-game-levels, texture-3d-game-landscapes, author-game-foley, build-game-audio-feedback, create-game-vfx, site-3d-game-structures, animate-3d-construction, optimize-threejs-games, design-glass-game-hud, build-game-camera-controls. Adapted to Unity/C#, first-person PC and approved Plot Twist mechanics; browser-specific APIs, combat, mandatory flat-world restrictions and glass aesthetics excluded. Farming, economy and dedicated persistence workflows are project-specific. See [retained upstream license](../.agents/skills/LICENSE-MengTo.txt).

## Verification

Skill definitions are Markdown instructions only. Check name/folder matching and YAML metadata, then confirm local Codex discovery and trial the relevant skill in a representative issue. Unity implementation/test success is not implied by adding these files. Keep skill guidance concise and update it when playtests or actual local tooling show a mismatch.
