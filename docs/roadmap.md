# Roadmap and initial backlog

Batch ordering is provisional; each batch should end with a playable, tested increment. GitHub Issues tracks tasks; do not treat future ideas as current implementation requirements.

| Batch | Scope | Acceptance goal |
|---|---|---|
| 01 | Unity setup, movement/camera, interaction, inventory, saving | Test scene with interaction and persistent inventory |
| 02 | Farming, growth, watering, harvesting, selling | Plant to harvest to sale loop |
| 03 | Groves, forestry, woodworking | Plant or gather trees, harvest outputs, process logs into planks |
| 04 | Mining, smelting, smithing | Ore to metal to equipment loop |
| 05 | Unified purchasing and upgrades | Buy/craft upgrades that measurably improve actions |
| 06 | Fishing and fish processing | Catch, sell and process fish |
| 07 | Agricultural and other processing | Shared recipes, inputs, outputs and processing upgrades |
| 08 | Land expansion and construction | Unlock land and place functional structures |
| 09 | Machinery, automation, logistics | In-game automated production with clear inputs/outputs |
| 10 | Advanced progression and content | Specialization, balance, additional content and polish |

## Dependencies
Foundation precedes all professions. Farming and basic economy precede expanded production. Shared recipes and inventory support woodworking, smithing and fishing. Upgrades can be introduced early in each batch and unified in batch 05. Automation builds on functional manual loops.

## Issue conventions
Use batch prefixes until milestones are configured. Each implementation issue describes goal, acceptance criteria, dependencies and unresolved design decisions. Split epics into small tasks when the batch approaches. Keep proposals separate from confirmed requirements. Check existing issues before creating duplicates.
