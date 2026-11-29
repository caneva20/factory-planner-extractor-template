# Factory Planner extractor template

Starting point for an extractor: a game mod or tool that reads a game's data and
writes a source folder that [Factory Planner](https://github.com/caneva20/factory-planner)
loads without setup.

The format is a file contract, so an extractor can use any language or runtime.
This repository holds no code. The contract lives in the Factory Planner repository:

- [Extractor contract](https://github.com/caneva20/factory-planner/blob/master/docs/extractors.md): drop folder, layout, export rules
- [Source index](https://github.com/caneva20/factory-planner/blob/master/docs/sources.md): `index.json`
- [Game definition](https://github.com/caneva20/factory-planner/blob/master/docs/game-definitions.md): items, machines, recipes, icons
- [JSON Schemas](https://github.com/caneva20/factory-planner/tree/master/docs/schemas)

## Contents

- `example/example-extractor/`: a minimal valid output. Copy it into the drop folder to see it in Sources.
- `skills/create-extractor/`: AI skill for building a new extractor from this template.
- `skills/map-game-data/`: AI skill for mapping a game's data to the definition format.

## Start a new extractor

1. Use this repository as a template and name the copy `factory-planner-extractor-<game>`.
2. Prefer a game mod where the game supports one. Otherwise write a tool.
3. Pick a source ID unlikely to clash, such as the repository name.
4. Write output shaped like `example/example-extractor/`.
5. Run the export, then press Reload in Factory Planner's Sources page.

## Output rules

- Write to `<settings directory>/local-sources/<source-id>/`. On Linux that is `~/.config/FactoryPlanner/local-sources/`, on Windows `%APPDATA%\FactoryPlanner\local-sources\`.
- Keep one folder and one `index.json` per extractor, at a stable path.
- Include icons whenever you can read them.
- Replace only the exported version and variant in `index.json`. Keep other entries.
- Raise `revision` only when the definition's SHA-256 changes.
- Write each file to a temporary name, then rename it. Write `index.json` last.

Check the output against the schemas before release. The [extractor contract](https://github.com/caneva20/factory-planner/blob/master/docs/extractors.md) has the full rules.
