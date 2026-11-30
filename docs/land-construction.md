# Land expansion and construction — confirmed design framework v0.1

Status: 10/10 recommendations accepted together. Extends earlier land, homestead and profession decisions. First-playable v1.6 unchanged. Exact prices, dimensions, technical terrain capabilities, construction recipes and implementation sequencing remain open.

## 1. Land ownership and expansion
Begin with the small starter plot and prioritize player-directed adjoining purchases forming coherent contiguous properties. Offer parcels of differing sizes and characteristics, allowing agricultural, forestry, quarry, waterfront and mixed-use development. Later support additional remote properties and specialized estates; this confirms the long-term direction previously left open, not an immediate feature. Preserve existing land and structures when expanding. Starter region is handcrafted; additional authored/generated regions follow the established world direction. Exact remote-property access, ownership limits, travel and transfer rules require design.

## 2. Property valuation
Base price on parcel size, location/access, terrain, natural resources and existing infrastructure, with modest progression-related scaling. Inspect meaningful property characteristics and quoted price before purchase. Avoid requiring unrelated properties or professions. Existing first-playable stable parcel IDs, adjacency and fixed agreed prices remain authoritative; later pricing must be transparent and balanced. Exact valuation formula, resale and scaling open.

## 3. Terrain modification
Progress from clearing vegetation and rocks to flattening land, then optional slopes and ponds with appropriate earthmoving tools/machinery. Changes should support functional and decorative development. Preserve the relevance of natural parcel characteristics and existing resource rights; do not assume arbitrary excavation or creation of mineable resources through landscaping. Terrain editing is subject to technical feasibility, performance, collision/navigation and persistence evaluation. Exact tools, limits, material accounting and water implementation open.

## 4. Building placement
Use grid snapping for functional buildings and optional free placement for decoration, with previews, rotation and collision validation. Continue the existing first-playable grid and placement rules. Validate ownership, footprint, terrain suitability, access and clearance as appropriate to the building type; show why placement is invalid before committing. Preserve existing objects and investments. Exact snapping increments, tolerances and layout tools open.

## 5. Modular construction
Affordable prefabricated buildings initially; later extensions and optional modular foundations, walls, roofs, doors and windows. Prefabs and templates remain viable alternatives rather than obsolete starter items. Allow personal and commercial construction, customization and functional room/layout choices without requiring structural engineering simulation. Preserve contents through suitable upgrades. Exact module catalogue, structural validation, interiors, templates and roof handling require technical design.

## 6. Flexible construction costs
Purchase completed buildings, supply purchased or self-produced materials, self-build or commission construction in line with prior homestead decisions. Self-produced inputs can reduce cash expenditure, but still have opportunity cost. Reuse shared purchase/recipe/prerequisite systems where appropriate. Clear cost previews and validated transactions; no charges for invalid/unconfirmed placement. Avoid arbitrary profession gates and free material duplication. Exact cost equivalence, labor, delivery/build times, recipes and salvage values open.

## 7. Functional workshops and industrial buildings
Flexible workshop layouts with individually placed machines; practical building benefits such as shelter, storage, power/utilities, access and logistics rather than arbitrary global production buffs. Allow small workshops and larger industrial facilities. Reuse shared machine placement, input/output storage and energy/logistics frameworks; do not impose a universal building prerequisite on ordinary standalone equipment. Specific shelter and infrastructure requirements depend on machine and use. Exact footprints, interior/exterior machine support, access and operating requirements open.

## 8. Roads and transport infrastructure
Progress from dirt paths to gravel and paved roads, with bridges and loading areas when justified. Improved infrastructure supports transportation efficiency where relevant. Connect land and production sites using physical logistics rather than arbitrary global inventory access. Paths can also be decorative; advanced roads need not be mandatory for a small homestead. Exact vehicle/surface benefits, bridges, routing, road ownership, construction costs and navigation feasibility open.

## 9. Building upgrades and relocation
Prefer in-place upgrades; allow eligible relocation with placement previews and reasonable costs for substantial structures. Preserve contents, placed equipment and prior investment; do not silently delete, duplicate or strand resources when moving or upgrading. Existing basic decoration relocation remains free. Preserve first-playable tent-to-cabin replacement rules and chest. Later salvage/demolition follows prior design direction with exact rules open. Define safe handling of occupied storage, connected machines and active jobs before implementation. Exact costs, building eligibility, validation and relocation workflow open.

## 10. Large-scale development and settlement growth
Support multiple specialized properties and player-built estates, including agricultural, woodland, industrial, fishing and diversified businesses. Nearby settlements develop organically in response to trade, production and optional investment, in accordance with prior settlement decisions. No compulsory mayor/town-management role, irreversible profession lock or mandatory endgame. Existing properties/businesses remain useful when changing direction. Exact settlement thresholds, visual changes, supplier availability, regional access and multi-property management open.

## Delivery and dependencies
Keep first playable v1.6 and #21 authoritative for existing adjacent parcel purchase, well, cabin and basic decoration placement. #13 extends these systems rather than duplicating them. Proposed incremental implementation: strengthen parcel/placement foundation, add functional prefabs and extensions, then materials/custom construction and workshop infrastructure, then technically validated landscaping and transport, later remote estates and settlement growth. This sequence is a planning suggestion, not a confirmed new batch order. Coordinate with #14 physical logistics and #15 advanced progression; prepare focused implementation specs, balance and acceptance tests separately. Verify persistence, ownership, placement, transaction accounting, preserved contents and safe upgrades. No implementation evidence or new first-playable requirements. Continue grouped design synchronization.
