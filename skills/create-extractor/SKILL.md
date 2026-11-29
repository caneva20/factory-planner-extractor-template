---
name: create-extractor
description: Use when creating a new Factory Planner extractor, a game mod or tool that writes source folders, from this template.
---

# Create an extractor

Read the extractor contract first: https://github.com/caneva20/factory-planner/blob/master/docs/extractors.md

1. Find out whether the game supports mods. Prefer a mod: it reads the game as loaded, including other mods. Fall back to a standalone tool that reads game files.
2. Choose a source ID unlikely to clash, such as the repository name. Name the repository `factory-planner-extractor-<game>`.
3. Decide the output folder. Use the drop folder (`~/.config/FactoryPlanner/local-sources/` on Linux, `%APPDATA%\FactoryPlanner\local-sources\` on Windows). If the game's mod API or a Proton prefix blocks that path, write to a game-specific folder and ask for it to be listed under `integrations` in the Factory Planner repository's `default-source/index.json`.
4. Use the `map-game-data` skill to turn the game's data into a definition.
5. Write the export in this order, using a temporary file plus rename for each file:
   1. Definition and icons for the exported game, version, and variant.
   2. `index.json` last. Read the existing one, replace only this entry, keep the others, and raise `revision` only when the definition's SHA-256 changed.
6. Compare the output with `example/example-extractor/`.
7. Validate `index.json` and the definition against the schemas in `docs/schemas/` of the Factory Planner repository.
8. Run the export, press Reload in Sources, and confirm the source appears with a loaded timestamp.

Never change the folder or `index.json` path between exports. Factories record it.
