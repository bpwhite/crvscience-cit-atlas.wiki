# Cit-Atlas — Architecture, Modules & Validation

**Version**: `1.8.0`  
**Repository**: `crvscience-cit-atlas`

## Source Modules (`src/`)
- `src/analytics.rs`
- `src/bio_entity_bridges.rs`
- `src/citation_dynamics.rs`
- `src/collaboration_audit.rs`
- `src/community_detection.rs`
- `src/corpus.rs`
- `src/crawler.rs`
- `src/downloader.rs`
- `src/export.rs`
- `src/field_audit.rs`
- `src/graph_viewer.rs`
- `src/gui.rs`
- `src/integrity_bridges.rs`
- `src/interdisciplinarity.rs`
- `src/knowledge_backbone.rs`
- `src/lib.rs`
- `src/main.rs`
- `src/models.rs`
- `src/rate_limiter.rs`
- `src/research_fronts.rs`
- `src/search_providers.rs`
- `src/storage.rs`
- `src/wgpu_graph.rs`

## Test Suites (`tests/`)
- `tests/headless_validation.rs`

## Preprints & Documentation
- Preprint PDF: `Preprints/cit-atlas-bibliometric-graph-engine.pdf`
- Preprint PDF: `Preprints/crv-science-public-apps-network.pdf`
- Doc: `docs/SCIENTIFIC_METHODS.md`
- Doc: `docs/USER_GUIDE.md`

## Standard Build & Test
```bash
cargo test --release
```
