---
name: plottwist-game-ui
description: Design and implement first-person interaction prompts, hotbar, inventory, trade, discovery journal and settings UI.
---

# plottwist-game-ui

1. Read the approved interaction/control and inventory specifications. Use the existing Unity UI technology; separate view from authoritative gameplay state.
2. Prioritize readable target prompts, selected tool, quantities, ownership/placement feedback and actionable failure reasons. Keep overlays legible over bright meadow, dark water and busy scenery at day/night; do not impose glass effects.
3. Support keyboard/mouse focus, inventory rotation/transfers, predictable Escape/back behavior and accessible labels. Modal UI captures input; no tool actions through menus. Respect specified pause/clock behavior.
4. Show current/next upgrade, prerequisites, price and effect clearly. Display real inventory and currency from committed transactions; no optimistic duplicated ownership.
5. Test resolution scaling, long labels, full inventories, invalid actions, repeated open/close, focus, sensitivity/FOV settings and no accidental world actions.
