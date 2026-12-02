---
name: plottwist-economy-balancing
description: Evaluate crop prices, quality revenue, first-hour progression, purchases, trade and economic recovery.
---

# plottwist-economy-balancing

1. Read first-playable and economy-simulation docs; use approved baseline rather than historical examples. Record assumptions, units, seed basis, occupied tiles, growth time, yields, care, travel and transaction costs.
2. Use integer minor units and specified rounding for quality floors. Check complete crop lifecycle, including recurring yield allocation and voluntary discard exclusions; do not stack penalties beyond the approved floor.
3. Compare liquidity, profit per tile/hour, labor, capital tied up and payback; model both active and relaxed paths. Distinguish theoretical throughput from actual playtest time.
4. Check starting resources, alternative investments and the renewable forage/emergency seed zero-capital recovery path. Avoid mandatory debt or artificial waiting.
5. Validate trades/orders atomically and preserve upgrade prerequisites. Propose changes with evidence, explain tradeoffs and get design approval before changing baseline values; keep old and new scenarios reproducible.
