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
