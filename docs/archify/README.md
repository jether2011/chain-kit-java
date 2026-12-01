# Archify diagram handoff

**Status:** Prepared source; **not generated or validated by the Archify CLI** in this change. No Achify/Archify executable or installed integration was available in the authoring environment.

Archify is an agent skill that creates interactive offline HTML diagram artifacts from typed JSON. The maintained design sources are the [Mermaid diagrams](../diagrams/README.md). This folder includes a standalone **Archify-oriented candidate specification** for the architecture view; verify it against the installed skill schema before rendering.

## Workflow for contributors
1. Install and inspect the official [Archify skill](https://archify.si/start) locally.
2. Read [architecture-candidate.json](architecture-candidate.json) alongside [architecture.mmd](../diagrams/architecture.mmd).
3. Translate or adjust the JSON to the **exact installed Archify schema** (do not assume this candidate is CLI-ready).
4. Run the skill's documented validation/render operation.
5. Review labels, edges, trust boundaries and accessibility.
6. Commit the validated JSON and generated interactive HTML under `docs/archify/generated/` in a separate PR.

Do not claim an HTML is Archify-generated until the command and validation pass. The Mermaid sources already render as Markdown diagrams in GitHub.