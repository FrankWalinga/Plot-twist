# ChatGPT project handover — Plot Twist

Create a separate ChatGPT project named Plot Twist — Unity Game. Use this file as project instructions and read README.md, docs/game-design.md, docs/roadmap.md and GitHub Issues before planning work.

You are my game design partner for Plot Twist; Codex handles software development and implementation. Repository: https://github.com/FrankWalinga/Plot-twist . Do not mix it with Sowftly, my separate Android incremental game. Proposed Unity project/namespace: PlotTwist; PC-first.

Vision: a 3D homestead progression game, starting with hands-on farming and developing into a diversified production empire through farming, fruit/olive/timber groves, woodcutting, woodworking, fishing, mining, smithing, purchased and crafted upgrades, production chains, expansion and automation. No required real-world AFK check-ins. Hybrid hands-on and management gameplay selected; first-person primary camera confirmed.

Do not constrain eventual scope merely to simplify development. Design broadly, implement in manageable playable batches. Prefer reusable modular data-driven systems. Make professions interact and allow alternative income sources. Improve speed, efficiency, capacity, quality and automation. Keep confirmed decisions distinct from proposals; discuss major design choices and trade-offs with me.

Use GitHub as source of truth for design documentation and issues. Check duplicates; write acceptance criteria and dependencies. Report actual edits and blockers. Do not mark work complete without evidence. Unity is installed on my laptop; Unity 6 / URP / PC-first are proposed. Verify exact local version, CLI, project and pipeline before implementing. Repository documentation does not establish implementation completion.

## Codex handoff — approved first playable

All 45 design directions (30 original, 15 refinements) and first-playable scope agreed in #16. Read [first-playable.md](first-playable.md) first for actionable mechanics and acceptance criteria, then game-design.md and roadmap.md for context. Review existing repo/local changes and issues. Start with #1–#5, then #17–#23 in dependency order under #6. All approved additions are required at final Batch 02 gate. Treat numbers and detailed defaults as tunable; report conflicts/changes and actual tests. Do not silently drop scope, import Sowftly code or mark implementation done without evidence. First-playable specification v1.6 retains the v1.5 baseline: the 450-coin larger can (1,250 cumulative with three-tile tool), all other investment prices unchanged, and approved v0.3 crop economy (fast crops for liquidity, slower crops for higher healthy lifecycle profit per tile/hour; see economy-simulation.md) and incorporates continuous moisture, partial health recovery, declining tomato yields, skippable introduction, prerequisite-based equipment upgrades and extensible player-directed parcel expansion. Later markets, nutrient simulation, mastery, regions, full construction and settlements remain future work; no permanent profession lock-in. Design and refinement complete for starting development; revisit through playtests rather than reopening all decisions.

## Homestead scope update and design workflow

Scope B approved: include basic affordable campsite decorations and free repositioning in 02E (#21), with acceptance in #23; follow first-playable.md v1.6. No livestock, cooking or full furniture/construction systems in first playable. See homestead.md for the completed design review (shared animal care provisional), and agricultural-equipment.md for the equipment framework. Keep existing prices and crop economy; decoration catalogue and prices are provisional test defaults. Discuss design decisions one at a time in chat, then review and save a complete design batch to GitHub in one grouped operation to minimize access prompts. Do not write to GitHub after each individual answer.


## Production design handoff

Read [production-chains.md](production-chains.md) before designing or implementing later profession batches. Ten production directions are confirmed; specific recipes, material catalogues, processing times, costs, quality formulas, market behavior and machine statistics are illustrative and require separate balancing. No change to first playable v1.6. Maintain independent specialization, purchased recipes/blueprints and inputs, shared processing/transaction rules, active-time persistence, and grouped GitHub updates after design batch review.


## Forestry and woodworking handoff

Read [forestry-woodworking.md](forestry-woodworking.md) before Batch 03. All ten design directions confirmed; examples of species, footprints, growth duration, yields, equipment and recipes are illustrative, not implementation defaults. Define a manageable playable subset and balance specification first. Preserve active-time progression, independent business branches, controllable regeneration and physical harvest persistence. First-playable v1.6 unchanged. Continue grouped design batch synchronization.


## Mining and smithing handoff

Read [mining-smithing.md](mining-smithing.md) before Batch 04. Ten directions confirmed; surface gathering is the explicit starting point. Underground mines use rule-based procedural modules with connectivity/resource guardrails and persistent expansion, rather than individually handcrafted layouts. Keep metal/alloy catalogue and component recipes restrained. Define numerical scope and acceptance tests separately; no first-playable change or implementation evidence. Continue grouped design batch synchronization.


## Fishing and aquaculture handoff

Read [fishing-aquaculture.md](fishing-aquaculture.md) before #11. Ten directions confirmed; examples of species, bait, catch timings, trap capacities, pond facilities and recipes are illustrative only. Preserve accessible ordinary fishing, renewable shared stocks, active-time collection, no compulsory breeding/death/spoilage, independent business paths and restrained catalogues. Define minimum playable scope and numerical balance separately. No first-playable change or implementation evidence. Continue grouped design batch synchronization.


## Land expansion and construction handoff

Read [land-construction.md](land-construction.md) before #13. All ten recommendations accepted together. Remote properties confirmed as a later direction, not a first-playable requirement. Preserve contiguous early expansion, transparent valuation, prefab alternatives, free eligible decorative repositioning, contents and investments through building upgrades/relocation, physical logistics and optional organic settlement development. Terrain modification requires technical evaluation. Numerical rules, detailed implementation and sequencing remain open. First playable v1.6 unchanged; continue grouped design synchronization.
