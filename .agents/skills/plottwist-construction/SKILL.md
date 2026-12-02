---
name: plottwist-construction
description: Implement placeable decorations, well, shelter, construction footprints, upgrades and later modular structures.
---

# plottwist-construction

1. Read first-playable and land-construction specs; implement only current batch scope. Establish stable local footprint, ground pivot, rotation, entrances and connection points before final model detail.
2. Preview and validate ownership, terrain suitability, collision, clearance, existing crops/objects, cost and legal destination; commit all placement/cost state atomically. Show reason for invalid placement.
3. Keep visual geometry and collision/interaction footprint consistent. Test sloped ground and foundation alignment without adding terrain editing or full modular construction early.
4. Preserve eligible decoration relocation rules and persistent instance identity. For later upgrades, retain contents and investments as required; never delete existing structures before a valid replacement commits.
5. If staged building animation is approved later, drive it from one persistent progress clock; final pose equals normally loaded structure, cleanup is safe, and cues fire once.
6. Verify rotation, obstruction, invalid placement, insufficient money, free eligible relocation, save/load, entrances and upgrade conflicts.
