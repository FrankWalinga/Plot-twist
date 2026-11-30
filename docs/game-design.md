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

## First playable — confirmed starting homestead (Group C, decisions 11–15)

- **11 — Land:** Tiny undeveloped starting plot, approximately 8 × 8 m (64 m²); dimensions and farming tile size are provisional. Players decide layout. Cultivation/construction require ownership; surrounding land remains freely explorable.
- **12 — Facilities:** Basic campsite with tent and small storage chest. Nearby off-property water and trading access; keep routine travel comfortable. Wells, sheds and permanent shelter are later investments, not starting facilities.
- **13 — Equipment:** Basic hoe, watering can, starter seeds and modest money. Other profession tools must be acquired, without a prescribed farming-level gate. A zero-capital recovery route is required to avoid economic softlocks. Free renewable foraging is a proposed solution; specific mechanism and balance are open until Group E.
- **14 — World:** Diverse natural landscape with meadows, forests, rivers/ponds and rocky areas; relatively flat starter region. Narrative direction: player moves to new lands and their growing local economy attracts settlers and businesses over time. Settlement growth is a long-term direction, not a town-management obligation or first-playable requirement. Exact trading premise, NPCs and settlement mechanics remain open.
- **15 — Expansion:** Prioritize adjoining parcels forming one coherent, contiguous property. Hybrid expansion is attractive only if it avoids awkward disconnected land; remote sites are a possible later exception, not an agreed requirement. First playable includes adjoining parcel purchases. Simple charming stylized 3D, warm natural environments.

## First playable — confirmed farming direction (Group D, decisions 16–20)

- **16 — Soil and placement:** Invisible underlying farming grid with subtle placement/target preview; prepare suitable owned ground with a hoe, plant on prepared soil, and retain cultivated soil after harvest. Adjacent prepared tiles should blend visually. Tile size and exact placement restrictions remain provisional.
- **17 — Crops:** Baseline three mechanically varied crops: radish (short, single harvest), carrot (medium, single harvest), tomato (long initial growth, recurring harvest). Also design pumpkin (long, single harvest, proposed 2 × 2 footprint) as the approved fourth first-playable crop. Other footprints provisionally 1 × 1. Balance by occupied area, time, labor and investment, not automatic profit advantages for large footprints. Tomato lifetime/regrowth and all numbers remain open.
- **18 — Watering (historical; revised by 31):** Mandatory crop care rather than the inherited optional watering bonus. Watering is active work and a future automation opportunity. Proposed stage-based watering: insufficient water pauses growth, extended deprivation can reduce quality; crops do not die from missed watering. Mature crops no longer need watering. Exact timing, thresholds and watering frequency to be balanced in Group E.
- **19 — Quality and harvest:** Good care enables profit; poor care should recover the investment without profit, and severe neglect should cause approximately 10% loss of seed investment at worst. Water deprivation is the primary proposed source of neglect; late harvesting should also matter, with a generous maturity window and gradual penalty rather than an urgent deadline. Combined penalties should not stack beyond the intended loss floor. Proposed recoverable harvests even under severe neglect; exact revenue floor, rounding, grace periods, health recovery and accounting across recurring harvests require Group E balancing. Visible crop growth/health and clear readiness feedback. Single-harvest crops leave prepared soil, recurring crops return to productive growth.
- **20 — Agricultural depth:** Start with discovery-focused farming (companion planting and discovery journal), then grow towards weeds, compost and fertilizer. Advanced agricultural simulation (soil types, nutrients, crop rotation, pests/diseases, selective breeding) is an attractive future specialization for enthusiasts, not a compulsory burden for ordinary players. Basic farming should remain viable without mastering advanced systems; advanced mechanics can reward experimentation and optimization. Companion planting and journal approved for first playable; weeds/compost/fertilizer and advanced agriculture remain later. Prototype bonus and journal defaults in first-playable.md.

## First playable — confirmed time and economy (Group E, decisions 21–25)

- **21 — Time:** Atmospheric day/night cycle, gradually adding functional differences without mandatory sleeping or daily restrictions. Work and adequately watered crop growth continue at night. Active simulation freezes when paused or exited; no offline growth or neglect. Save at any time. Proposed full cycle: 60 active minutes. Voluntary time advancement, merchant schedules and other functional effects are future candidates.
- **22 — Growth:** Moderate durations under adequate watering; other activities fill growth time. Proposed active minutes: radish 5, carrot 12, tomato 25 to first harvest then 10 per regrowth, pumpkin 35. Watering frequency, grace periods, health recovery and harvest window remain tuning work.
- **23 — Profitability (superseded by approved v0.3):** Originally short crops were intended to have higher theoretical profit per tile/minute. Revised direction: fast crops offer liquidity, low entry capital and quick reinvestment; slower crops reward patience and sustained care with modestly higher healthy lifecycle profit per tile/hour. See crop balance refinement below.
- **24 — Upgrades:** Hybrid purchase or manufacture through complementary professions; neither path mandatory. Progress from basic hand tools through improved hand tools, specialized equipment, powered machinery and automation. Early purchase prices below are test values; crafting can wait for profession batches. Avoid mandatory basic-tool repairs as a proposed default, not a separately confirmed rule.
- **25 — Recovery:** Combined safeguards: renewable, tool-free foraging as ordinary gameplay and the first recovery mechanism; emergency seeds as a fallback if needed; optional paid jobs later as settlers arrive. Zero-capital recovery must always be possible, with a provisional target of enough money for a new seed within two minutes. No compulsory debt. Starting quantities and forage prices below are proposals.

### Original economy prototype (historical; tomato revised in Group G; all values editable)

| Crop | Seed cost | Healthy lifetime sales | Growth minutes | Tiles | Net profit per tile/hour |
|---|---:|---:|---:|---:|---:|
| Radish | 5 | 10 | 5 | 1 | 60 |
| Carrot | 12 | 23 | 12 | 1 | 55 |
| Tomato | 40 | 90 | 65 | 1 | 46.15 |
| Pumpkin | 60 | 172 | 35 | 4 | 48 |

Tomato model assumes five harvests of 18 coins (25 + 4 × 10 minutes), then replanting. Lifetime and yields are provisional; exact item counts and unit prices still need definition. Pumpkin arithmetic is 112 × 60 / (35 × 4) = 48. The model puts pumpkin slightly above tomato; both below shorter single-harvest crops. Poor-care lifetime sales target seed cost; severe neglect targets 90% of seed cost. For recurring crops apply the target over the entire plant lifecycle, not each harvest. Exact rounding (e.g. 4.5 coins for a radish), allocation across harvests, watering and harvest timing must be specified before implementation; do not silently stack losses or lock in these examples.

Starting proposal: 50 coins, 5 radish seeds, 3 carrot seeds, basic hoe and watering can, no debt. Forage candidates: berries 2, mushrooms 3, branches 1, loose stones 1 coin each. Ensure renewable/reachable recovery even if the player has zero cash, seeds or usable sale stock. Emergency seeds approved for first playable; jobs remain later.

Illustrative purchases (larger can updated following approved v0.4): larger watering can 450, improved hoe 350, adjacent parcel 400, well 600, three-tile watering tool 800, cabin 1500 coins. Final first-playable improvements and test values are specified in first-playable.md. Validate timing against the Group A first-hour targets using actual work/travel and cash flow, rather than theoretical per-tile rates alone.

## First playable — confirmed inventory and final scope (Group F, decisions 26–30)

- **26 — Inventory:** Spatial grid with variable item footprints and stack limits; carrying capacity upgrades. Rotation, quick transfer, stacking/sorting are test defaults. Separate weight system deferred pending playtest.
- **27 — Tool belt:** Dedicated equipped tool slots outside backpack; spare tools occupy grid. Hotbar combines tool belt and linked inventory items without duplication. Provisional 4+4 hotbar and 6×4 backpack.
- **28 — Trade:** Direct sale of carried goods plus collection orders for stored goods. Visiting cart must be loaded by player; combined purchases can be placed with sale order and settled from actual proceeds on loading/confirmation, avoiding pointless return journeys. Cart wait, loading, cancellation, capacity and settlement defaults specified in first playable.
- **29 — Feel:** Responsive short tactile animations, sound, soil/crop visuals, lightweight particles and ambience; hold-to-repeat remains comfortable.
- **30 — Scope approved:** All essentials plus multi-tile pumpkins, companion planting, discovery journal, adjoining land purchase, merchant cart/combined orders, buildable well, permanent shelter and emergency seed fallback. No approved addition deferred from first playable. Stage delivery across 02A–02G. Broader professions and advanced systems remain future work.

**Authoritative implementation specification:** [first-playable.md](first-playable.md). All 30 design directions agreed; numeric balance and new detailed implementation defaults remain provisional. Where earlier sections differ, first-playable.md governs Batches 01–02. No implementation completion implied.

## Refinement — Group G (31–35 confirmed)

- 31: Continuous per-tile soil moisture replaces stage watering. Early watering allowed; dry pauses growth, no initial overwatering penalty. Later optimal ranges, crop-specific rates, rainfall, soil and irrigation.
- 32: Partial recovery under moist growing conditions, with lasting damage from prolonged neglect limiting recovery for current harvest. Mature harvest grace proportional to growth duration; no crop death, full-lifecycle severe neglect loss bounded near 10% of seed cost. Active time only.
- 33: Species-specific lifetimes; first-playable tomato has full harvests followed by declining yield, player can replace voluntarily. Prototype five full + three declining harvests, integer yields 4/4/4/4/4/3/2/1, original v1.1 prices (4.5 per fruit, 40 seed, 117 lifetime sales) superseded by v0.3 (4.4 per fruit, 24 seed, 114.4 lifetime sales) over 95 watered minutes. Separate age and care. Future strawberry/bush/orchard/timber examples remain species design proposals, not first-playable content.
- 34: Progressive companion complexity: simple adjacency and journal first, radius and biological effects later. Optional optimization.
- 35: Hybrid specialization emphasizing equipment and knowledge, complemented by experience, research and discovery. Freely mix traditional, ecological, commercial and scientific methods; no compulsory class choice or advanced chores. Advanced systems remain future scope.

See first-playable.md v1.1 for provisional mechanics, exact allocation/quality rules and acceptance criteria; supersedes earlier stage-based watering and five-harvest baseline. Scope unchanged. Group H follows below; Group I follows below.

## Refinement — Group H (36–40 confirmed)

- 36: Balanced starter package remains 50 coins, five radish seeds, three carrot seeds, tools, tent/chest. Quick optional playable introduction ends at the equivalent starting state; skip at start or during it. Prototype 2–3 minutes, no harvest wait or exclusive rewards. Starting amounts and tutorial sequence are test defaults. First-hour economic targets remain playtest goals, not simulated results.
- 37: Hybrid equipment progression through linear basic upgrades and specialized branches. Previous upgrades required within their branch; no skipping tiers by accumulating cash. Purchased or crafted upgrades satisfy the same prerequisite; persistent acquired IDs. Multiple branches allowed; no unrelated profession prerequisite. First playable larger can precedes three-tile watering tool; independent purchases remain freely selectable. Later branch examples are illustrative.
- 38: Hybrid profession mastery (later): practical experience in each profession yields modest personal improvements, equipment provides major efficiency gains, discoveries complement both. No permanent class choice. Ordinary equipment not gated by character level as proposed default.
- 39: Progressive market simulation (later): fixed predictable quality-adjusted prices initially, then supply/demand, regional markets and contracts. Prevent cheap-crop monoculture from dominating via market saturation and crop-specific nutrient depletion/soil health, encouraging crop rotation and companion relationships. Specialized farms remain viable with deliberate soil restoration, processing and contracts. Protect the seed-loss floor from combined penalties when implementing dynamic markets. Exact thresholds, demand windows, soil model, and guarantee accounting are open; not first-playable scope.
- 40: Combined long-term money sinks: increasingly substantial upgrades, voluntary operating costs and major investments (production facilities, personal property, research, settlement infrastructure). Costs primarily incurred while running advanced equipment; shutting down should not accumulate debt or require daily management. No mandatory basic living expenses, property taxes or loan repayments proposed. Fuel, power, maintenance, employees and industrial economics are later scope, not first-playable requirements.

See first-playable.md v1.2 for tutorial and upgrade prerequisites. No additional future profession systems promoted into first playable. Group I remains planned.

## Refinement — Group I (41–45 confirmed)

- **41 — World:** Hybrid expandable world: handcrafted starting region, additional authored or generated regions later. Player chooses which directions to expand based on desired activities. Plains favor farming, forests forestry/groves, rocky hills mining, waterfront fishing/water-intensive production, roads/settlements trade and industry. Natural advantages, not hard profession restrictions. Contiguous property remains preferred; no permanent lock-in from early expansion. First playable remains a small handcrafted region with extensible parcel/world data and multiple adjoining expansion directions. Exact map scale, streaming and region generation implementation open.
- **42 — Land:** Hybrid valuation emphasizing parcel-specific characteristics (terrain, fertility, resources, access to water/roads) with modest progressive expansion costs. Larger parcels become available as operations scale; avoid dozens of tiny purchases or punitive scaling when diversifying. Provisional dimensions: 8×8 m starter/small, 16×16 medium, 32×32 commercial, 64×64 industrial. Price examples not final. First playable uses configurable parcel base price, 400 coins for comparable starter meadow parcels; full valuation/scaling and larger parcels later. No disconnected land requirement.
- **43 — Construction:** Hybrid prefab convenience, customizable templates and modular freedom introduced gradually. Purchase or produce materials; future grid snapping/rotation, customization, extensions, eligible relocation and partial material recovery on demolition. Building functionality as well as appearance. First playable keeps well/cabin placement simple; full construction and customization later, linked to forestry/woodworking/mining/smithing.
- **44 — Settlement:** Organic economic development emphasized, complemented by optional player investment in infrastructure and businesses. Travelling merchants → trading outpost → hamlet → village → regional center are illustrative stages. Sustained activity can attract relevant businesses (grocer, mill, bakery, sawmill, blacksmith, fishmonger, distributors); businesses run themselves and may trade/compete with player. No mandatory mayor role, irreversible business slots or permanent specialization. Existing settlement and property remain useful when player changes profession; new businesses can arrive later, adapt, diversify and expand. Exact thresholds, placement, NPC schedules and business simulation later. First playable travelling merchant and collection cart only.
- **45 — Long-term goals:** Open-ended sandbox supported by optional major milestones, discoveries and mastery. Player-defined ambitions include agricultural specialization, industrial production, building/customization, regional entrepreneurship and research. No mandatory final objective, sequential achievement chain or prestige reset. All ambitions remain available in one save; replayability comes from alternative layouts, choices and production strategies, not permanent career selection. Milestones/achievement examples remain proposals.

**Refinement complete: 45/45 decisions agreed across A–I.** First-playable specification v1.5 is authoritative for implementation; later systems remain future design direction. No need to reopen major decisions before development; unresolved numeric balance, technical implementation and detailed future systems should be resolved through targeted design and playtests.

## Crop economy refinement — v0.3 approved

The player approved reversing the original profitability ordering after simulation experiments. Radish 7.5 seed / 11.6 healthy sale / 49.2 net per tile-hour; carrot 9 / 19.5 / 52.5; tomato 24 / 4.4 per fruit / 57.09 (26 lifetime fruits, 95 moist minutes); pumpkin 40 / 180 / 60 (four tiles, 35 minutes). Growth durations, yields, starter gifts and equipment prices unchanged. Short crops provide fast liquidity, not superior long-run land profitability. Longer crops reward sustained commitment, with no guaranteed ranking across actual play styles. Preserve full-lifecycle poor-care break-even and severe-loss floor; revise dependent examples, recovery threshold and companion price. Values approved as provisional, not final balance. See [economy-simulation.md](economy-simulation.md) and first-playable.md v1.5. Workload and equipment pacing require gameplay validation.

## Equipment pacing refinement — v0.4 approved

Larger watering can price increased from 250 to 450 coins (capacity remains 24 vs basic 8). Three-tile watering tool remains 800 and requires the larger can, so cumulative cost is 1,250 coins. Hoe 350, adjoining parcel 400, backpack 450, well 600, cabin 1,500 unchanged. Workload simulations suggest travel and refilling provide meaningful incentives for upgrades without lengthening tool actions. Timing targets remain flexible goals, not mandatory gates; no new action durations or first-sale targets adopted. Actual movement, inventory handling and multiple-investment progression require Unity playtesting. See economy-simulation.md and first-playable.md v1.5.

## Gameplay
Start with basic tools and land. Plant, tend, harvest and sell crops; gather wood, fish and ore; process resources; buy or craft improvements; expand and automate. Multiple professions can generate income and support upgrades. Raw and processed goods should be sellable; pricing and margins remain to be balanced.

## Farming — remaining inherited design candidates
Group D supersedes the earlier optional watering bonus: watering is required and harvest timing matters, within the relaxed pacing and loss limits agreed above. Still evaluate persistent capped weeds collected for compost, compost for specialized optional upgrades versus coins for essential progression, seed purchases on planting with a safeguard against bankruptcy. Earlier real-time harvest window formulas are not adopted; design active-time equivalents. Revalidate all inherited mechanics for 3D gameplay.

## Forestry and groves
Plant and manage fruit, olive and timber trees; fruit and oil crops can be recurring harvests while timber is felled. Proposed: saplings and maturity stages, spacing, pruning, irrigation, species-specific outputs, replanting, harvesting earlier vs later for yield/quality, specialty sap/nut/resin trees. Natural forest gathering may coexist with player groves.
Woodworking: logs to planks, beams, handles, crates, furniture and construction components. Improve processing speed, yield, capacity, quality and automation via equipment upgrades. Consider byproducts (offcuts, sawdust, bark) for fuel or compost. Example chain: hand saw → basic sawmill → advanced sawmill → automated production. No numerical balance locked.

## Mining and smithing
Gather stone and ores, smelt into bars, craft tools and components. Proposed exposed deposits first, deeper mine zones and machinery later; avoid committing to destructible terrain until evaluated.

## Fishing
Catch and sell fish; proposed rods, bait, different waters, rare catches, traps, ponds and fish processing. Prefer a concise relaxing interaction initially; exact mechanic undecided.

## Economy and upgrades
Coins for purchasing land, seeds, buildings and upgrades; materials for crafting and construction; compost for optional agricultural upgrades (proposed adaptation). Improve speed, efficiency/yield, capacity, quality and automation. Examples: hoe, watering can, pickaxe, axe, rod, backpack, furnace, anvil, sawmill, irrigation, greenhouse, storage and machinery. Processing chains may include olives → oil, fruit → juice, wheat → flour, ore → ingots → parts, fish → preserved fish, logs → planks → products. Livestock and cooking are confirmed long-term design directions; species, recipes and implementation specifics remain provisional.

## Agricultural equipment framework (ten decisions confirmed)

See [agricultural-equipment.md](agricultural-equipment.md) for confirmed directions and proposed equipment branches. Modular tractors and compatible attachments are the primary mechanization route, complemented by compact tools and dedicated machinery. Simple capability-based compatibility; progressive manual, assisted, assigned and automated operation. Energy progresses from fuel to optional electrical and renewable infrastructure. Maintenance is based on bounded performance deterioration during use, not catastrophic failure; hand tools maintenance-free. Attachments are physical with assisted coupling, optional storage and later automated exchange. Ordinary upgrades replace or modify existing assets; vehicles and attachments offer trade-in by default and explicit retention. Functional customization emphasized with optional cosmetics. Purchase, manufacture and commission share persistent prerequisites; ordinary technologies unlock through predecessor acquisition and economic availability, with research chiefly supporting optional innovation. No permanent profession lock-in, no compulsory unrelated skill gate, no offline upkeep. Specific nodes, recipes, prices, statistics and implementation ordering remain provisional. No additions to first playable.

## Homestead framework (review complete)

See [homestead.md](homestead.md). Personal and functional development is a parallel goal to production. Immediate affordable personalization, expandable prefab-to-modular housing, decorative and practical furniture without a compulsory comfort score, hybrid placement with free decoration relocation, simplified productive livestock without pregnancy/birth prerequisites or neglect death, provisional shared care with progressive automation, economic cooking with optional bounded character benefits and no hunger/thirst, extensive landscaping with optional functional benefits, and buy/build/commission routes. Scope decision B adds basic campsite decorations to Batch 02E (first-playable.md v1.6); chickens and cooking are early follow-up priorities but not first-playable features. Detailed prices, recipes, care rates, terrain editing and implementation ordering remain provisional.

## World and progression proposals
Expandable contiguous central homestead in a diverse natural landscape is confirmed; exact world layout and purchase rules remain open. Hybrid profession mastery and shared equipment prerequisites are confirmed directions in Group H; exact implementation remains open. Manual → metalworking → mechanized → automated production is a suggested progression arc. Camera-independent interaction architecture and an overhead management mode are candidates. Atmospheric day/night, no mandatory sleeping and no offline simulation are confirmed in Group E; seasons, combat, NPC implementation and multiplayer remain undecided. Narrative direction is recorded in Group C.

## Technical direction (proposed)
Unity/C#, PC-first, namespace PlotTwist; Unity version/render pipeline/input approach TBD. Modular data-driven definitions for items, crops, trees, recipes, tools, upgrades and machines; persistent instance state separate from definitions; shared interaction, inventory, economy, simulation clock, save/load and processing systems. Test each playable batch. No Android code migration.

## Open decisions
Exact world layout/scale and regional implementation; target platforms; Unity version/render pipeline; detailed crop/economy playtest tuning; mastery thresholds; automation logistics; detailed art direction. Commercial name availability unchecked.


## Production chains and professions (10/10 directions confirmed)

See [production-chains.md](production-chains.md). Early professions remain largely independent, with increasing optional supply-chain interdependence and processing complexity. Buy inputs or specialize; no unrelated profession gate. Hands-on tools progress to active-time independent machinery, repeat recipes, queues, connected logistics and stock targets. Materials and craftsmanship influence selected quality grades; flexible material substitutions and useful byproducts support specialization and circular production without mandatory waste management. Standard recipes included with equipment; specialized recipes/blueprints can be purchased, discovered or researched. Physical bulk transport progresses to explicitly connected storage and automation. Profitability balances input opportunity cost, workload, capital, throughput, quality and later market demand; raw suppliers, processors and advanced manufacturers remain legitimate businesses. No offline production, compulsory food spoilage or new first-playable scope. Specific catalogues, rates and recipes remain provisional.


## Forestry and woodworking (10/10 directions confirmed)

See [forestry-woodworking.md](forestry-woodworking.md). Hybrid natural/cultivated/purchased woodland; staged maturity, low-care established trees, species-specific footprints and optional spacing, controllable regeneration and coppicing; physical felling/trunk processing progressing to mechanization. Shared tree growth with specialized orchards and groves; recurring harvests without mandatory replanting. Manual-to-industrial wood processing, optional timber treatment, useful byproducts, furniture and construction products with selected template customization. Independent equipment branches, shared compatible infrastructure, and patience/specialization-based economics with crops retaining liquidity advantages. Exact species, recipes, growth, prices and equipment catalogue provisional; first playable v1.6 unchanged.


## Mining and smithing (10/10 directions confirmed)

See [mining-smithing.md](mining-smithing.md). Surface gathering first, progressing to sustainable owned extraction sites and rule-based generated underground mines with connected, persistent expandable modules. Physical predefined deposits, optional prospecting, direct smelting and optional efficiency-enhancing refinement. Restrained metal/alloy catalogue, reusable component categories and simple-to-specialized manufacturing. Independent equipment branches with compatible shared infrastructure. Immediate labor-based income and investment-driven throughput; no mandatory hazards, detailed metallurgy or free-form excavation requirement. Exact resources, recipes, equipment, generation rules and rates provisional; first playable v1.6 unchanged.


## Fishing and aquaculture (10/10 directions confirmed)

See [fishing-aquaculture.md](fishing-aquaculture.md). Accessible public-water rod fishing with forgiving timing and optional rare-fish challenges, habitat-specific species, renewable shared populations and early limited passive traps. Optional bait and reusable lures. Persistent stocked ponds with simplified feeding and recurring surplus harvest, no compulsory breeding or fish deaths from neglect. Direct sales, artisan/commercial processing and independent equipment branches with shared infrastructure. Balance immediate active income, early passive income and investment-driven production without dominant profession. No compulsory spoilage, detailed water chemistry or offline production. Examples and balance provisional; first playable v1.6 unchanged.


## Land expansion and construction (10/10 directions confirmed)

See [land-construction.md](land-construction.md). Contiguous varied parcel purchases first, later remote properties and specialized estates; transparent resource/location/terrain/infrastructure-based valuation with modest scaling. Progressive clearing, flattening, slopes and ponds subject to technical feasibility. Grid-snapped functional buildings and optional free decoration placement; affordable prefabs, extensions and optional modular construction. Buy, self-build/material supply or commission; flexible workshops with individually placed machines and practical infrastructure benefits. Dirt-to-paved roads, bridges and loading areas, in-place upgrades and eligible relocation preserving contents, optional organic settlement development. No mandatory town management. Exact costs, dimensions and technical details open; first playable v1.6 unchanged.
