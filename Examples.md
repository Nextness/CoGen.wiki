# Examples

This page contains complete walkthroughs you can reproduce. Each example states what you are trying to do, the exact steps, and the outcome you should observe. The examples use a small synthetic corpus so they run quickly and predictably.

---

## Example 1: Build a small corpus from a CSV (offline)

**Goal:** turn a tiny CSV export into a corpus of three articles, without contacting any provider, and browse them in the viewer.

**Step 1.** Create the export file `corpus/demo.csv`:

```csv
doi,title,year,publisher,authors,cited_references
10.1000/demo-one,First demo article,2023,ACM Press,Ada Example,Ref 10.1000/ref-a
10.1000/demo-two,Second demo article,2022,ACM Press,Bo Example,
10.1000/demo-three,Third demo article,2024,ACM Press,Cy Example,Ref 10.1000/ref-b
```

**Step 2.** Create the workspace file `config/demo.something`:

```something
#include("baseline.something");

#iteration("_workspace"): scope = {
    workspace: workspace_config = {
        format_version = 2,
        search_id = "demo",
        search_revision = "v1",
        enrichment_enabled = false,
        reuse_policy = reuse_policy_config { policy = "reuse_completed", },
        cache_policy = cache_policy_config {
            reads = []cache_policy_read_options { .GLOBAL, .NETWORK },
            writes = []cache_policy_write_options { .ACTIVE_RUN, .GLOBAL },
            negative_ttl_days = 7,
        },
        sources = [
            {
                name = "demo_csv",
                date = "2026-01-01 00:00:00",
                expected_file = "../corpus/demo.csv",
                file_type = "csv",
                query = "DEMO",
                filters = []raw_data_filters { { filters = [.NO_FILTER], count = 3 } },
                expected_result_count = 3,
                requested_fields = []string { "doi", "title", "authors", "references" },
                patch_fields = mapping(string, string) {},
                keep_fields = []string { "doi", "title", "year", "publisher", "authors", "cited_references" },
            },
        ],
        enrichment_providers = [],
    };
};
```

**Step 3.** Run the pipeline:

```sh
make run DB=corpus.metadata.db CONFIG=config/demo.something
```

**Expected outcome:**

- The first run creates and migrates `corpus.metadata.db` (the log reports a successful migration run).
- The pipeline parses 3 source records, deduplicates them to 3 unique articles (all DOIs differ), validates all 3, and normalizes 3 articles.
- A companion PDF inventory `corpus.pdf.db` is created next to the metadata database, with one **not available** row per article.
- No provider requests are made (enrichment is disabled).

**Step 4.** Serve and browse:

```sh
make frontend-build
make serve DB=corpus.metadata.db
```

**Expected outcome:** opening `http://127.0.0.1:8080` shows Home with one search (`demo`), one revision, one plan, and one completed run. Choosing **Explore** on the run opens Corpus; the Articles collection shows exactly 3 articles with the expected titles, PDF status **not available**, and review status **Not evaluated**.

---

## Example 2: Enrich one article and record a review (online)

**Goal:** let Crossref complete missing metadata for an article, then record a structured review in the viewer.

This example needs network access to Crossref.

**Step 1.** Use the same corpus from Example 1, but enable enrichment for Crossref with a restricted field set:

```something
        enrichment_enabled = true,
        ...
        enrichment_providers = [
            enrichment_provider_config {
                name = "crossref",
                base_url = "https://api.crossref.org/works/",
                user_agent = "cogen-demo/1.0",
                contact_email = "you@example.org",
                fields = []string { "title", "authors", "publisher", "references" },
                fill_missing_only = true,
            },
        ],
```

**Step 2.** Run a fresh attempt so enrichment actually runs:

```sh
make run DB=corpus.metadata.db CONFIG=config/demo.something FRESH=1
```

**Expected outcome:** the log reports enrichment activity. For each DOI, the raw Crossref payload is stored as an artifact, the cache records the network fetch, and any missing fields that Crossref provides are applied. Because `fill_missing_only` is true, existing values are not overwritten.

**Step 3.** Serve the viewer, open the first article, and record a review:

```sh
make frontend-build
make serve DB=corpus.metadata.db
```

In the viewer, choose **Start review**, set the status to **Approved** with an optional reason, and save. Add a note linking to the article: `See [[article:10.1000/demo-one|the demo article]].`

**Expected outcome:**

- The article's review status changes to **Approved**.
- The note appears with a resolved link to the article.
- The audit timeline gains review and note events, and opening the review history shows the complete before/after state.
- The corpus evidence itself (the normalized revision) is unchanged; the review and note are new immutable versions.

---

## Example 3: Make a PDF available for one article

**Goal:** add a validated PDF for a DOI and watch the viewer render it.

**Step 1.** Obtain a valid PDF file for `10.1000/demo-one` (for example `paper.pdf`) through an authorized source.

**Step 2.** Register it:

```sh
make pdf-store
./build/pdf-store add --db corpus.metadata.db --doi 10.1000/demo-one --file paper.pdf
```

**Expected outcome:**

- The tool validates the PDF signature and its size (must be 20 MB or less), computes its SHA-256, and stores the bytes.
- The DOI's inventory status in `corpus.pdf.db` changes to **available** with a timestamp, and an audit event is delivered.
- Adding the same DOI again with the same file leaves the stored bytes unchanged.

**Step 3.** Reload the article in the viewer:

**Expected outcome:** the article's PDF status shows **available**, the reader renders the document with selectable text, and you can create PDF anchors from a text selection.

---

## Example 4: Create a sanitized export for sharing

**Goal:** produce a shareable copy of the corpus without your reviewer identity.

```sh
make prepare-to-osf DB=corpus.metadata.db CONFIG=config/demo.something OUT=build/osf-export
```

**Expected outcome:**

- A new directory `build/osf-export` appears containing sanitized copies of `corpus.metadata.db` and `corpus.pdf.db` plus an `export-manifest.json`.
- Reviewer username and email are redacted from copied rows and from inline reviewer configuration; the manifest records the hash mappings.
- The source databases and configuration are not modified.
- If a reviewer value cannot be provably redacted (for example a variable reference), the export fails closed and publishes nothing.
