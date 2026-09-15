# How It Works

This page explains, in plain language, what CoGen does between the moment you hand it an export file and the moment you browse the finished corpus. It is organized as a pipeline: each stage receives records, transforms them, and passes them on. Because every stage is recorded, you can always retrace what happened.

## The pipeline at a glance

```text
Export files (Scopus CSV, IEEE Xplore CSV, Web of Science BibTeX)
        |
        v
Parse each source
        |
        v
Deduplicate by DOI
        |
        v
Enrich with Crossref, OpenAlex, and ORCID (optional)
        |
        v
Validate (keep valid articles, record why others are discarded)
        |
        v
Normalize (canonical fields and forms)
        |
        v
SQLite corpus + companion PDF inventory
        |
        v
Local viewer (browse, inspect provenance, review)
```

## 1. Sources and parsing

Each workspace declares one or more **sources**. A source is one export file with a format (CSV or BibTeX), the search query that produced it, and the fields you asked the database for. CoGen reads every record in the file and keeps it as a **source record**, so the raw input is never lost, even if the record is later rejected.

## 2. Deduplication

The same article can appear in several databases. CoGen merges records that refer to the same work, primarily by **DOI**. The deduplicated set is what flows into the rest of the pipeline; the duplicates are counted and reported, and the source records remain inspectable.

## 3. Enrichment (optional)

If enrichment is enabled, CoGen asks public metadata providers for additional or more reliable information about each article:

- **Crossref** - authoritative DOI metadata such as title, authors, publisher, and cited references.
- **OpenAlex** - title, abstract, authors, publisher, references, and citation counts.
- **ORCID** - author identity, display names, affiliations, and author-level statistics.

Provider responses are stored as immutable artifacts, so the raw payload is preserved as evidence. The configuration controls which fields each provider may contribute and how strictly the results fill missing values (see [Configuration](Configuration)).

Enrichment requires network access to those providers. CoGen never contacts them while serving the viewer, only while running the pipeline.

## 4. Validation

Each article must satisfy the validation rules (for example, it needs a DOI, a title, and a year). Valid articles continue; discarded articles are recorded with the reasons they were rejected and remain visible in the viewer under the validation stage, so a rejection is never silent.

## 5. Normalization

Normalized articles are the analysis-ready records: fields are canonicalized, journals and author names are normalized, and each record is stored as an immutable **work revision**. This is the collection you browse and review in the viewer.

## 6. The corpus and the PDF inventory

The result is stored in two SQLite files that travel together as one bundle:

- **`corpus.metadata.db`** - the system of record: searches, revisions, plans, run attempts, source records, immutable work revisions, authors, references, artifacts, cache, metrics, and the append-only audit log.
- **`corpus.pdf.db`** - the PDF companion: one row per normalized DOI, initially marked **not available**, plus validated PDF bytes once you add them manually (see [Your Data](Your-Data)).

## 7. The viewer

The viewer is a local application that opens the metadata database read-only for browsing and records run-scoped review evidence in a separate bounded connection. It lets you:

- Browse articles, authors, references, and identity evidence.
- Inspect the audit trail, artifacts, cache decisions, and pipeline stages.
- Record reviews, notes, links, and PDF anchors with an immutable version history.

The viewer never changes pipeline evidence, never contacts providers, and never modifies the PDF companion.

## The command-line tools

All tools are built under `build/` and invoked through `make` targets or directly:

| Tool | What it does | Typical use |
|---|---|---|
| `build/analysis` | The pipeline, migrations, viewer, and recovery | `make run`, `make migrate`, `make serve`, `make recover` |
| `build/pdf-store` | Adds a validated PDF for one DOI | `./build/pdf-store add --db corpus.metadata.db --doi ... --file paper.pdf` |
| `build/prepare-osf` | Creates a sanitized copy of the corpus for sharing | `make prepare-to-osf` |
| `build/something-printer` | Inspects a configuration without running the pipeline | `./build/something-printer --json config/workspace.something` |
| `build/doccheck` | Maintains the repository documentation (developer use) | `make check-docs` |
| `build/coveragecheck` | Enforces test coverage policy (developer use) | `make coverage` |

See [Getting Started](Getting-Started) for the main workflows and [Examples](Examples) for complete walkthroughs.
