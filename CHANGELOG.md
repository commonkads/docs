# Changelog

## Table of Contents

- [0.2.0 — 2026-12-29](#020--2026-12-29)
- [0.1.0 — 2026-11-27](#010--2026-11-27)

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
