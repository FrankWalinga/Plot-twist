# Economy lab — first-hour simulation v0.1

Status: exploratory design analysis against first-playable.md v1.3. Not an approved balance change or Unity playtest. Standalone HTML simulator delivered in ChatGPT; this repository note records reproducible assumptions and findings, not the HTML application itself.

## Defaults
60 active minutes; 50 starting coins, five gifted radish and three carrot seeds planted first; target 20 planted cells on 8×8 parcel, five cells reserved for tent/chest; 25-second one-way water/market travel; 10 percentage points/min moisture decay; water 60 seconds before dry; basic can 8 units, improved can 24 units for 250 coins; 30-coin reserve before upgrade; 40-coin sale batch target. Merchant collection when selling, 30-second arrival and assumed 8-second load/settlement. Direct purchases require trip. Growth, quality and seed/yield defaults from specification. Work durations from specification; one action at a time; half-second simulation ticks. Priority: mature harvest, watering, planting, trade. Reinvest available cash in seeds to fill target area. Mixed target footprint shares 40% radish/30% carrot/20% tomato/10% pumpkin, subject to affordability and packing. Tomato/pumpkin focus retain 20% radish target for cash flow. All strategies plant starter gifts before focus.

## Baseline results
| Strategy | End cash | Unsold produce | First upgrade | Harvest actions | Refills |
|---|---:|---:|---|---:|---:|
| Radish-focused | 689 | 110 | 19:38 | 193 | 9 |
| Mixed | 483 | 10 | 39:52 | 110 | 12 |
| Carrot-focused | 427 | 0 | 38:51 | 76 | 11 |
| Pumpkin-focused | 387 | 0 | 43:27 | 68 | 16 |
| Tomato-focused | 126 | 0 | Not reached | 82 | 13 |

First sale approximately 5:40 for all strategies. End cash + harvested stock excludes standing crops, unused seeds and equipment; not total net worth. Baseline radish cash+stock 799 vs mixed 493; 62% advantage in liquid/harvested assets, but 75% more harvest actions. Radish upgrade much earlier than target 45–60 minutes. Baseline mixed other/idle time ~41.1 minutes, not observed player boredom.

Sensitivity: 500-coin can delays mixed upgrade to 52:30, radish to 31:52; doubling work/travel multiplier gives mixed upgrade ~41:49 and radish ~21:13. Direct trade only significantly increases modeled work time (radish idle 8.4 min, mixed 14.7 min versus cart 42.7 and 41.1). Do not conclude final prices from this. Compare different play styles and test manual movement before changing specification.

## Limits and checks
No per-item inventory/cart packing limits, companion bonus, tutorial time, actual movement between tiles, other professions, soil nutrient depletion, market saturation, land expansion or autonomous human behavior. Free forage fallback simplified. No claim of realistic workload. Crop strategy is a deterministic heuristic, not an optimal policy. 40 engine scenario checks passed for nonnegative cash/stock, cash conservation and time budget; UI script initial output checked with mocked DOM. Real headless browser smoke test timed out in environment. User should open HTML in local browser.

## Proposed next experiments (not approved changes)
1. Compare 250/350/500 can cost and seed costs; test manual workload with 12–32 tiles and varied travel.
2. Consider reducing radish margin or increasing alternatives' value without removing short crop reward; evaluate radish-only vs diversified behavior over longer horizon including crop asset values.
3. Add full inventory and cart limits, field walking and configurable planting cadence; compare first sale against 10–15 minute target without artificial delay.
4. Keep market saturation/soil depletion as future design; do not rely on them to rescue first-playable balance.

Related implementation acceptance issue #23. No change to approved scope or price defaults.


## v0.2 — Crop rebalance experiment (proposed, not adopted)

Keep all v1.3 growth times, yields, starter gifts, 250-coin watering-can cost, and other model settings. Candidate tested against original and other price sets. Costs and sale prices per unit:

| Crop | Seed old → candidate | Healthy unit price old → candidate | Healthy net per occupied tile/hour candidate |
|---|---|---|---:|
| Radish | 5 → 7.5 | 10 → 11.8 | 51.6 |
| Carrot | 12 → 9 | 23 → 19 | 50 |
| Tomato | 40 → 24 | 4.5 → 3.9 | 48.88 |
| Pumpkin | 60 → 40 | 172 → 152 | 48 |

Radish remains cheapest, with modest theoretical reward for active work; capital requirement of longer crops falls. Tomato full lifecycle 26 fruit, 101.4 healthy sales, 77.4 net over 95 moist minutes. Alternative preset tested: radish seed 8, sale 12.5; other candidate prices unchanged. Candidate chosen for smaller worst observed radish advantage across the tested conditions, not claimed globally optimal.

| Strategy | Original 60-min cash+stock | Candidate cash+stock | Candidate first upgrade | Candidate 120-min cash+stock (rounded) |
|---|---:|---:|---|---:|
| Radish-focused | 799 | 590.3 | 19:41 | 1383 |
| Mixed | 493 | 472.4 | 35:31 | 1313 |
| Carrot-focused | 427 | 456 | 29:02 | 1366 |
| Tomato-focused | 126 | 253.8 | Not reached | 1160 |
| Pumpkin-focused | 387 | 328.8 | 43:03 | 1173 |

Radish advantage over mixed cash+stock: original → candidate at 60 min/20 cells 62% → 25%; 12 cells 45% → 6%; 32 cells 101% → 9%; 120 min/20 cells 30% → 5%; double work/travel 127% → 20%; direct trade 59% → 8%. Snapshot timing and spending affect these comparisons; not equivalent to total net worth or measured fun. Candidate tomato strategy still holds 414 coins of original seed cost in standing plants at minute 60 (not liquidation value, and some plants already harvested). Radish harvest actions 184 vs mixed 125 vs carrot 80; total simulated work time is not necessarily greater for radish because trade/refill patterns differ.

Remaining concerns: first sale 5:40 unchanged; first can still 19:41 for radish, 35:31 mixed, versus 45–60-minute target. Work/field movement and packing simplified. No companion bonuses, soil nutrient depletion, demand, cart capacity, tutorial or land expansion in model. Do not rely on future market/soil mechanics to fix initial balance. Next experiment: manual movement and task overhead, then upgrade price/pacing; compare alternatives after including crop inventory and standing assets. Keep candidate separate until user approval.

Verification: 60 baseline/candidate scenario checks passed (cash conservation, nonnegative cash and stock, time accounting). Updated standalone HTML v0.2 delivered separately with original/candidate/alternative/custom presets and side-by-side comparison. JavaScript syntax checked; Chromium content-render and preset-switch smoke test passed, no page errors (direct local file navigation blocked in test environment). No Unity implementation or official price change.


## v0.3 — Reward patience (approved provisional baseline)

User challenged the earlier assumption that faster crops should have greater net profit per tile: fast crops already provide liquidity and quick reinvestment, while slower crops require patience, prolonged care and tied-up capital. Test a modest increasing lifetime net profit per tile/hour by growth commitment. Candidate: seed/sale radish 7.5/11.6, carrot 9/19.5, tomato 24/4.4 per fruit, pumpkin 40/180. Healthy net per tile/hour 49.2, 52.5, 57.09, 60 respectively, with same growth and yields as v1.3. Tomato full lifecycle revenue 114.4, net 90.4. Pumpkin ~22% above radish. Equipment prices unchanged. User subsequently approved this price set as provisional baseline; first-playable.md v1.4 updates seed-basis/floor allocation, companion rounding, recovery and trade examples.

Existing deterministic simulator (20-cell target, cart, 250 can, same starter gifts and assumptions) produced cash+harvested stock rounded to whole coins:
| Strategy | 15 min | 30 min | 60 min | 120 min | 240 min |
|---|---:|---:|---:|---:|---:|
| Radish |111|82|476|1377|3018|
| Carrot |39|8|493|1459|3433|
| Mixed |4|196|393|1379|3482|
| Tomato |4|23|53|1343|3283|
| Pumpkin |5|42|434|1438|3743|

Runs for each horizon independently (trade policy changes near end of run); not samples of one continuous trajectory. Cash+stock excludes standing crops, seeds and equipment, so snapshots are not total wealth. At 60 min tomato focus holds 414 coins of original seed cost in standing plants, not liquidation value. 120-min sensitivity: radish vs mixed vs highest strategy: 12 cells 761/782/957 pumpkin; 32 cells 2275/2242/2357 carrot; doubled work/travel 1281/1232/1492 pumpkin; direct trade 1161/1193/1466 pumpkin. No guaranteed universal ranking. Watering workload per tile/hour is not inherently higher for longer crops in current spec, but each plant remains exposed to neglect longer, and cash is committed longer. Avoid overrewarding any single crop; retain later market/soil diversity design. Radish's early upgrade ~20 min, still too early versus 45–60-minute target; workload/pacing remains open. Used existing engine, no new simulator UI or Unity test.

Approval recorded: v0.3 supersedes v0.2 and earlier crop defaults. Simulation results remain exploratory; actual workload, packing, and upgrade pacing require playtest. Existing v0.2 HTML has not been updated in this approval step.


## v0.4 — Manual workload and investment pacing experiment (can price approved)

Uses approved crop balance v0.3 and first-playable v1.4. Standalone HTML v0.4 delivered in ChatGPT (not committed as source). Changes to model: Manhattan walking distance between tile targets at provisional 2.5 m/s, rounded to 0.5-second ticks; compact inventory capacity for 6×4 backpack, 8×4 chest and 8×4 cart, pumpkin 2×2/nonstacking, produce stacks of 50, seeds of 100, separate sale-value variants; chest transfers and cart shipments capped by compact packing; 3 seconds handling per product/quality group plus existing base trade action; 100%, 65%, 40% availability in repeating five-minute blocks, with started actions finishing. No forced end-of-horizon sale. Quality-dependent harvest packing rechecked at completion. Existing deterministic planning, one goal purchase, initial gifts and 20-tile target retained.

At 60 min, 100% availability, mixed garden, 250 can: cash+stock 374.8, sales 1465.7, first sale 348.5 seconds, first upgrade 2373 seconds, 106 harvest actions, 11 refills, 26 cart orders, 0 storage trips; work ~26.4 min, idle ~33.6. Rounded activity breakdown: field actions 3.1, walking 7.1, refills 9.5, trade 6.7 minutes. Idle is available time, not measured fun. Transportation dominates tool action time; preserve responsive durations rather than add artificial delays.

### Investment sensitivity
All results below use 120-min runs, 20-tile target, 25 sec one-way travel, cart, 30-coin reserve; minutes to first can, rounded to one decimal. Order: radish, carrot, mixed, tomato, pumpkin.

| Availability | Can cost | Radish | Carrot | Mixed | Tomato | Pumpkin |
|---|---:|---:|---:|---:|---:|---:|
|100%|250|20.8|30.0|39.5|59.5|42.7|
|100%|350|33.7|32.2|39.5|66.4|45.7|
|100%|450|40.9|43.3|51.9|67.5|49.2|
|100%|500|40.9|45.0|52.9|70.1|49.2|
|65%|250|26.0|33.2|43.4|62.3|42.8|
|65%|350|37.1|47.2|46.3|68.0|47.1|
|65%|450|43.2|47.2|52.2|73.2|55.3|
|65%|500|48.3|53.1|58.2|73.2|55.3|
|40%|250|32.1|42.1|51.2|71.2|45.9|
|40%|350|51.1|46.3|61.0|71.2|45.9|
|40%|450|60.2|62.1|66.2|77.3|60.9|
|40%|500|60.2|62.1|66.2|77.3|60.9|

Other first investment goals, mixed garden, 100/65/40% availability: existing 350-coin hoe 39.6/46.3/61.0 min; existing 600-coin well 58.8/62.7/66.2 min. 450 can with 65% availability, 12/20/32 target tiles: cart 58.3/52.2/62.0 min; direct 62.4/54.0/57.8 min.

**Recommendation for approval:** consider 450 coins for larger can, keep hoe 350, land 400, backpack 450, well 600, area watering 800, cabin 1500 for now. This is a relative investment choice, not a requirement that every first investment take 45–60 min. Higher can cost changes combined prerequisite cost to 1250 if adopted; revisit branch pacing in gameplay. First radish sale ~5:48 is earlier than the original 10–15-min target; don't artificially delay it. Consider treating first sale target as a flexible 5–15-min experience goal rather than changing growth duration. No official price or pacing changes made yet.

Checks: 60 combinations (12/20/48 tiles, 100/40% availability, direct/cart, 5 strategies, 120 min) passed cash conservation, nonnegative cash/stock, and time accounting. Standard runs did not hit storage transfer capacity; deliberately extreme 56-cell high-capital, shortened pumpkin growth, high trade threshold stress cases exercised storage/full harvest rejection (cart 5 storage transfers/5 blocked attempts, direct 6 blocked attempts). Chromium rendered initial UI, ran casual/450 scenario, switched original preset and reset with no page errors. Compact packing assumes ideal arrangement and does not model exact placement/fragmentation, obstacles, aiming, seed/chest handling UI, companion bonuses, tutorial, actual recovery seed, land expansion, multiple investments, or player behavior. Forage fallback simplified to 9 coins. Not Unity evidence. Price decisions remain provisional until user approval and actual playtests.

Approval recorded: user approved larger can price 450 coins, all other investment prices unchanged. First-playable.md v1.5 is authoritative; cumulative watering upgrade investment 1,250. Historical experiment settings and outcomes above are retained. The proposed first-sale target adjustment was not separately approved and is not adopted here. No new simulation or Unity test performed in this approval step; simulator v0.4 offers the 450-coin scenario.


## v0.5 — Six-hour multi-investment progression experiment

Uses approved v1.5 prices and v0.3 crops. Standalone HTML v0.5 provided in ChatGPT, not committed as source. Four deterministic strict-order paths purchase the same basket (can 450, hoe 350, well 600, area tool 800, backpack 450, cabin 1500, two land parcels 400 each; total 4950). Paths: efficiency can/well/area/land/hoe/backpack/cabin/land; production land/can/well/hoe/area/backpack/cabin/land; homestead cabin/can/hoe/well/land/backpack/area/land; balanced can/land/hoe/well/cabin/area/backpack/land. This is a comparison, not a required progression order.

Defaults: 360 active minutes, mixed crops, 50 coins and starter gifts, 20 target planted tiles, 65% availability, 25 sec external one-way trip, 2.5 m/s, 30-coin reserve, cart. Each adjacent 8×8 parcel adds 24 target planting cells, not 64 automatically cultivated. Rectangular 8-wide grid extended in one direction; two land purchases maximum in experiment only. A 3×3 future cabin site reserved from start (in addition to tent/chest), cabin frees four tent cells; 2×2 well on clear starter cells. Placement during trade, no separate building action. Well travel approximated from current tile, area watering up to three adjacent thirsty single-tile crops in line, upgraded backpack 6×6. No upkeep. One next-goal purchase per trade; spend remaining money on seeds, no dedicated goal-saving budget. Walking, compact packing and activity approximations retained. Changes to layout/target mean v0.4 runs not directly comparable.

| Path | First purchase min | First land min | Cabin min | Complete min | End cash+stock | Work min | Refills |
|---|---:|---:|---:|---:|---:|---:|---:|
| Efficiency |58|173|257|272|3139.5|161.5|61|
| Production |53|53|213|227|4848.8|193.75|81|
| Homestead |127|258|127|322|1110|162.42|69|
| Balanced |58|77|173|237|4575.3|189.45|70|

All four completed 8 purchases at 65% availability. Cash+stock excludes standing crops, seed inventory and property/equipment value; not profit or total wealth. At 40% availability, efficiency/production/balanced complete at 322/295/285 min, homestead completes 6/8 by 360 min; cabins at 296/275/150/230 min respectively. At 100%, all complete at 254/197/291/216 min, cabins at 242/189/123/156 min. Work time includes scheduled actions and movement, not observed enjoyment. End balances vary substantially with workload and purchase order. Actual planted cells lower than targets due to crop turnover, affordability, packing and activity constraints.

Findings: balanced path hits first investment ~58 min and cabin ~173 min. Production path has more liquid assets but ~32 more work minutes than efficiency path. Homestead path purchases cabin earliest but delays productive investments. At six hours most modeled initial investments exhausted; do not extend first-playable scope or raise prices simply to prolong it. Test longer-term pacing after Unity implementation and expand later content batches. No price changes proposed. 12 six-hour scenarios (4 paths × 3 availability settings) passed time accounting, cash conservation, nonnegative cash/stock and area-tool prerequisite checks. Chromium UI smoke test passed initial comparison, path switching and 60-minute rerun with no page errors. No exact geometry, inventory fragmentation, full construction, companion bonus, tutorial, market/soil simulation or human playtest. New layout/placement and fixed-order savings behavior are exploratory defaults.
