# Agricultural equipment progression — design framework v0.2

Status: ten equipment design decisions confirmed; proposed equipment catalogue remains subject to detailed design and balance. Existing confirmed rules and first-playable prices are authoritative in first-playable.md v1.5. All additional equipment nodes, dependencies, capabilities, technologies, crafting materials and batch suggestions in this document are proposals, not approved implementation scope. No new prices or recipes are locked. References: #10 unified upgrades, #14 automation, #15 advanced content, #21 first-playable investments.

## Principles
- Independent, branching acquisition trees. Previous nodes within a chosen branch are required; do not require all siblings or unrelated professions. Record acquired upgrade IDs permanently. Buy or craft unlocks the same node. Merchant purchases/commissioning allow players to specialize without having to personally mine or craft.
- Tiers describe equipment, not player levels: T1 manual, T2 improved, T3 specialized/passive, T4 mechanized, T5 automated, T6 precision. No global tier gate. Multiple branches possible in one save; no prestige or forced obsolescence.
- Distinguish acquisition prerequisites from operating dependencies. Ownership unlock is persistent, but machines need actual installed equipment, compatible supply, materials and optional power to run. Cross-branch dependencies must be functional (e.g. power for powered pump), not arbitrary purchase chains. Where alternative compatible infrastructure works, use OR prerequisites.
- Existing hold-to-repeat stays free; faster tools do not shorten biological growth simply by working faster. Respect actual crop footprint, moisture, health, care loss floors, inventory/capacity, ownership and atomic effects. Scale efficiency, not magical yield multipliers. Keep manual tools useful for gardens, greenhouses, odd corners and low-volume work.
- Operating costs primarily while running advanced machinery; optional shutoff, no compulsory debt or offline upkeep. No new penalties for basic farming. Later nutrient/soil/market diversification mechanics remain separate.

## A — Handheld watering
ID | Proposed tier | Node | Acquisition prerequisite | Main benefit
---|---|---|---|---
W01 | 1 | Basic can (confirmed, free) | Starter | 8 water units
W02 | 2 | Larger can (confirmed, 450) | W01 | 24 units
W03 | 3 | Three-tile watering tool (confirmed, 800) | W02 | Up to three valid adjacent 1x1 crops/action; 24 units; pumpkin existing atomic 4-cell rule
W04 | 3 | Precision nozzle | W02 | Target individual plants; avoid waste once partial doses/optimal moisture exist
W05 | 3 | Portable tank | W02 | More water capacity, mobility trade-off
W06 | 4 | Wide spray tool | W03 | Larger footprint; maintain per-cell resource accounting
W07 | 4 | Metered sprayer | W04 | Adjustable delivery for differing moisture needs
W08 | 4 | Water trolley | W05 | Mobile reservoir/refill source; position manually
W09 | 5 | Powered sprayer | W06 | Rapid wide-area delivery; power while operating
W10 | 6 | Smart sprayer | W07 | Sensor-assisted dosing; compatible sensors required
W11 | 5 | Mobile tanker | W08 | High-capacity field distribution; compatible vehicle if towed

Only W01–W03 are first playable. W04/W07/W10 depend on future partial dosing/optimal moisture design for efficiency benefit; not a current moisture-rule change. Cumulative W02+W03 = 1,250 coins.

## B — Stationary irrigation (independent from handheld)
ID | Tier | Node | Acquisition prerequisite | Main benefit
---|---|---|---|---
I01 | 2 | Well (confirmed, 600) | None | Free local manual refills
I02 | 3 | Reservoir | I01 | Stored water, future compatible alternative sources
I03 | 3 | Gravity-fed network | I02 | Low-pressure supply
I04 | 4 | Powered pump | I02 | Pressurized supply, power on use
I05 | 4 | Drip irrigation | I03 | Targeted water distribution
I06 | 5 | Sprinkler network | I04 | Automatic area coverage
I07 | 6 | Smart irrigation controller | I05 OR I06 | Moisture-responsive scheduling; requires compatible emitters/sensors

Only well first playable. Reservoir/pipe/pump placement, pressure/flow, power consumption, refill rates and partial doses are future design. No requirement to buy handheld upgrades for stationary irrigation. Well acquisition as proposed branch root does not imply installed well is the only future water source.

## C — Soil preparation
ID | Tier | Node | Acquisition prerequisite | Main benefit
---|---|---|---|---
S01 | 1 | Basic hoe (confirmed, free) | Starter | 0.8 s per tile
S02 | 2 | Improved hoe (confirmed, 350) | S01 | 0.5 s per tile
S03 | 3 | Broad hoe | S02 | Multiple adjacent eligible cells
S04 | 3 | Precision cultivator | S02 | Narrow beds and selective work around crops
S05 | 4 | Manual/push cultivator | S03 | Prepare rows with fewer actions
S06 | 4 | Motor cultivator | S05 | Powered row preparation
S07 | 4 | Tractor cultivator attachment | S06 | Large-area soil preparation; requires compatible tractor
S08 | 5 | Automated cultivator | S07 | Assigned bounded field work, obstacle checks
S09 | 6 | Precision tillage controller | S08 | Soil-map-guided operations; sensor/soil system required
S10 | 4 | Precision powered cultivator | S04 | Selective shallow preparation with lower disturbance, future soil mechanics

Only S01–S02 first playable. Preserve prepared soil after harvest. Tillage around existing plants must not inadvertently destroy them; clearing is separate confirmed action. Soil disturbance is future design, not mandatory repeated tillage.

## D — Planting and harvesting
ID | Tier | Node | Acquisition prerequisite | Main benefit
---|---|---|---|---
P01 | 1 | Hand planting (existing interaction) | Starter | Individual seed placement
P02 | 2 | Seed dibber | P01 | More efficient planting
P03 | 3 | Row seeder | P02 | Plant configurable rows; consumes seeds individually
P04 | 3 | Precision planter | P02 | Crop spacing and footprint-specific placement
P05 | 4 | Powered seeder | P03 | Faster row planting
P06 | 4 | Tractor seeder attachment | P05 | Large-field planting; tractor required
P07 | 5 | Automated seeder | P06 | Assigned planting area and seed supply
P08 | 6 | Precision seeding controller | P07 | Crop-map prescriptions; supports advanced soil data
P09 | 4 | Precision transplanter | P04 | Seedlings/large crops; nursery system if introduced
H01 | 1 | Hand harvest (existing interaction) | Starter | Select crop; E remains available
H02 | 2 | Harvest basket | H01 | Bulk collection of compatible produce; real container capacity
H03 | 3 | Row harvester | H02 | Compatible mature single-tile crops
H04 | 3 | Selective harvesting tool | H02 | Recurring fruits/fragile crops, avoid removing plant
H05 | 3 | Produce lifting cart | H02 | Bulky crops/large footprints
H06 | 4 | Powered row harvester | H03 | Faster harvesting of suitable rows
H07 | 4 | Tractor harvest attachment | H06 | Large-scale harvesting; tractor required
H08 | 5 | Automated harvester | H07 | Assigned fields, output container and capacity
H09 | 6 | Sensor harvest controller | H08 | Harvest based on maturity/quality and settings
H10 | 4 | Selective fruit picker | H04 | Assist recurring fruit harvests
H11 | 4 | Powered produce lifter | H05 | Bulky harvest handling

P01 and H01 are first-playable interactions, not added items or purchases. Later planting must validate each whole footprint and available seeds, skip invalid placements predictably; no accidental crop removal or consumption. Harvest compatibility matters: row equipment does not automatically harvest a 2x2 pumpkin or recurring tomato plant; choose suitable attachments. Harvest once per plant/cycle, honor real storage capacity, do not destroy recurring plants by default. Grain combine and orchard-specific attachments are future crop-dependent extensions, not universal harvester upgrades. Exact working widths, speeds, bonus values and item models TBD.

## E — Soil care and crop knowledge (optional later)
ID | Tier | Node | Acquisition prerequisite | Main benefit
---|---|---|---|---
C01 | 2 | Hand weeder | None | Selective weed removal
C02 | 3 | Row weeder | C01 | More coverage
C03 | 4 | Powered weeder | C02 | Efficient field work
C04 | 5 | Automated weeding attachment | C03 | Assigned areas
F01 | 2 | Compost bin | None | Turn suitable organic waste into compost
F02 | 3 | Compost tumbler | F01 | Higher capacity/throughput
F03 | 4 | Compost processing station | F02 | Bulk processing
F04 | 3 | Hand spreader | None | Controlled amendment application
F05 | 4 | Powered spreader | F04 | Broad application; material accounting
F06 | 5 | Automated spreader | F05 | Assigned zones and input supply
K01 | 3 | Soil test kit | None | Reveal soil characteristics
K02 | 4 | Soil analysis station | K01 | More detailed nutrient information
K03 | 5 | Field sensors | K02 | Monitor moisture/soil conditions
K04 | 6 | Precision farm controller | K03 | Use data to guide compatible machines, optional control
G01 | 3 | Cold frame | None | Protected small growing space
G02 | 4 | Greenhouse | G01 | Controlled environment
G03 | 5 | Climate control | G02 | Powered environmental regulation
G04 | 6 | Hydroponic growing system | G03 | Specialized controlled growing method

Basic agriculture stays viable. Weeds/compost/nutrients, greenhouse climate, sensors, breeding, hydroponics require their own design. No automatic guarantee of accelerated growth or yields. Compost production and application independent, since bought compost is valid. Research and discoveries complement equipment rather than forcing profession XP prerequisites.

## F — Shared transport, machines and logistics
ID | Tier | Node | Acquisition prerequisite | Main benefit
---|---|---|---|---
L01 | 1 | Starting backpack (confirmed, free) | Starter | 6x4
L02 | 2 | Larger backpack (confirmed, 450) | L01 | 6x6
L03 | 3 | Handcart | None | Manual bulk transport
L04 | 4 | Utility vehicle | L03 | Powered cargo transport
L05 | 4 | Cargo trailer | L04 | Higher capacity; compatible towing vehicle
L06 | 5 | Automated cargo transport | L05 | Assigned source/destination route
M01 | 3 | Walk-behind power unit | None | Small powered equipment platform
M02 | 4 | Compact tractor | M01 | Compatible field attachments
M03 | 4 | Heavy tractor | M02 | Larger compatible attachments/working load
M04 | 5 | Guided tractor | M02 | Assisted/automated field operation
M05 | 6 | Autonomous field platform | M04 | Independent configured jobs
D01 | 3 | Field collection point | None | Local output buffer
D02 | 4 | Bulk storage | D01 | Larger buffer
D03 | 5 | Loading station | D02 | Transfer between compatible containers
D04 | 5 | Conveyor/distribution network | D03 | Move eligible goods to storage/processing
D05 | 6 | Logistics controller | D04 | Route/priority control

Backpack first playable; other transport/manufacturing/logistics later. Merchant cart collection remains available; does not become a player-owned automated vehicle. Tractor attachment purchase prerequisites are branch-specific; operating dependency is compatible tractor, power/fuel if applicable. Automated attachment needs compatible guided/autonomous platform OR installed stationary system where suitable. No need to acquire heavy tractor to automate a compact farm. Avoid duplicating separate vehicle/storage design when those systems are developed.

## G — Manufacturing and purchase alternatives (examples only)
Woodworking: handles, frames, carts, crate components. Mining/smithing: tool heads, metal tanks, nozzles, gears, axles, blades, pipes and fittings. Later processing/industry: seals, hoses, motors, pumps, sensors, control components. Buy finished tools, buy components and assemble, commission merchant/craftsperson, or produce components yourself. Example recipe concepts: improved hoe = handle + forged head; gravity irrigation = reservoir + pipe + valves; tractor seeder = frame + seed hopper + metering assembly; smart controller = sensors + control components + housing. Exact ingredients, quantities, merchant stock/commission access and prices undecided. Crafting must not bypass acquired prerequisite IDs, and acquired prerequisite should not require keeping every old tool. No forced self-production profession.

## H — Automation operating rules and delivery
Proposed common job flow: assign owned area and supported task/crop -> validate equipment, power, materials, capacity -> run with observable progress -> stop safely on missing input/output full/invalid target -> resume after resolution or player command. Explicit pause/stop, no offline progress, no duplicate harvest/sale, no auto-spending without configured limits. Manual actions and automated actions use shared validation/reservations; no conflicting simultaneous work. Power and fuel systems TBD. Batch 02 unchanged; shared buy/craft trees after foundational professions (#10), construction/stationary networks as relevant in #13, powered/automated production in #14, soil/precision and mastery in #15. Introduce in playable increments; no need to implement every node before later batches begin. Data definitions should support alternative prerequisites, operating requirements, effects and stable IDs, but avoid premature simulation complexity.

## Review questions
1. **Confirmed — hybrid machinery, emphasizing modular vehicles.** Shared tractors and interchangeable attachments are the primary mechanization path; compact independent powered tools remain useful for small or constrained plots, and purpose-built industrial machines may complement tractors at scale. Players can invest in a reusable vehicle platform and expand its capabilities through compatible attachments, without buying a separate vehicle for every activity. No requirement to acquire every machine type. Exact vehicle classes, attachment compatibility, costs, power and operating controls remain open. No first-playable scope change.
2. Later prices, recipe quantities, exact working widths, runtime costs, power sources, unlock timing, crop compatibility, job controls and precision agriculture require balancing/design before implementation. This draft is not final numerical progression.


## Confirmed equipment decision 2 — Simplified capability-based vehicle compatibility

Hybrid machinery emphasizes modular vehicles. Vehicle classes are provisionally walk-behind, compact, utility and heavy tractors. Within the vehicle acquisition branch, preceding upgrades are required; previously acquired IDs persist. Attachments have simple, readable compatibility requirements: connection class, minimum power/capability and, where useful, lifting or towing capacity. Avoid detailed engineering simulation or strict exclusive tier locks. Compatible smaller implements can be retained when moving to larger tractors; do not assume every attachment fits every vehicle. Walk-behind implements may use a distinct connection class. Show compatibility before purchase/crafting and attachment, with clear reasons for rejection. Smaller platforms remain useful for maneuverability, confined areas and lower operating costs. Illustrative compatibility: basic seeder compact/utility/heavy; medium cultivator utility/heavy; large seeder heavy; small cargo trailer all compatible classes; heavy cargo trailer utility/heavy. Exact classes, hitch standards, capability values, dimensions and prices remain provisional. Vehicle and attachment acquisition branches remain independent, with actual compatible equipment required for operation. No first-playable scope change.


## Confirmed equipment decision 3 — Progressive vehicle operation and automation

Vehicles progress from manual driving and attachment operation to assisted steering/row alignment, assigned field jobs and coordinated production automation. Manual operation remains available at every stage; the player may automate commercial fields while tending other plots by hand. Automation is acquired through relevant equipment and guidance/control upgrades, not a global player-level gate. Proposed operating defaults: clearly select owned field, task, compatible machine/attachment and input/output destinations; show job progress and resource/capacity limitations; allow safe pause, cancel and manual takeover. Stop on blocked paths, missing resources, full output or incompatible equipment without duplicate consumption or harvest. Coordinated workflows may sequence soil preparation, planting, watering, harvesting, transport and optional repeat cycles, with actual prerequisites and crop compatibility checked each time. Do not require automatic replanting or crop removal unless configured. No offline simulation. Exact driving controls, pathfinding, assistance tiers, job scheduling, coordination and automation costs remain open. No change to first-playable scope.


## Confirmed equipment decision 4 — Progressive energy system

Start powered machinery with simple fuel consumption, then introduce electric equipment, alternative generation, energy storage and distribution as optional advanced infrastructure. Early examples: fuel-powered tractors, cultivators, pumps and generators. Later examples: electric stationary pumps/workshops, electric vehicles and charging, solar/wind/potential water-powered generation, batteries and distribution networks. Energy sources and technologies are illustrative, not finalized content. Players can buy energy resources or develop their own production; no compulsory energy-production specialization or unrelated profession gate. Consume energy primarily during operation; idle/shut-down machinery must not accumulate compulsory expenses or debt. Insufficient fuel/power pauses jobs safely with clear feedback and no duplicate resource consumption; preserve manual alternatives, explicit stop and restart controls, and active-time-only simulation. Energy accounting should be readable rather than a detailed electrical-engineering simulator. Exact fuel types, units, consumption, power capacities, network rules, renewable variability and commercial energy sales remain open. No first-playable scope or price changes.


## Confirmed equipment decision 5 — Hybrid maintenance emphasizing performance-based deterioration

Basic and improved hand tools remain maintenance-free. Advanced powered equipment and machinery gradually lose efficiency through actual use, with servicing restoring performance. Favor bounded speed and energy-efficiency penalties over equipment breakage; even severely neglected equipment remains usable. No random catastrophic breakdowns, permanent equipment loss, idle/offline deterioration, or compulsory debt. Show condition and its practical effects clearly before servicing. Players may buy maintenance services, use purchased or self-produced replacement components, or eventually operate a workshop; no required unrelated profession. Optional preventive and automated servicing may become available as industrial operations develop. Example condition model (illustrative only): speed 70–100%, energy efficiency 60–100%, reliability unchanged; exact degradation rates, service intervals, costs, components and automation controls remain open. No first-playable scope or price changes.


## Confirmed equipment decision 6 — Progressive physical attachment handling

Hybrid attachment handling emphasizing physical equipment. Attachments persist as physical world objects; drive near a compatible implement and connect via an assisted interaction, with generous alignment tolerance and clear compatibility/clearance feedback. Disconnect on suitable owned ground; the implement stays where placed and retains persistent state. Avoid tedious precision reversing, mandatory storage buildings, teleporting implements from arbitrary locations, and outdoor-storage deterioration. Optional designated parking/sheds and workshops organize equipment and make swapping and servicing more convenient. Later automated equipment stations may allow compatible autonomous vehicles to physically collect and exchange implements for assigned jobs. Proposed default: validate coupling compatibility, available clearance, and equipment/job state atomically; prevent duplication and conflicting reservations on attach/detach or save/load. Exact coupling distance, controls, storage limits and automated station behavior remain open. No first-playable scope or price changes.


## Confirmed equipment decision 7 — Simplified hybrid equipment ownership

Emphasize simple replacement by default while retaining deliberate fleet ownership. Ordinary hand-tool upgrades replace the previous version; backpack, engine, guidance and other compatible modifications upgrade in place. Stationary machinery upgrades in place where suitable. Direct vehicle and attachment upgrades offer a default trade-in/replacement route or an explicit keep-existing-equipment choice. Players may deliberately purchase additional machines for parallel operations. Trade-in applies a clearly displayed credit and transfers the old asset only upon successful atomic purchase; no accidental disposal or duplication. Compatible existing attachments remain owned when a tractor is replaced. Previously acquired prerequisite IDs persist even after sale or trade-in. Explicit retention supports manual work in smaller spaces and later parallel automation, rather than automatically accumulating obsolete equipment. Proposed safeguards: require confirmation of the selected asset and net cost; do not silently dispose of cargo, attached implements or active-job resources; validate space and stop/reassign active jobs before trade-in. Exact resale values, modification compatibility, delivery/parking and transaction UI remain open. First-playable simple tool replacement remains unchanged; no new prices or scope.


## Confirmed equipment decision 8 — Hybrid customization emphasizing functional improvements

Allow meaningful functional component upgrades alongside optional cosmetic customization. Proposed component categories: engine (power and attachment compatibility), fuel tank (operating duration), tyres (traction and terrain), transmission (working speed and energy efficiency), guidance (assistance and automation), and paint/cosmetic details. Limit customization to a manageable number of meaningful slots, with platform-specific compatibility and performance ceilings; a fully upgraded compact tractor should not universally outperform heavier platforms. Functional upgrades modify the existing asset, respect relevant acquired prerequisites, and support purchase or crafting without requiring unrelated professions. Show effects and compatibility before installation. Visual customization is optional and should not be required for performance. Exact slots, component trees, costs, recipes, installation controls and trade-offs remain proposals. No first-playable scope or price changes.


## Confirmed equipment decision 9 — Hybrid acquisition: purchase, manufacture, commission

Players can buy finished equipment, manufacture it themselves from purchased or self-produced components, or commission a specialist to assemble it using supplied materials and a service fee. All routes satisfy the same persistent acquisition prerequisite IDs; none bypasses required preceding upgrades in the chosen branch. No requirement to personally develop mining, smithing, woodworking or engineering to remain a successful farmer. Self-manufacture may reduce direct cash expense but requires materials, productive infrastructure and time; evaluate total opportunity cost, not just cash. Commissioning bridges the gap between buying finished equipment and vertically integrated production. Finished equipment purchases prioritize convenience. Proposed safeguards: disclose total required inputs, service fee, lead time and compatible output before commitment; reserve/consume inputs atomically; preserve commissioned orders and delivery state on save/load. Merchant availability and specialists should develop with the economy without permanently blocking alternative professions. Exact recipes, prices, lead times, merchant stock, commission access and delivery rules remain open. No first-playable scope or price changes.


## Confirmed equipment decision 10 — Hybrid technology progression emphasizing acquisition and economic development

Standard equipment advances through acquired predecessor nodes and available purchase, manufacture or commission routes. Industrial equipment becomes available as compatible production capabilities or specialist suppliers develop; do not require the player personally to pursue unrelated professions. Discoveries, experimentation and research principally unlock optional specialized or innovative technologies, such as precision agriculture, improved crop varieties and advanced automation. Research may be pursued personally or commissioned from specialists where appropriate; avoid a universal research-point currency gating ordinary equipment. Technology availability, persistent acquisition unlocks and actual operating prerequisites are distinct. Settlement development must remain adaptable if the player changes focus, and alternative routes must avoid permanent lock-in. Exact supplier thresholds, research activities, costs, lead times, technology definitions and commissioning access are open. No first-playable scope or price changes.

## Framework review complete (10/10)

Confirmed: modular-first hybrid machinery; simple capability compatibility; progressive manual-to-automated operation; progressive energy; maintenance through bounded performance loss; physical assisted attachment handling; replacement-default ownership with explicit retention; functional-first customization; purchase/manufacture/commission acquisition; acquisition/economic-development-first technology progression with optional research. The catalogue above is illustrative, not an approved fixed content list or numerical tree. Review specific nodes, dependencies and costs when the relevant batch approaches. first-playable.md v1.5 remains authoritative for Batches 01–02.
