# Homestead development — design framework

Status: decisions 1–6 and 8–10 confirmed; decision 7 provisionally accepted; first-playable scope addition B confirmed. See first-playable.md v1.6 for actionable scope. Remaining catalogue, prices and technical details provisional.

## Confirmed homestead decision 1 — Hybrid personal development, emphasizing decoration and functionality

The player's home and surrounding homestead are a central part of Plot Twist, particularly early in progression. Develop personal and productive goals in parallel, not as a mandatory sequence. Support visual customization and practical improvements (e.g. storage, crafting and small production opportunities) with optional progression benefits. House upgrades must not gate unrelated professions. Players can prioritize a comfortable, personalized home instead of commercial expansion. Preserve the relaxed, player-directed progression philosophy.

## Proposed areas for review

- Affordable early improvements to the tent/campsite and property, then cabin/farmhouse personalization.
- Furniture, paths, fences, gardens, storage, cooking, sheds, workshops and extensions.
- Chicken coop as a potential early livestock introduction: feed from crops or merchants, eggs for sale/cooking and manure for compost. Propose care-dependent production with no death/permanent loss from missed care; exact livestock mechanics and scope not confirmed.
- Connect personal improvements to future woodworking, smithing, cooking and farming production chains, with purchased alternatives.
- Existing approved first-playable cabin and well remain; basic decorations now added by the final scope decision below.

Open questions: timing of customization, construction/placement UX, functional benefits, livestock care, content scope, pricing and production connections. Discuss decisions individually and save to GitHub in grouped batches after review.


## Confirmed homestead decision 2 — Hybrid customization emphasizing immediate personalization

Affordable decoration and personal improvements are available from the campsite stage, without requiring the cabin. Shelter and property development expand the available customization options progressively. Early small purchases should give visible personal milestones within roughly 10–30 active minutes, without replacing the existing major investment targets. Illustrative candidates and provisional costs (coins): flower seeds 5–15, path section 5, fence section 10, campfire 25, planter 30, bench 40, lantern 50, picnic table 75. Later candidates include cabin furniture, sheds, coops, kitchens, workshops, house extensions and landscaping. These are examples for balancing, not a finalized catalogue or approved prices. No requirement to buy decorations, no unrelated profession gates. Explicitly decide additional first-playable scope later; v1.5 remains authoritative.


## Confirmed homestead decision 3 — Hybrid housing progression emphasizing extensions

Start with a simple prefabricated shelter, progress to a permanent cabin, then support optional room additions and extensions alongside larger prefabs and eventual full architectural customization. Players may retain and improve a small home indefinitely; no mandatory replacement or house-based gate to unrelated professions. Preserve furniture, storage contents and personal belongings during upgrades or extensions; validate placement and safe relocation before committing changes. Potential extensions include kitchens, pantries, workshops, studies, porches, cellars and conservatories, with decorative and practical functions. Exact building layouts, costs, indoor placement, relocation and construction systems remain proposals. The first-playable cabin retains its existing approved scope until any expansion is explicitly approved.


## Confirmed homestead decision 4 — Hybrid furniture emphasizing decoration and practical functionality

Support decorative furnishings, functional furniture and limited contextual benefits tied to an item's purpose. Storage cabinets provide inventory capacity, lights provide illumination, workbenches support crafting, stoves support cooking and bookshelves may provide convenient access to discoveries. Purely decorative furnishings remain legitimate purchases. Avoid a universal comfort score, stacking unrelated productivity bonuses or requiring players to decorate for economic optimization. Rest remains optional; no mandatory sleep, survival needs or house-based profession gates. Proposed furniture catalogue, contextual effects, costs, placement and crafting recipes remain open. No first-playable scope change.


## Confirmed homestead decision 5 — Hybrid placement and relocation

Functional buildings, production infrastructure and farm cells use grid-based placement and rotation. Furniture and decorations allow flexible placement with optional snapping; connected fences, paths and walls may snap automatically. Landscaping supports natural arrangements subject to terrain, ownership and collision validation. Provide a clear placement preview and reasons for rejection. Ordinary furniture and decorations can be rearranged freely without repurchasing or loss; large structures and connected infrastructure may have relocation costs later. Demolition requires confirmation and may recover materials. Preserve stored contents and connected assets through valid relocation or require safe unloading/disconnection. Exact grids, placement controls, relocation costs, landscaping and salvage remain provisional. No change to first-playable scope.


## Confirmed homestead decision 6 — Progressive, simplified productive livestock

Begin with accessible small-scale animal keeping and allow optional expansion to commercial production and automation. Prioritize enjoyable care and useful outputs over biological realism. In particular, cows do not need to become pregnant or give birth before producing milk; eligible adult dairy animals produce when adequately cared for, without mandatory reproductive cycles. Breeding, if introduced, is optional and never a prerequisite for ordinary production. Feeding, water, suitable shelter and simple well-being may influence output; missed care reduces or pauses production, with no death or permanent loss from neglect and no offline care obligations. Players may keep a small flock or herd indefinitely. Chickens are the proposed introductory livestock; bees, sheep, cows and ducks are potential later content. Eggs, manure, honey, wax, wool and milk are illustrative outputs for sale, processing or use in other professions. Automated feeding, watering and collection may support expansion. Exact species, care rates, capacities, costs, maturity rules, breeding depth and release batches remain open. No first-playable scope change.


## Homestead decision 7 — Provisionally accepted: Progressive shared animal care

Use shared manually refillable feeders and water facilities as the initial care model, with larger capacities and later connected supply and automated distribution/collection. Individual petting and interaction are optional, not compulsory for ordinary production. Purchased feed offers a convenient alternative to self-produced feed; appropriate homegrown crops, pasture, vegetable surplus and processed feed are potential sources, subject to species suitability and balance. Scale care by facilities and actual consumption rather than repeated interactions with every animal. Preserve relaxed care, no offline obligations, no mandatory reproductive cycles and no death from neglect. User accepts this direction for now; revisit through playtesting. Exact consumption, capacities, feed types, productivity effects, collection and automation remain open. No first-playable scope change.


## Confirmed homestead decision 8 — Hybrid cooking emphasizing economic production and optional character benefits

Cooking supports personal enjoyment, profitable conversion of ingredients into food products, and optional temporary contextual character benefits. Begin with simple cooking facilities and progress optionally through home kitchens, artisan processing and commercial food production. Home cooking remains viable at small scale. No hunger, thirst, mandatory eating, survival penalties or required food-buff routine; normal baseline gameplay remains enjoyable and economically viable without meals. Benefits should be modest, transparent and bounded, with specific effects, durations and stacking rules to be designed and tested. Food production should account for ingredient opportunity costs, processing time and infrastructure; purchased ingredients allow specialization without requiring all source professions. Proposed recipes include soups, bread, cheese, butter, pasta, preserves and prepared meals. Exact recipes, prices, cooking times, bonuses, processing interfaces and release timing remain open. No first-playable scope change.


## Confirmed homestead decision 9 — Hybrid landscaping emphasizing extensive visual customization

Allow players to devote owned land to gardens, flowers, trees, hedges, paths, recreation spaces and other landscaping without requiring income generation. Selected features may have intuitive optional benefits, such as flowers supporting pollinators, productive orchards, or suitable ponds supporting aquatic activities; decorative choices remain legitimate without bonuses and no mandatory biodiversity score is introduced. Use the confirmed hybrid placement approach. Ponds, bridges, pergolas, meadows, fountains and limited terrain editing (e.g. flattening building sites or forming ponds) are potential later features, not a finalized catalogue. Terrain editing in particular requires technical evaluation, including ownership boundaries, navigation, persistence and existing infrastructure. Exact benefits, construction rules, costs, feature list and implementation timing remain open. No first-playable scope change.


## Confirmed homestead decision 10 — Hybrid construction and furnishing acquisition

Purchase finished buildings and furnishings, self-construct with purchased or personally produced materials, or commission local specialists. Provide alternative routes without requiring woodworking, mining or smithing personally. Early construction remains simple; later prefabs, extensions and modular buildings support the confirmed housing and placement framework. Prices, recipes, service fees and lead times remain open. No change to existing cabin price.

## Final scope decision — B (approved)

Basic campsite personalization is required in Batch 02E: an affordable merchant catalogue of purely decorative placeable objects available before the cabin, with simple preview, rotation, ownership and collision validation, free relocation and persistence. Suggested minimal catalogue and provisional prices: path section 5 coins, fence section 10, flower planter 30, wooden bench 40. Reuse the simple placement system; no full modular construction, automatic fence/path connections, indoor furnishing system, flower-growth simulation or terrain editing required. Purchases charge only on valid confirmation; moving an owned decoration is free, preserves its identity and does not duplicate it. Preserve decorations during valid cabin replacement; reject overlapping placement or let the player move the affected objects first. No decorative bonuses, mandatory purchases, or changes to existing equipment/crop prices. Target optional first personal purchase within 10–30 active minutes; major investment timing remains a separate tuning goal. Test cashflow including optional decoration spending. Catalogue and prices are provisional implementation defaults, not separately approved values.

Chickens and basic cooking are priorities for early follow-up design, after the first-playable gate. Livestock, feeding and watering systems, egg production, recipes, food effects, full furniture functionality, housing extensions, landscaping, terrain editing and crafting/commissioning are not first-playable requirements. Schedule later increments after dependency review; do not silently reorder existing profession batches.

Review complete: nine confirmed homestead directions, one provisional animal-care direction, and one explicit first-playable scope decision.
