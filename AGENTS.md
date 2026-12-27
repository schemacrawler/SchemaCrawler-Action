# AGENTS.md — SchemaCrawler-Action

A Docker-based GitHub Action that runs the SchemaCrawler CLI inside a workflow. There are no Java sources or tests, and `pom.xml` holds only version metadata.

## Working Rules

- State assumptions. If the request is unclear or has several readings, ask. Say so if there is a simpler approach.
- Write the minimum code that solves the problem: no unrequested features, abstractions, configurability or handling of impossible cases.
- Change only what the request needs, in the existing style. Remove what your change orphans; mention other dead code without deleting it.
- Define how you will check success (usually a test), state a brief plan for multi-step work, and verify before finishing.

## Always

- In Markdown, keep each paragraph on a single line.

## More

- [How it works](.agents/docs/how-it-works.md): files, entrypoint, caller configuration
- [Releasing](.agents/docs/release.md): tags and version updates
