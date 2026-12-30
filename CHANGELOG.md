# Changelog

## Table of Contents

- [0.3.0 — 2026-12-30](#030--2026-12-30)
- [0.2.0 — 2026-12-29](#020--2026-12-29)
- [0.1.0 — 2026-11-27](#010--2026-11-27)

---

## [0.3.0] — 2026-12-30

- Documented the built-in Classification template (engine 0.8.0): `generate → specify → obtain → match`, which returns a verdict for every candidate category and never selects one
- Explained why the engine linearizes the CommonKADS candidate loop: one LLM call, and every candidate is evaluated
- Updated the template counts and lists in the README, architecture overview, and concepts guide from three to four
- Added the `apple-classification` example domain (knowledge-examples 3.1.1) to the worked-examples list

---

## [0.2.0] — 2026-12-29

- Documented declared roles (`inputRoles`, `dynamicInputRoles`, `outputRoles`) and the engine 0.7.0 behavior: dynamic inputs are resolved before a step and declared outputs are checked after it
- Added a "Declared data flow between steps" section to the concepts guide
- Corrected stale names: `InferenceProvider`, `IStorageBackend` and `ICatalog` replace `IInferenceProvider` and `IFileStore`; the data-flow example uses `derivedValues` and `normAssessments`
- `author` and `api-runtime` are no longer marked as planned

---

## [0.1.0] — 2026-11-27

- Cross-repo architecture overview: dependency graph, execution loop, data flow, and extension points
- Concepts guide: PSMs, knowledge models, supported ontology and inference formats (YAML, Markdown, Turtle, SBVR), incremental formalization, auditability, and provider independence
- Getting-started guides for the CLI runner, Docker REST API, and creating a new knowledge domain
- Contributing guide defining scope and style rules for this repo

[Full change log →](docs/specs/features/initial-version/07-changes.md)
