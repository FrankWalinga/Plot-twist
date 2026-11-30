# Roadmap and initial backlog

Batch ordering is provisional; each batch should end with a playable, tested increment. GitHub Issues tracks tasks; do not treat future ideas as current implementation requirements.

| Batch | Scope | Acceptance goal |
|---|---|---|
| 01 | Unity setup, movement/camera, interaction, inventory, saving | Test scene with interaction and persistent inventory |
| 02 | Full first playable: farming, trade/collection, recovery, upgrades, adjoining land, well/cabin, basic personalization, discovery and polish | All gates in first-playable.md pass |
| 03 | Groves, forestry, woodworking | Plant or gather trees, harvest outputs, process logs into planks |
| 04 | Mining, smelting, smithing | Ore to metal to equipment loop |
| 05 | Extend early purchasing into unified purchasing, crafting and upgrades | Buy/craft upgrades that measurably improve actions |
| 06 | Fishing and fish processing | Catch, sell and process fish |
| 07 | Agricultural and other processing | Shared recipes, inputs, outputs and processing upgrades |
| 08 | Extend early land purchase and simple placement into full construction | Unlock land and place functional structures |
| 09 | Machinery, automation, logistics | In-game automated production with clear inputs/outputs |
| 10 | Advanced progression and content | Specialization, balance, additional content and polish |

## Dependencies
Foundation precedes all professions. Farming and basic economy precede expanded production. Shared recipes and inventory support woodworking, smithing and fishing. Upgrades can be introduced early in each batch and unified in batch 05. Automation builds on functional manual loops.

## Issue conventions
Use batch prefixes until milestones are configured. Each implementation issue describes goal, acceptance criteria, dependencies and unresolved design decisions. Split epics into small tasks when the batch approaches. Keep proposals separate from confirmed requirements. Check existing issues before creating duplicates.

## First playable delivery sequence (approved)

[First playable specification](first-playable.md) is authoritative for Batches 01–02. #16 records all 45 agreed decisions (30 original and 15 refinement). Existing #1–#5 are foundation tasks; #6 is the Batch 02 integration epic. Deliver all approved scope through these smaller increments, not feature cuts:

| Increment | Issue | Gate |
|---|---|---|
| 01 | #1–#5 | Foundation clean clone, controls, interaction, spatial inventory and persistence |
| 02A | #17 | Starter world, owned land and soil grid |
| 02B | #18 | Four crops, water, health, harvest and recurring cycles |
| 02C | #19 | Direct trading, foraging and emergency seeds |
| 02D | #20 | Merchant cart and combined orders |
| 02E | #21 | Early upgrades, land, well, cabin and basic campsite decorations |
| 02F | #22 | Companion discovery, handbook and tactile polish |
| 02G | #23 | Integration, balance and acceptance playtest |

Early subsets of #10 and #13 are explicitly implemented in #21; later issues retain expanded scope. Do not start later profession batches before the first playable gate unless authorized. Numerical defaults are test parameters; record changes and evidence.

## Long-term refinement directions (not added to first playable)

Group I confirms player-directed expansion across a handcrafted starter and future authored/generated regions, land-specific valuation with modest scaling and larger parcels, hybrid construction (#13), organic adaptable settlement development and open-ended optional milestones (#15). Preserve the ability to change or combine professions in a single save. Group H market/soil diversity, mastery and operating costs, and Group G advanced agricultural specialization remain future features. Later milestones can be split when implementation approaches; no fixed additional batch ordering is implied. First playable uses small starter region, configurable adjoining parcel prices and simple well/cabin placement. No full regional or settlement simulation required for Batch 02.

## Agricultural equipment design framework

Ten equipment directions are confirmed in [agricultural-equipment.md](agricultural-equipment.md). Batch 05 (#10) extends shared upgrade/acquisition, compatibility and ownership systems; Batch 09 (#14) develops modular machinery, attachment handling, assistance, energy, maintenance and automation; Batch 10 (#15) extends specialized research and precision systems. Exact sequencing within these batches and content catalogue are proposals; split tasks when the relevant batch approaches. No expansion of Batch 02 and no new numerical prices adopted.

## Homestead design framework and scope B

See [homestead.md](homestead.md) for the ten reviewed directions (shared animal care provisional). First playable v1.6 adds only affordable decorative objects and simple placement/relocation to #21, with integration acceptance in #23. Existing crop and investment prices are unchanged. Chickens and basic cooking are early follow-up priorities after Batch 02; use existing #12 (processing), #13 (construction) and #15 (additional progression/content) to refine dependencies and split future work. No livestock or cooking in Batch 02. Exact later sequencing remains open.


## Production design framework

Ten directions confirmed in [production-chains.md](production-chains.md). Batches 03–07 introduce profession-specific manual and independent processing loops, meaningful intermediates, alternative purchased inputs, recipe/blueprint access and appropriate material/quality distinctions; #12 consolidates the shared processing framework. Batches 08–10 extend construction, automation/logistics (#14), circular production, stock targets, specialized research and market balance (#15). Introduce each capability when dependencies and playable value justify it, not all at once. Chickens and cooking remain early follow-up priorities; exact ordering requires dependency review. First playable v1.6 unchanged.


## Forestry and woodworking framework

Ten directions confirmed in [forestry-woodworking.md](forestry-woodworking.md). Batch 03 (#7/#8) delivers initial tree cultivation, recurring/felling harvest and log-to-plank/useful product loop. Prepare a focused numerical implementation spec before coding. Later upgrade, processing, construction and automation batches extend the framework; full machinery, custom furniture and specialty product catalogue are not required in initial Batch 03. No first-playable scope change or fixed additional batch ordering.


## Mining and smithing framework

Ten directions confirmed in [mining-smithing.md](mining-smithing.md). Batch 04 (#9) starts with surface gathering, basic smelting and useful metal components/upgrades. Define a focused implementation/balance spec before coding. Owned extraction, rule-based generated expandable mines, advanced refinement, metallurgy and industrial equipment develop in dependency-appropriate later increments, not all in Batch 04. Preserve restrained catalogue and reusable components. Exact later scheduling open; first playable v1.6 unchanged.


## Fishing and aquaculture framework

Ten directions confirmed in [fishing-aquaculture.md](fishing-aquaculture.md). For #11, proposed initial subset is accessible freshwater rod fishing, small species catalogue, renewable populations and direct sales, with basic traps as early extension once core loop works. Add owned ponds, advanced collection/boats, artisan and commercial processing and automation according to dependencies. Prepare focused numerical implementation and acceptance spec before coding; exact batch scope/order remains open. First playable v1.6 unchanged.


## Land expansion and construction framework

Ten directions confirmed in [land-construction.md](land-construction.md). #13 extends first-playable #21 parcel and placement systems; avoid duplicating existing scope. Proposed incremental delivery: functional prefabs/extension and construction materials, optional modular construction/workshops, technically validated terrain/transport features, later remote estates and settlement development. Coordinate logistics #14 and advanced progression #15. Prepare focused specifications and acceptance tests before implementation; exact sequence and terrain capability remain open. First playable v1.6 unchanged.
