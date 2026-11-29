# Plot Twist — First playable specification (v1.3)

Status: approved feature scope; 30/30 original design directions agreed in #16; refinement 31–45 confirmed (Groups G–I); 45/45 total decisions agreed. All numeric values, control details not explicitly agreed, and implementation defaults in this document are **provisional test parameters**, not permanent commitments. This is the actionable source for Batches 01–02; it supersedes contradictory earlier proposals for those batches. The broader design remains in [game-design.md](game-design.md). No implementation completion is implied. Codex implements; design changes discovered in playtests should be reported, not silently substituted.

## 1. Experience and scope

A first-person cozy production sandbox. Start on a tiny plot with a tent and build a local economy from almost nothing. Progression is steady leaning slower, with player-defined milestones, optional guidance and no mandatory daily routine. Crop care matters but losses are bounded. Automation later reduces obligations while manual work stays available. A diverse natural landscape suggests future forestry, mining, fishing and settlement growth. Players choose expansion direction based on their ambitions and can change or combine specializations in the same save. No mandatory endgame or prestige reset. Simple charming stylized 3D, rounded forms, warm colors, readable assets, light effects.

**Required in first playable:** all approved essentials and additions: movement, targeting, tools, spatial inventory/tool belt, save/load, active clock/day-night, starter campsite and trading point, invisible farm grid, four crops including multi-tile pumpkins, mandatory watering, crop health and harvest timing, recurring harvests, direct trade, merchant collection with combined buy/sell orders, renewable foraging, emergency seeds, basic equipment upgrades, adjoining land purchase, buildable well, first permanent shelter, companion planting, discovery journal, quick skippable introduction, contextual guidance and satisfying feedback. Do not cut approved additions to meet a milestone; stage them within Batch 02.

**Later, not first playable:** forestry/groves, woodworking, mining/smithing, equipment crafting (buy-or-craft remains long-term), fishing, processing, full construction system, machinery/automation, settlement simulation, advanced agricultural management (weeds, compost, fertilizer, soil/nutrients, rotation, pests and breeding), profession mastery, dynamic markets and industrial operating costs, remote properties, overhead mode, swimming/vehicles. No mandatory quests, stamina, debt, sleeping, offline checks or survival damage.

## 2. First hour and core loops

- Immediate: aim/select → valid action → tactile feedback → changed world/inventory.
- Farming: prepare owned soil → plant seed → maintain soil moisture → harvest → store/sell → buy seeds or improvements.
- Growth-time activities: prepare more land, forage, explore, trade, arrange collection, plan layouts, consult discoveries.
- Progression: invest money → visibly improve capacity/efficiency/property → pursue a chosen next goal. Long-term buy-or-craft routes and optional specialization.

| Active playtime | Target experience (not deadline) |
|---|---|
| 0–1 min | At tent with tools, see trading/water directions, start exploring or hoeing; optional contextual tips |
| 1–5 min | Prepare and plant a small mixed garden, water soil, see seedlings |
| 5–15 min | Water when needed, forage, first radish harvest and sale, understand reinvestment |
| 15–30 min | Carrots mature, try tomatoes/pumpkin or companion discovery, use storage and order collection |
| 30–60 min | Establish cash flow, choose first upgrade or adjoining parcel, plan well/cabin, continue at own pace |
| 60–120 min | More productive property, recurring crops and collections, several investments possible |
| 2–3 hours | Permanent shelter is a suggested longer goal, not a required unlock or fixed schedule |

Example relaxed cash-flow path (not a simulation of labor): 50 starting coins, five gifted radish and three gifted carrot seeds. Sell five healthy radishes for 50, purchase ten radish seeds for 50, sell three healthy carrots for 69 and ten radishes for 100, buy five carrot seeds for 60 and sell for 115: 274 coins before other costs. This permits a 250-coin can but leaves 24 for replanting; saving or expanding instead is valid. Actual elapsed time depends on watering, travel, stagger and care. Playtest both active and leisurely paths; tune prices/costs if upgrades happen much earlier/later than intended. No artificial waits or deadlines.

## 3. Controls and interaction

PC-first, Unity 6 / C# / URP proposed; verify actual project version, CLI and settings on developer machine before implementation. Namespace PlotTwist. Modular, data-driven definitions and separate persistent instance state. No code from Sowftly.

| Input | Action |
|---|---|
| WASD / mouse | Move / look |
| Shift / Space / Ctrl | Unlimited sprint / jump / crouch |
| LMB | Use selected item/tool; hold repeats on eligible targets |
| RMB | Secondary action if applicable |
| E | Interact/collect/harvest independent of equipped tool; hold repeats for harvest/collect only |
| 1–8 / wheel | Hotbar selection (provisional count) |
| Tab / Esc | Inventory / pause (provisional) |

Adjust mouse sensitivity, FOV, optional head bob off by default. No fall damage or movement stamina. Aim assistance favors nearest valid visible target near crosshair; direct deliberate aim wins, no through-wall or out-of-range action. Default reach 2.5 m, configurable. Highlight target and valid/invalid footprint; concise prompt and reason if blocked. Repeat checks target, range, resources and capacity at each action; release stops starting new actions, never duplicate effects. No action repeats on merchant confirmation or destructive operations. UI captures input; no tool action through menus. Proposed durations: hoe 0.8 s, planting 0.4 s, watering 0.5 s, harvest 0.5 s; tune to responsiveness. Feedback: short animations, soil/plant visuals, water, particles, distinct SFX and ambient birds/wind/water; no long animation locks.

## 4. World and starting property

Provisional 1 m farming cells, 8 × 8 m owned starter parcel; 2 × 2 tent, 1 × 1 chest, clear unprepared grass. Player chooses growing layout around initial facilities. Natural water and trading point each within roughly 20–30 seconds' walking, plus nearby renewable forage. Unowned land explorable; cultivation/construction only on owned suitable unobstructed ground. No planting through buildings or outside ownership. Mark boundary with subtle posts/preview when relevant. Provide basic night visibility (ambient moonlight or free light) so night never stops work.

Starter: 50 coins, five radish seeds, three carrot seeds, basic hoe and watering can in tool belt (can starts full), tent and 8 × 4 chest. No debt. Starting resources are provisional. Trading point represents travelling/outpost merchant access; no developed village yet. First playable uses a small handcrafted starter environment with scenery suggesting future professions: open plains for cultivation, woodland, rocky hills, water and future road access. Keep starter layout and parcel data extensible to additional authored or generated regions; no region generator, full open world, later professions or settlement simulation required now. Reserve plausible expansion routes so no initial choice forecloses later activities.

Atmospheric 60-active-minute day/night cycle; start morning. Pause, modal inventory/trade/order/handbook menus and exit freeze simulation; no offline time/neglect. Work/growth continue at night. Save manually anytime outside an atomic transaction; auto-save at safe intervals and after transactions; load resumes same clock and world state. No mandatory sleep, time skipping or functional merchant hours. Menu freeze is a test default.

## 5. Farming simulation

Invisible grid, placement preview only when relevant. Prepare grass with hoe; prepared cells persist after harvest. Plant consumes one seed only after entire footprint validates. Pumpkin is one plant covering four cells (2 × 2) with one ID and one seed; targeting any occupied cell resolves that plant. Soil remains prepared after harvesting or replacing crop. Allow explicit remove/cancel confirmation with no automatic refund; no accidental destruction. Avoid irreversible loss from required workflows; voluntary discard is excluded from crop neglect guarantee.

### Crop defaults and economy

Currency supports tenths of a coin internally (integer minor units), display decimals only as needed. No integer rounding below the neglect floor. Values per item unless noted. Healthy sales exclude companion bonus and labor/travel.

| Crop | Footprint | Seed | First growth | Regrowth | Harvests/life | Yield each | Healthy unit price | Lifetime sales | Net/tile/hour |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Radish | 1×1 | 5 | 5 min | — | 1 | 1 | 10 | 10 | 60 |
| Carrot | 1×1 | 12 | 12 min | — | 1 | 1 | 23 | 23 | 55 |
| Tomato | 1×1 | 40 | 25 min | 10 min | 8 | 4,4,4,4,4,3,2,1 | 4.5 | 117 | 48.63 |
| Pumpkin | 2×2 | 60 | 35 min | — | 1 | 1 | 172 | 172 | 48 |

Tomato has five full harvests followed by 75%, 50%, 25% yield, then ends after the eighth harvest (95 watered minutes). Player can remove an ageing plant early; show harvest count and next yield before replacement. Natural ageing affects yield separately from neglect. This is a provisional integer-yield model preserving seed cost; full healthy lifetime sales 117, net 77. Short crops retain the theoretical advantage; validate recurring replacement economics in playtest. A healthy pumpkin is less profitable per tile than a radish, but one harvest handles four tiles. Net/tile/hour = (lifetime sales − seed price) × 60 / (occupied tiles × growth minutes). Price and yield data editable; no dynamic market needed yet.

### Continuous soil moisture, recovery and quality (Group G; replaces stage-based watering)

- Soil moisture is continuous per prepared tile, 0–100%, persisting even when empty. Prototype starts at 0%, drains 10 percentage points per active minute, and one water unit tops up a tile to 100%; no penalty for watering early, no consumption if already full. Crops grow only while every occupied cell has moisture above zero; inspect minimum moisture for multi-tile crops. Pumpkin watering tops up its footprint once, consuming one unit per non-full cell; reject atomically if insufficient water. Basic can 8 units, free refill at water source/well. Mature plants need no water for quality, but soil still dries. No offline decay. Visual moisture, growth state, health, age and expected yield. Future crop-specific rates, rainfall, soil types, irrigation and optimal moisture ranges (including overwatering) are not initial requirements.
- Partial recovery: track health 0–100 and lasting damage 0–100 per harvest cycle. Start health 100, damage 0. Dryness pauses growth; allow two continuous dry minutes without damage. After grace, reduce health 5 points per dry minute; after five continuous dry minutes, also increase lasting damage 2 points per dry minute (cap 100). Clamp health to [0,100 − lasting damage]. When moist, resume growth, recover health 5 points per minute up to that cap, reset continuous dry timer; accumulated lasting damage persists until harvest. Values provisional, use active simulation time. Never kill plants from neglect. Reset care damage on next tomato regrowth; retain age, footprint and soil moisture.
- Mature harvest grace = max(5 minutes, current growth cycle duration); late severity = clamp((mature wait − grace)/(2 × grace),0,1). Combined severity S = min(1,(100 − health)/100 + 0.5 × late severity); freeze health on maturity. Mature crops remain harvestable. Late harvest is secondary to dry neglect. No storage or cart waiting penalties.
- Per-unit quality revenue uses healthy value H, allocated seed basis B and severe floor F. At S=0 price H; S=0.75 price B; S=1 price F; interpolate linearly. In integer tenths of a coin, allocate seed cost and 90% seed cost across planned lifetime units using quotient/remainder in stable harvest/unit order; round interpolation up to nearest tenth, never below F. For tomato, 26 lifetime fruits: 400 minor units allocated as ten at 16 and sixteen at 15; 360 floor minor units as twenty-two at 14 and four at 13. Align allocations in stable order. Healthy 4.5 each, complete poor lifetime 40, severe 36. Radish healthy/poor/severe 10/5/4.5; carrot 23/12/10.8; pumpkin 172/60/54. Preserve actual price on harvested items; stack identical crop and price/quality variants only. Full-lifecycle floor assumes all output harvested and sold; voluntary early replacement or discard not reimbursed. Natural age changes output count, not quality. These are test defaults, not proven balance.
- Companion discovery: fictional radish next to carrot (orthogonal footprint adjacency), qualifying neighbor present for at least 50% of moist growth; healthy radish +5% sale value (10.5), once only per harvest. No bonus if S>0, no negative pairings initially. Evaluate at harvest, unlock persistent journal entry with crops, arrangement, effect and repeatable explanation; first discovery subtle notification. Multi-tile neighbors count unique plant IDs. Later evolve to radius effects and biological relationships; not required for first playable.
- Advanced specialization later: equipment and knowledge emphasized, with practical experience/research/discoveries as complementary paths. No permanent class or compulsory advanced agricultural chores. Traditional, ecological, commercial and scientific approaches can be combined. Basic farming remains viable. Compost, crop rotation, mulching, selective breeding, pollination, greenhouses, soil analysis and hydroponics are future candidates.


## 6. Inventory, storage and hotbar

Spatial inventory with item footprints, per-item stack caps, rotation, automatic stacking, quick transfer, sorting/packing preview, and clear capacity failure. Starting backpack 6×4, chest 8×4. Tool belt 4 dedicated tool slots and 4 linked quick-access item slots, no extra item copies; equipped tools consume no backpack space; spare tools occupy grid. Default item dimensions/stack limits: seed 1×1/100; radish/carrot/tomato/berry 1×1/50; mushrooms 1×1/25; stone/branch 1×1/25; hoe 1×3/1; watering can 2×2/1; pumpkin 2×2/1. Future logs 3×1/5, not a required item. Capacity upgrades: 6×6 backpack and six tool slots as future-compatible progression; first playable includes purchasable backpack upgrade (450 coins provisional), tool belt upgrade can follow later. No separate weight restrictions initially; revisit if spatial system insufficient.

Grid rotation 90° for non-square items; merge only identical definition + variant and capacity; no overlap or loss; transfers/split/merge/rotation/sorting preserve counts. If no capacity, refuse harvest/collection without changing crop/resource, or allow transfer to accessible chest; never silently drop items. Invalid purchase leaves wallet and inventory unchanged. No selling or deleting essential equipped tools. Quick-access references clear/rebind safely when stacks consumed/moved. Chest accessed physically, persist contents. Items transferred in bulk via UI, not one-by-one physical handling.

## 7. Trading and merchant collection

Direct trade at nearby trading point: buy seeds/tools and sell carried produce/forage in selected quantities or bulk. Display unit price, quantity, totals, wallet, capacity and clear transaction confirmation. Price by recorded produce value. No required merchant opening hours. Seeds are purchased into inventory (not auto-charged on planting). Tools and upgrades bought from catalog; protected from accidental sale.

Collection order lets player sell stored goods without hauling them to the trading point, optionally ordering purchases against proceeds. Accessible via order panel from campsite/chest or trading point; no second trip required. One outstanding order initially. Select goods and requested purchases; forecast net but no payment/debit/reservation until loading (inventory can change). Merchant cart arrives at accessible fixed spot near property after 30 active seconds (provisional), waits indefinitely with no deadline/fee. Cart load via bulk transfer from carried goods or nearby owned storage, initiated by player at cart. Items actually loaded are held separately, editable/unloadable; no duplicate sale or auto loading. Cart provisional capacity 32 grid cells; multiple shipments possible, no capacity on order estimates beyond what can actually be loaded. Finalize only when net proceeds plus wallet covers purchases and delivery can fit chosen backpack/chest after sale; otherwise show shortfall and allow adjustment, partial order, or unloading. Settlement atomic: remove loaded goods, credit sales/debit purchases, deliver items, clear order/depart. No upfront cash if sales cover purchases. Cancel before settle returns loaded goods where space permits, otherwise retain cart until safe unloading. Persist pending/arriving/waiting/loaded cart, order and quantities; reload cannot double settle.

Example: 20 healthy radishes ×10 +15 carrots ×23 = 545; order 20 radish seeds ×5 +5 tomato seeds ×40 =300; player receives 245 and both seed stacks, if all goods actually loaded and sufficient destination space. Fees 0 initially. Visual cart/crate feedback; simple arrival/departure actor acceptable, no complex NPC schedules/pathfinding required. Collection does not replace direct trading.

## 8. Recovery, improvements and construction

Renewable free foraging: berries 2, mushrooms 3, branches 1, loose stones 1 coin each. Accessible without tools, ownership or spending; respawn active-time only (prototype 120 seconds per node) and enough nearby stock to earn ≥5 coins in about two minutes from bankruptcy. Foraging should complement, not dominate, productive farming. Emergency fallback at trading point: one free non-sellable radish seed if wallet <5, no seeds/crops/sellable goods accessible in backpack, chest or cart and no pending paid delivery. Re-evaluate only after recovery seed is consumed/lost/harvested; no free seed stockpiling. Recovery harvest sells normally (nominal seed basis 5); no debt. Always permit recovery once player frees capacity. Optional jobs later, not first playable.

Purchases available without farming-level gate. Independent investment branches remain freely selectable, but equipment upgrades require previously acquired prerequisites within their own branch. Purchase or craft satisfies the same prerequisite (crafting later); persist acquired upgrade IDs independently of equipped items. Show prerequisite, price and effect before purchase; reject locked purchases atomically. No requirement to acquire unrelated tools. Prices all provisional:
| Improvement | Cost | Effect |
|---|---:|---|
| Larger watering can | 250 | 24 water units vs 8 |
| Improved hoe | 350 | 0.5 s per tile vs 0.8 s |
| Adjoining parcel | 400 baseline | Another 8×8 owned plot; price stored per parcel |
| Backpack | 450 | Expand 6×4 to 6×6 |
| Well | 600 | Unlimited refill on owned land |
| Three-tile watering tool | 800 | Requires prior larger watering can purchase; up to three valid adjacent 1×1 crops per action, 24 capacity; deduct water per distinct crop; pumpkin needs one unit per non-full cell (up to 4) once |
| Wooden cabin | 1500 | First permanent shelter, visible property milestone |

Prototype equipment tree: basic can → larger can → three-tile watering tool (cumulative paid cost 1,050); basic hoe → improved hoe; basic backpack → larger backpack. Well, land and cabin are independent investments. These are first-playable examples; future branches specialize in precision, coverage and capacity. Acquire prerequisites once; no repeated prerequisite purchases to open another branch. Purchase upgrades replace old tool in belt atomically (no forced spare storage or duplicate), preserve relevant water up to capacity. No mandatory basic-tool repairs. Simple purchase/place building flow; ghost preview, valid flat owned clear footprint, no charge until confirmation, no overlapping crop/chest/structure. Well 2×2, cabin 3×3 provisional; cabin replaces tent only after valid placement, chest/items unaffected. Cabin is shelter/visual milestone, no compulsory sleep mechanic. Land purchase via boundary/parcel panel, only edge-adjacent to owned parcel; preview and confirm, no remote plots; price once, unlock cultivation/construction immediately, preserve original land. At least four neighboring parcels available, allowing player-directed contiguous expansion. Use stable parcel IDs, configurable dimensions, base price, boundaries and adjacency; comparable starter meadows use the 400-coin baseline. Full terrain/resource-specific valuation, modest progressive cost scaling, larger parcels and regional expansion are later design requirements, not additional first-playable scope. Fixed finite prototype region, expandable architecture. No permanent profession or settlement choice. No full structural building system required. Later construction supports prefab buildings, customizable templates and free modular construction; materials can be purchased or produced. Initial placement is sufficient.

## 9. Guidance and polish

Contextual standard hints, optional detailed step-by-step explanations, minimal setting, change anytime. Handbook available on demand: getting started, controls, growth/water, trading/cart, recovery, upgrade/land/construction and discovery entries. Optional playable introduction (target 2–3 minutes): arrival, merchant interaction, collect starter supplies, select tool, prepare a tile, plant and water. No waiting for maturity or long dialogue. Skip available before and during introduction; completing or skipping grants the same total starter package (50 coins, five radish and three carrot seeds counting tutorial-planted seeds, tools, tent and chest). Track grants and tutorial progress persistently; skipping mid-way must preserve valid work without duplicating or withholding supplies. No exclusive tutorial rewards or forced objectives. Keep tool prompts readable, feedback on invalid actions, visibly different crops/growth states, ambient day-night and sound. Basic placeholder assets acceptable during foundation, replace with coherent stylized assets before acceptance; prioritize readable, charming and responsive over expensive effects.

## 10. Acceptance gates and playtest

Batch 01 gate: clean clone opens/runs in verified Unity version; first-person controls and settings work; assisted targeting and single/repeat interaction test; spatial inventory/rotation/stacking/tool belt/transfer tested, no lost/duplicated items; active clock freezes in pause/exit and reload matches test state. Record exact version, pipeline, test commands/results. No claim of completion without evidence.

Batch 02 final gate (all approved scope, not optional cuts):
- New save starts with agreed campsite, tools, seeds, cash, accessible water/trade/forage; owned boundary enforced.
- All four crops plant, water, mature, harvest and sell; pumpkin atomic footprint; tomato five full and three declining harvests; soil persists. Continuous moisture permits early watering; dry pauses, rewatering resumes and partially restores health, prolonged neglect limits recovery; good care profitable, poor break-even, severe floor; late penalty after grace; no offline changes.
- Companion discovery reproducible and saved; no penalty for ignoring discovery.
- Optional introduction can complete within target 2–3 minutes or skip at start/midway; equivalent total starter resources, no duplicate grants after reload; contextual guidance remains available.
- Direct trade and collection example settle correctly; no upfront purchase cash when proceeds suffice, no duplicate sale, no loss when full/canceled/reloaded; cart waits without deadline.
- Zero-money/no-seed recovery works with renewable forage and emergency fallback; protected tools; no forced waiting due to exhausted forage.
- Purchase independent upgrades, land, well, cabin in different orders; reject higher equipment tiers before their prerequisite and allow them after it; persist acquired IDs; validate effect, placement and persistence. Well refills; adjacent land usable, alternative expansion directions available and parcel prices configurable; cabin replaces tent without losing chest. No negative wallet or double charge.
- Save/reload with dry soil, lasting damage, mature crop, tomato regrowth, cart pending/loaded, after purchases and discovery; persistent clock, position, inventory variants, soil/crop timers, cash, property, structures, forage, journal, settings and cart. Corrupt/incompatible saves fail clearly rather than overwrite silently.
- Test full inventory, repeated actions, invalid placement, insufficient water/cash, mixed quality stacks, cart cancellation, transaction reload, emergency seed anti-stockpile, and no movement/time restrictions.
- Guided and unguided playtest (complete/skip introduction) from fresh save for 60 minutes; extended 1–2h session. Record time to first action/plant/harvest/sale/investment, watering/harvest workload, idle time, travel, cash and crop area at 15/30/60 min, selected investment and next personal goal. Targets in §2 are tuning goals, not deadlines. Compare radish-only and mixed-crop strategies using actual time, travel, water and working capital; ensure short crops are not an overwhelmingly dominant strategy even before dynamic markets. Tune first-playable prices/workload if necessary. No simulated soil nutrient depletion or market saturation yet. If first hour too repetitive, adjust work durations, prices or layout; do not remove approved mechanics without discussion.
- Human acceptance: satisfying action feedback, comprehensible prompts, relaxing pacing, visible progress, and player wants to continue. Codex must report tested vs untested areas; build/test evidence and known bugs required before closing implementation issues.

## 11. Handoff and sequencing

Use #1–#5 for Batch 01, #6 as Batch 02 integration epic and linked smaller implementation tasks. Implement vertical playable increments: 02A campsite/grid, 02B full crop lifecycle, 02C trade/recovery, 02D merchant cart, 02E investments/construction, 02F discovery/guidance/polish, 02G integration playtest. Dependencies can be parallelized only when foundations are stable. Do not start later profession batches before the first playable gate unless explicitly authorized. Original design and refinement pass complete (45/45); balancing remains iterative. Future regions, dynamic settlements, advanced land valuation and open-ended achievements are documented in game-design.md, not required for this gate. See [roadmap.md](roadmap.md) and [handover.md](handover.md).