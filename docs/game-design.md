# Plot Twist — Game design

## Confirmed direction
- Unity 3D active homestead progression game, separate from Sowftly (Android).
- Hybrid hands-on farming and later management; first-person primary camera.
- No required AFK time management. Activities fill crop growth time.
- Farming, fishing, woodcutting, woodworking, mining, smithing, purchasable upgrades, production and automation.
- Groves support fruit trees, olive trees and timber trees. Wood processing has improvements such as plank production upgrades.
- Broad eventual scope; implementation in playable batches.

## First playable — confirmed player experience (Group A, decisions 01–05)

- **01 — Identity:** Cozy production sandbox. Progression and production depth drive long-term play, with a relaxed atmosphere. Management is optional in depth: no constant timer pressure, no need to maintain every profession, and manual activities remain available alongside automation. Timers should create opportunities, not obligations.
- **02 — Opening:** Start with a tiny undeveloped piece of land and a simple shelter such as a tent. The player builds the homestead from almost nothing. Exact land size, resources, facilities and shelter details are open.
- **03 — Pacing:** Steady, leaning slower. Meaningful improvements should feel earned rather than rapidly obsolete. Provisional playtest targets (not deadlines): begin work within about a minute, crops planted around 5 minutes, first harvest and sale around 10–15 minutes, reliable income around 30 minutes, first meaningful investment around 45–60 minutes, potential permanent shelter around 2–3 hours if pursued. Revise after economy and crop design.
- **04 — Guidance:** Contextual hints with optional more detailed explanations; no mandatory tutorial or forced objectives. Proposed UX: minimal/standard/detailed guidance settings and a revisit-able handbook; exact implementation remains open.
- **05 — Milestones:** Player-defined first milestone. Offer meaningful alternative investments rather than prescribe the first upgrade; candidates include equipment, land, shelter and new professions. The first playable should demonstrate a choice between feasible improvements, not require all future systems. Exact options, costs and implementation scope remain open.

Design tracker: [#16](https://github.com/FrankWalinga/Plot-twist/issues/16). No implementation completion implied.

## First playable — confirmed camera and controls (Group B, decisions 06–10)

- **06 — Camera:** First-person primary perspective. No third-person requirement. Keep world interaction decoupled from camera; overhead planning/management remains a future candidate, not a first-playable requirement.
- **07 — Movement:** Flexible PC movement: WASD, mouse look, Shift sprint without stamina restrictions, Space jump, Ctrl crouch; adjustable sensitivity, field of view and optional head bob (subtle/off by default). No fall damage. Swimming and vehicles deferred.
- **08 — Targeting:** Assisted first-person targeting with subtle highlight and contextual action prompts. Forgiving aim must not override deliberate selection, especially with adjacent crops. Consistent across professions.
- **09 — Tools:** Hybrid selection: manually equip tools/items for dedicated actions, ordinary interact/harvest/collect available regardless of equipped item. Left mouse uses selected item, E interacts, right mouse secondary action where applicable, scroll/number keys select hotbar. Hotbar capacity and inventory UX remain open.
- **10 — Repeated work:** Basic equipment supports single actions and hold-to-repeat from the start. Releasing stops further repeats; each action retains appropriate duration and resource accounting. Larger working areas and efficiency unlock via upgrades, machinery and eventual automation, not by withholding comfortable controls. Specific equipment tiers and footprints are provisional; overhead management deferred.

## Gameplay
Start with basic tools and land. Plant, tend, harvest and sell crops; gather wood, fish and ore; process resources; buy or craft improvements; expand and automate. Multiple professions can generate income and support upgrades. Raw and processed goods should be sellable; pricing and margins remain to be balanced.

## Farming — inherited design candidates
From the incremental design, consider companion planting discovered experimentally and recorded in a journal; optional stage-based watering bonuses (missing watering does not kill crops); persistent capped weeds collected for compost; compost for specialized optional upgrades, coins for essential progression; slightly higher theoretical return per tile per unit of time for short crops; seed purchases on planting with a safeguard against bankruptcy; no direct profit advantage from crop footprint alone. Earlier real-time harvest window decisions (shorter window capped at four hours, quadratic bonus decay) need redesign for active game time, not literal reuse. Revalidate all inherited mechanics for 3D gameplay.

## Forestry and groves
Plant and manage fruit, olive and timber trees; fruit and oil crops can be recurring harvests while timber is felled. Proposed: saplings and maturity stages, spacing, pruning, irrigation, species-specific outputs, replanting, harvesting earlier vs later for yield/quality, specialty sap/nut/resin trees. Natural forest gathering may coexist with player groves.
Woodworking: logs to planks, beams, handles, crates, furniture and construction components. Improve processing speed, yield, capacity, quality and automation via equipment upgrades. Consider byproducts (offcuts, sawdust, bark) for fuel or compost. Example chain: hand saw → basic sawmill → advanced sawmill → automated production. No numerical balance locked.

## Mining and smithing
Gather stone and ores, smelt into bars, craft tools and components. Proposed exposed deposits first, deeper mine zones and machinery later; avoid committing to destructible terrain until evaluated.

## Fishing
Catch and sell fish; proposed rods, bait, different waters, rare catches, traps, ponds and fish processing. Prefer a concise relaxing interaction initially; exact mechanic undecided.

## Economy and upgrades
Coins for purchasing land, seeds, buildings and upgrades; materials for crafting and construction; compost for optional agricultural upgrades (proposed adaptation). Improve speed, efficiency/yield, capacity, quality and automation. Examples: hoe, watering can, pickaxe, axe, rod, backpack, furnace, anvil, sawmill, irrigation, greenhouse, storage and machinery. Processing chains may include olives → oil, fruit → juice, wheat → flour, ore → ingots → parts, fish → preserved fish, logs → planks → products. Livestock and additional products are ideas, not commitments.

## World and progression proposals
Expandable central homestead with surrounding forest, water, quarry/mine and unlockable land is a candidate, not confirmed. Individual profession progression with shared technology/infrastructure is a candidate. Manual → metalworking → mechanized → automated production is a suggested progression arc. Camera-independent interaction architecture and an overhead management mode are candidates. No fixed stamina, day/night, season, combat, NPC, story, multiplayer or offline rules decided.

## Technical direction (proposed)
Unity/C#, PC-first, namespace PlotTwist; Unity version/render pipeline/input approach TBD. Modular data-driven definitions for items, crops, trees, recipes, tools, upgrades and machines; persistent instance state separate from definitions; shared interaction, inventory, economy, simulation clock, save/load and processing systems. Test each playable batch. No Android code migration.

## Open decisions
World structure; target platforms; Unity version/render pipeline; time model and growth speeds; inventory/seed UX; economy and skill progression; automation logistics; art direction. Commercial name availability unchecked.
