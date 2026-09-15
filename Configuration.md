# Configuration

CoGen is configured through files written in the project's own configuration language, called SOMETHING. You normally edit three kinds of files:

- **`config/workspace.something`** - describes your searches and workspaces: which exports to read, how to map their columns, which enrichment providers to use, and how to reuse completed work.
- **`config/baseline.something`** - shared type definitions and defaults included by the workspace file. You rarely edit it.
- **`config/database.something`** - selects the schema migrations for the metadata and PDF databases. You rarely edit it.

This page explains the workspace file, which is the one you will most often touch.

## The workspace file in plain words

A workspace declares one search revision. You can declare several workspaces in one file; running without a selector executes them all in order, and `make run WORKSPACE=search_id@revision` selects a single one.

Each workspace contains:

- **`search_id`** and **`search_revision`** - identifiers that give this search a stable name and version.
- **`enrichment_enabled`** - whether providers (Crossref, OpenAlex, ORCID) may complete the metadata.
- **`reuse_policy`** - whether a matching completed plan may be reused instead of re-running everything. The common value is `reuse_completed`.
- **`cache_policy`** - where responses are read from and written to, and how long negative results (for example, "not found") are kept.
- **`sources`** - one block per export file: its path, format (`csv` or `bib`), the query that produced it, expected result count, and which columns to request, rename, and keep.
- **`enrichment_providers`** - the list of providers, their endpoints, and which fields each may contribute.
- **`reviewer`** (optional) - your username and email, recorded per attempt for review attribution. It is excluded from manifests and fingerprints.

## Example: a minimal workspace

The following file reads one small CSV export, keeps it as-is, and stores a normalized corpus without contacting any provider:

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

Expected outcome: running this workspace stores three normalized articles, one per CSV row, with the fields listed in `keep_fields`. The viewer will show one search, one revision, one plan, and one completed run with three articles. See [Examples](Examples) for the full walkthrough and the exact CSV content.

## Common configuration choices

### Sources and column mapping

Each source declares:

- **`expected_file`** - the export path, resolved relative to the configuration directory. From `config/workspace.something`, use `../corpus/scopus.raw.csv` to refer to the `corpus/` folder at the repository root.
- **`file_type`** - `csv` or `bib`.
- **`patch_fields`** - renames columns to the canonical names CoGen understands. For example, Scopus calls the column `author keywords`, which you map to `keywords`; Web of Science calls the author column `author`, which you map to `authors`.
- **`keep_fields`** - the fields retained in the final corpus.
- **`requested_fields`** - the fields your export contains that you want to use.
- **`expected_result_count`** and **`filters`** - the number of records the database reports for the query. CoGen records whether the observed count matches, which helps you detect incomplete exports.

### Enrichment providers

If `enrichment_enabled` is `true`, you list the providers and the fields they may contribute:

- **Crossref** supports `title`, `authors`, `publisher`, and `references`.
- **OpenAlex** supports those plus `abstract`, `citation_count`, and `reference_count`.
- **ORCID** supports `orcid`, `display_name`, `institution`, `works_count`, `cited_by_count`, `h_index`, and `i10_index`.

Each provider also has a `base_url`, a `user_agent`, a contact email, a request rate, timeouts, retries, and `fill_missing_only` (whether it may only fill empty values or also replace existing ones). The raw provider payloads are always preserved as evidence.

### Reviewer identity

```something
reviewer = reviewer_config { username = "Ada", email = "ada@example.org", },
```

The username appears on review versions; the email is kept in local run metadata and is excluded from exported manifests and audit copies.

## Inspecting a configuration

You can evaluate and print the resulting configuration without running the pipeline:

```sh
make something-printer
./build/something-printer --json config/workspace.something
```

Expected outcome: the evaluated workspace is printed as JSON (or YAML with `--yaml`), showing exactly what the pipeline will see. This is a quick way to check that your file is valid before running.
