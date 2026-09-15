# Getting Started

This page walks you from a fresh checkout to a working corpus and an open viewer. It assumes you are at the root of the repository and that you have the tools listed under Requirements.

## Requirements

- **Go 1.25.0** or a compatible later toolchain, for the pipeline, tools, tests, and builds.
- **Node.js 22.18** or later and **npm**, for the viewer frontend and its unit and browser tests.
- **Playwright browser binaries**, only if you run the browser test projects.

You do not need a database server. CoGen stores everything in SQLite files that it creates and migrates for you.

## 1. Build the pipeline

```sh
make build
```

Expected outcome: the pipeline binary `build/analysis` is created. Nothing else is written. The binary is self-contained; the viewer assets are not embedded in it.

## 2. Prepare your export files

CoGen reads literature exports that you download from Scopus, IEEE Xplore, and Web of Science:

- **Scopus**: a CSV export, for example `corpus/scopus.raw.csv`.
- **IEEE Xplore**: a CSV export, for example `corpus/ieeexplore.raw.csv`.
- **Web of Science**: a BibTeX export, for example `corpus/wos.raw.bib`.

Place your files under the `corpus/` directory. The configuration declares the expected file path and format for each source, so you can also point a source at a different file.

## 3. Run the pipeline

```sh
make run
```

This runs every workspace declared in `config/workspace.something`, in declaration order. The first run creates the database `corpus.metadata.db` at the repository root, applies all schema migrations, and processes every source.

Expected outcome on a first run:

- The log reports a successful migration run (for example `configured=28 applied=28`).
- Each source is parsed, then articles are deduplicated by DOI.
- Enrichment providers (if enabled and reachable) are consulted for missing or improved metadata.
- Validation keeps valid articles and records why others are discarded.
- Normalization produces the final canonical records, and the log reports the number of articles processed.
- A companion PDF inventory database `corpus.pdf.db` is created next to the metadata database.

If you later run the same command again, a matching completed plan is reused as a no-op: the pipeline reports that nothing new was processed, and only the DOI inventory and search-term reconciliation still run. Use `make run FRESH=1` to force a brand-new attempt.

You can select one workspace with `make run WORKSPACE=search_id@revision`, and repeat the flag to select several.

## 4. Open the viewer

```sh
make frontend-build
make serve DB=corpus.metadata.db
```

Expected outcome: a local viewer starts on `http://127.0.0.1:8080`. Open that address in a browser. The Home page shows your searches, search revisions, execution plans, and run attempts. Choose **Explore** on a run to open the full corpus view.

The viewer only listens on the loopback address `127.0.0.1`; it cannot be reached from other machines. It never modifies the corpus evidence, and it never contacts the enrichment providers.

## 5. Try the viewer without real data

If you want to preview the viewer before you have any exports, use the disposable demo pair:

```sh
make dev
```

Expected outcome: a copy of a generated demo database and PDF pair is served on `http://127.0.0.1:8080` with sample data you can browse and review freely. `make dev` always serves a fresh disposable copy, so your experiments cannot contaminate the real fixture.

## What you have now

- A SQLite corpus (`corpus.metadata.db`) with your articles, their provenance, and the full audit trail.
- A companion PDF inventory (`corpus.pdf.db`) that tracks each article's PDF availability.
- A local viewer where you can browse the corpus and record reviews.

See [How It Works](How-It-Works) to understand what happened between the export files and the final database, and [Examples](Examples) for complete walkthroughs with detailed expected outcomes.
