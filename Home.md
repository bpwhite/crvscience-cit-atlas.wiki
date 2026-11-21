# Cit-Atlas (`crvscience-cit-atlas` v1.8.0)

> Native Rust Citations Analytics Workstation with wgpu WGSL 50,000+ Node Graph Renderer, Per-Domain Token-Bucket Rate Limiter & Crawl Audit Telemetry, Europe PMC/UniProt/PDB & DataCite Bridges, Retraction Watch Screening & 10-Table CSV Suite

## Quick Links & Mirrors
- **CRV Science Portal**: https://crvscience.com/apps
- **GitHub**: https://github.com/bpwhite/crvscience-cit-atlas
- **Codeberg Mirror**: https://codeberg.org/crvscience/crvscience-cit-atlas
- **GitLab Mirror**: https://gitlab.com/bpcwhite/crvscience-cit-atlas
- **SourceForge Mirror**: https://sourceforge.net/p/crv-science-apps/code/ci/crvscience-cit-atlas/tree/
- **SourceForge Releases (Files)**: https://sourceforge.net/projects/crv-science-apps/files/

## Clone Commands
```bash
# GitHub
git clone https://github.com/bpwhite/crvscience-cit-atlas.git

# Codeberg
git clone https://codeberg.org/crvscience/crvscience-cit-atlas.git

# GitLab
git clone https://gitlab.com/bpcwhite/crvscience-cit-atlas.git

# SourceForge
git clone https://git.code.sf.net/p/crv-science-apps/code -b crvscience-cit-atlas
```

## Documentation Overview

# CitAtlas (`cit-atlas` v1.8.0)

![Cit-Atlas Headless Workbench](validation/headless_screenshot.png)

Native safe-Rust (`#![forbid(unsafe_code)]`, 17 modules, 30 unit tests) desktop (`eframe`/`egui` + `wgpu` `24.0` WGSL compute/instanced renderer) and `clap` CLI scientometrics workstation.

## Core Capabilities
- **13-Provider Scholarly Search & Citation Graph Harvester (`src/search_providers.rs`, `src/crawler.rs`)**:
  - Live REST & citation graph harvesters for [OpenAIRE Graph v2/v3](https://graph.openaire.eu/docs/apis/graph-api/) + ScholExplorer v3 (`3.6B+` literature/dataset/software links), [INSPIRE-HEP](https://github.com/inspirehep/rest-api-doc) (`recid` & `refersto:recid:` citation expansion), and [NASA ADS](https://github.com/adsabs/adsabs-dev-api) (Solr `reference`/`citation` `bibcode` graphs + `link_gateway` OA PDFs), alongside [OpenAlex](https://github.com/ourresearch/openalex-docs/blob/main/api-guide-for-llms.md), [Semantic Scholar](https://api.semanticscholar.org/api-docs/), [Crossref](https://www.crossref.org/documentation/retrieve-metadata/rest-api/), [arXiv](https://info.arxiv.org/help/api/index.html), [DataCite](https://support.datacite.org/docs/api), [PubMed E-Utilities](https://www.ncbi.nlm.nih.gov/books/NBK25497/), [Europe PMC](https://europepmc.org/AnnotationsApi), [DBLP](https://dblp.org/faq/How+to+use+the+dblp+search+API), [bioRxiv/medRxiv](https://api.biorxiv.org/), and polite `robots.txt`-gated Google Scholar SERP crawling.
- **24-Domain Configurable Token-Bucket Rate Limiter & Crawl Telemetry Audit Log (`src/rate_limiter.rs`, Tab `9. Rate Limiter & Audit`)**:
  - Pre-calibrated per-domain token buckets (`refill_rps`, `burst_capacity`, `min_spacing_ms`, `jitter_ms`, pause/circuit-breaker switches) honoring [OpenAIRE Terms of Use](https://graph.openaire.eu/docs/apis/terms/) (`60 req/hr` keyless vs. `7,200 req/hr` with `OPENAIRE_API_TOKEN`), [INSPIRE-HEP](https://github.com/inspirehep/rest-api-doc) (`15 req / 5s` IP window + mandatory `5.5s` `429` cooldown), [NASA ADS](https://github.com/adsabs/adsabs-dev-api) (`5,000 req/day` + `X-RateLimit-*` header tracking), [Crossref `x-rate-limit-*`](https://www.crossref.org/documentation/retrieve-metadata/rest-api/access-and-authentication/), and [RFC 9110 `Retry-After`](https://www.rfc-editor.org/info/rfc9110/).
- **`wgpu` WGSL 50,000+ Node Network Graph Viewer, Bio/DataCite Bridges & 10-Table CSV Suite (`src/wgpu_graph.rs`, `src/bio_entity_bridges.rs`, `src/export.rs`)**:
  - Multi-pass WGSL compute force simulation, instanced multi-shape SDF rendering, Retraction Watch screening, UniProtKB/PDB structural bridges, GraphML 1.0 + Gephi GEXF 1.3 (`viz`), and 10 RFC 4180 CSV exports.

## Quick Start
```bash
cargo test --release
cargo run --release
cargo run --release -- search "quantum mutual information" --providers openaire,inspire,ads --export-csv-dir ./cit_atlas_csv
cargo run --release -- rate-limits --simulate-burst --export-policies-csv ./domain_rate_policies.csv --export-audit-csv ./crawl_telemetry_audit.csv
```

## Headless Validation

Run the offline headless validation suite exercising 24-domain concurrent token-bucket rate limiting, citation DAG Louvain/Infomap/PageRank/Disruption scientometrics, and multi-provider deduplication + BibTeX/GraphML/GEXF/CSV/SQLite roundtrips:

```bash
cargo test --test headless_validation -- --nocapture
```

Validation artifacts (`cit_atlas_validation_summary.json` and `citation_network_metrics.csv`) are documented in [`validation/README.md`](validation/README.md).

## Citation & CRV Science Apps Hub

- **CRV Science Apps Hub**: <https://crvscience.com/apps>
- **Preprint (`APP-PREPRINT-05`)**: [Cit-Atlas: Rate-Limited Multi-Provider Bibliometric Graph Harvesting, Louvain Community Detection, and Scientometric Analytics](https://crvscience.com/apps/preprints/cit-atlas-bibliometric-graph-engine)
- **Concept DOI**: [`10.5281/zenodo.24222380`](https://doi.org/10.5281/zenodo.24222380)

```bibtex
@article{white2026citatlas,
  author  = {Bryan P. White},
  title   = {Cit-Atlas: Mapping Citation Networks and Research Impact Across Scientific Papers},
  year    = {2026},
  journal = {CRV Science Apps Preprints},
  note    = {APP-PREPRINT-05, v1.8.0},
  doi     = {10.5281/zenodo.24222380},
  url     = {https://crvscience.com/apps/preprints/cit-atlas-bibliometric-graph-engine}
}
```

See [`CITATION.cff`](CITATION.cff) for machine-readable citation metadata.

## Citation (`CITATION.cff`)
```yaml
cff-version: 1.2.0
message: "If you use Cit-Atlas in your research, please cite the software and its CRV Science Apps preprint below."
title: "Cit-Atlas"
version: "1.8.0"
date-released: "2026-11-14"
doi: "10.5281/zenodo.24222380"
identifiers:
  - type: doi
    value: "10.5281/zenodo.24222380"
    description: "Zenodo Concept DOI for CRV Science Apps Preprint APP-PREPRINT-05"
license: "GPL-3.0-or-later"
repository-code: "https://github.com/bpwhite/crvscience-cit-atlas"
url: "https://crvscience.com/apps"
authors:
  - family-names: "White"
    given-names: "Bryan P."
    affiliation: "CRV Science Labs"
    orcid: "https://orcid.org/0000-0003-4191-3511"
keywords:
  - bibliometrics
  - scientometrics
  - citation-network
  - louvain-clustering
  - rate-limiting
  - open-science
  - rust
preferred-citation:
  type: article
  title: "Cit-Atlas: Mapping Citation Networks and Research Impact Across Scientific Papers"
  authors:
    - family-names: "White"
      given-names: "Bryan P."
      affiliation: "CRV Science Labs"
      orcid: "https://orcid.org/0000-0003-4191-3511"
  doi: "10.5281/zenodo.24222380"
  url: "https://crvscience.com/apps/preprints/cit-atlas-bibliometric-graph-engine"
  collection-title: "CRV Science Apps Preprints"
  year: 2026
  notes: "APP-PREPRINT-05"
references:
  - type: article
    title: "The CRV Science App Network: Twenty Open-Source Rust Programs for Science, Data, and Simulation"
    authors:
      - family-names: "White"
        given-names: "Bryan P."
        affiliation: "CRV Science Labs"
        orcid: "https://orcid.org/0000-0003-4191-3511"
    year: 2026
    journal: "CRV Science Apps Preprints"
    doi: "10.5281/zenodo.24222398"
    url: "https://crvscience.com/apps/preprints/crv-science-public-apps-network"
    notes: "Preprint ID: APP-PREPRINT-01 (CRV Science Open-Source Apps Network Overview)"
```
