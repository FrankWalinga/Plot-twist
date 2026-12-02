---
name: plottwist-farming-simulation
description: Implement crop lifecycle, continuous soil moisture, multi-tile planting, companion discovery and harvest quality.
---

# plottwist-farming-simulation

1. Use docs/first-playable.md as the sole current implementation baseline; do not copy old stage-watering or economy values. Keep crop definitions tunable, separate plant state from per-tile soil.
2. Validate whole footprint, ownership, soil, seed and capacity before actions; one pumpkin ID spans all cells. Watering consumes only required units and rejects atomically when insufficient.
3. Drive growth, moisture, health, lasting damage, maturity and age from active simulation time. Respect exact grace, recovery, rounding and recurrence rules in spec; no offline penalties or crop death from neglect.
4. Compute companion eligibility using the specified unique neighbor IDs and qualifying growth time; persist discovery and prevent repeated rewards.
5. Test all four crops, dry/pause/resume boundaries, multi-tile watering, recurring yields, late harvest, health recovery, save/load and full lifecycle revenue floors. Verify visible soil and crop state. Report proposed tuning separately from approved mechanics.
