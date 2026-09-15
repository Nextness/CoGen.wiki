# Your Data

This page explains, in plain language, what CoGen stores and why the records you see never change once they are written. Understanding this helps you interpret the viewer and trust the corpus.

## The two files that make up a corpus

A corpus is one portable bundle of two SQLite files that must move together:

- **`corpus.metadata.db`** - the system of record. It stores configuration identity, attempts, source records, immutable work revisions, authors, references, artifacts, cache, metrics, review evidence, and the append-only audit log.
- **`corpus.pdf.db`** - the PDF companion. It stores one row per normalized DOI (initially marked **not available**) and, once you add validated bytes, the content-addressed PDF with its checksum and availability timestamp.

If you copy or share a corpus, keep both files and their relative relationship intact.

## What is in the metadata database

### Searches, revisions, plans, and runs

The history of your work is recorded as a chain: a **search** has one or more **search revisions**, a revision has one or more **execution plans**, and a plan has one or more **run attempts**. Each attempt records its start and end, its outcome, and its metrics. A completed plan is reused as a no-op by default, so you never accidentally re-run an expensive search.

### Source records

Every raw record from every export file is kept as a **source record**, including its parse status. A record that fails to parse or is later rejected remains visible with the reason, so nothing you handed to CoGen disappears silently.

### Work revisions (the articles)

Each article is stored as an immutable **work revision**. Every time the pipeline produces a new form of a work, a new revision is appended; the earlier revision is never changed or removed. The analysis-ready collection you browse in the viewer is the set of valid, normalized revisions for the selected run.

### Authors and references

Authors and cited references are stored as ordered relationships on a revision. References can resolve to other works in the same corpus when the DOI matches, which lets the viewer draw citation relationships.

### Identity evidence

CoGen records how author identity was handled. An **exact observed ORCID** can support confirmed identity. **ORCID name searches** produce only uncertain candidates with rank, provider data, and evidence context; a name-search match never silently assigns an ORCID. Outcomes such as no candidate, unclear, or provider failure are kept as recorded evidence about an attempted resolution.

### Artifacts and provenance

Every captured input, configuration manifest, provider payload, and pipeline output is stored as a **content-addressed artifact**: the artifact is identified by the checksum of its bytes, so identical bytes are never duplicated and a stored artifact can be verified against its hash. This is what lets the viewer show you exactly what was sent and received at every step.

### Cache

Provider responses are kept in a **cache** across attempts. Each response is an immutable version, and each run records exactly which version it consumed. The cache distinguishes hits, misses, negative results, stale entries, invalid payloads, and network fetches, so you can see how each value was obtained.

### Audit

Every important action appends an **audit event**: run lifecycle, validation outcomes, field enrichment, PDF inventory registration, review decisions, note edits, anchor creation, and recovery. The audit log is append-only: events are never changed or deleted, only added.

## Why records are immutable

CoGen's design treats evidence as fixed facts about the past:

- A work revision that has been persisted is never updated in place; a new revision is appended.
- Provider payloads and pipeline artifacts are immutable and content-addressed.
- Audit events are append-only.
- Review changes (decisions, notes, links, anchors) also append immutable versions; only a run-scoped "head" pointer moves to the newest version.

This is what makes the corpus trustworthy: if you come back later, the values you inspected before are still there, unchanged, next to the values that were added after.

## What changes, and what never does

- **Changes by the pipeline**: new runs append new revisions, artifacts, cache versions, and audit events. The prior evidence remains.
- **Changes by the viewer**: it records run-scoped reviews, notes, links, and anchors as new immutable versions, and moves only the run-context head. It never modifies corpus evidence, never changes PDF inventory, and never deletes anything.
- **Never changes**: previously persisted work revisions, artifacts, audit events, cache response versions, and the PDF companion (the viewer cannot write to it at all).

## Manual PDFs and availability

A normalized DOI is registered in the PDF companion as **not available** automatically. To make a PDF **available**, you acquire the file through an authorized source and add it with the supported tool:

```sh
./build/pdf-store add --db corpus.metadata.db --doi 10.1000/example --file paper.pdf
```

Expected outcome: the tool validates the PDF signature and its size limit (20 MB), computes its SHA-256, stores content-addressed bytes, and changes that DOI's status to **available** with an inventory timestamp. The viewer then renders the PDF locally. Adding the same DOI again leaves the selected bytes unchanged.

## Sharing a corpus

When you are ready to share a corpus, use the sanitized export instead of copying your working database, so reviewer identity and raw reviewer configuration are redacted:

```sh
make prepare-to-osf DB=corpus.metadata.db CONFIG=config/workspace.something OUT=build/osf-export
```

Expected outcome: a new directory `build/osf-export` is created containing sanitized copies of both databases, an `export-manifest.json` describing every copied file and its hash, and the redaction performed. The source databases are not modified. The manifest explicitly notes that browser drafts and arbitrary research text were not scanned.

See [Configuration](Configuration) for how the files that shape this data are declared, and [The Viewer](The-Viewer) for how to inspect it.
