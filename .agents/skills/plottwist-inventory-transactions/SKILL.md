---
name: plottwist-inventory-transactions
description: Implement spatial inventory, tool belt, hotbar, pickup, storage, trade or item transfer rules.
---

# plottwist-inventory-transactions

1. Use one item-definition registry and stable item IDs; separate item facts from owned instances, stack quantity, footprint, rotation and quality/price variants. The hotbar references items rather than duplicating them.
2. For pickup, move, rotate, split, merge, equip, consume and trade: validate ownership and all destinations, compute complete next state, commit once or reject unchanged. Include currency and order stock in the same logical transaction where relevant.
3. Respect approved backpack/chest/tool-belt rules and distinct quality variants. UI previews and tooltips reflect validated state; provide failure reasons and keyboard-friendly controls. Do not lose items when a destination is full.
4. Save only after valid commit; prevent repeat dispatch or duplicate pickups. Test occupied cells, invalid rotation, full inventory, stack limits, swaps, drag cancellation, transfers, trade failures, repeated input and save/load.
5. Assert conservation of item quantities and identity except explicit creation/consumption; verify currency conservation across trade.
