---
name: plottwist-save-persistence
description: Implement or change persistent world state, save versions, migrations and active simulation time.
---

# plottwist-save-persistence

1. Inventory authoritative persistent state and stable IDs: owned parcels, items and variants, tools, clock, crops/moisture, orders, discoveries and placed objects as applicable to the current batch.
2. Use a versioned save schema separated from Unity scene references. Preserve existing saves; define deterministic migrations and explicit handling for missing definitions/corruption. Never silently reset or overwrite an unreadable save.
3. Snapshot only valid committed state. Write to a temporary file then replace safely using supported platform APIs; preserve recovery data and handle interrupted writes. No offline growth/neglect; pause and modal behavior follow the governing spec.
4. Restore references and reconstruct visuals from authoritative data. Loading must not replay pickups, payments, construction or rewards.
5. Test round trips, interrupted writes, malformed data, migration, multiple loads, pause/exit, and mid-lifecycle crops/orders when implemented. Report backward compatibility and any manual recovery path.
