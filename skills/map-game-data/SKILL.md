---
name: map-game-data
description: Use when mapping a game's items, machines, and recipes to a Factory Planner game definition.
---

# Map game data to a definition

Contract: https://github.com/caneva20/factory-planner/blob/master/docs/game-definitions.md

1. Identify the game's own data: item, machine, and recipe records, and where the game's runtime or files expose them.
2. Map each record:
   - Items: `id`, `name`, optional `icon`.
   - Machines: `id`, `name`, `speed`.
   - Recipes: `id`, `name`, `machineIds`, `duration`, `inputs`, `outputs` with `itemId` and `amount`.
3. Take names from the game's localization, not internal keys, where available.
4. Set `rateUnit` to the unit the game's rates use (`second`, `minute`, or `hour`) and keep `duration` in the same time base as the game.
5. Make IDs stable across game updates. Derive them from the game's internal identifiers, lowercase and slug-safe. Never renumber.
6. Skip records that cannot produce output, such as recipes with no outputs. Note each skip in the export log.
7. Export icons as SVG or PNG of at most 64 KiB, referenced by relative path from the definition file. Skip an icon you cannot read and leave `icon` unset.
8. Set `game.id`, `game.version`, and `game.variant`. Use one variant per mod set or ruleset. IDs are lowercase slugs.
9. Write one definition per game, version, and variant. Compare the result with `example/example-extractor/sample/1-0/vanilla.json`.

Record data gaps in the repository README so users know what is missing.
