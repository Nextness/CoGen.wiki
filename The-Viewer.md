# The Viewer

The viewer is the local application for browsing your corpus and recording structured reviews. This page explains how to navigate it and how to interpret what you see. It is served on your own machine only and never contacts external providers.

## Starting the viewer

```sh
make frontend-build
make serve DB=corpus.metadata.db
```

Open `http://127.0.0.1:8080`. The viewer opens an existing, fully migrated metadata database; it does not create databases or run migrations. To preview without real data, use `make dev`, which serves a disposable demo copy.

## Research context

Everything you look at is scoped by a chain of context: **search**, **search revision**, **execution plan**, and **run**. The Home page lists them. Choose **Explore** on a run attempt to open that run in the corpus view with the whole chain already selected. When you navigate between pages, the selected context is preserved, so your filters, sorting, and open rows survive reloads and back/forward navigation.

## Home

Home summarizes what is available: search-history cards and a table of run attempts showing each attempt's start time, duration, outcome, and visibility. You can hide a finished attempt (move to trash) and restore it later; this only changes its visibility, never deletes its evidence.

## Deepdive: the five main destinations

After you select a run, the main area offers five destinations:

1. **Overview** - how the selected run moved from source exports through parse, deduplication, enrichment, validation, and normalization, with retained counts at each step.
2. **Corpus** - the collections: Articles, Authors, References, Author identity / ORCID evidence, and Source records. This is the main place to browse articles and track review status.
3. **Relationships** - an interactive graph of the corpus: citation networks, article-author links, and research clusters. The server bounds results and reports when they are truncated.
4. **Provenance** - the evidence behind the run: the audit timeline, artifacts, cache decisions, pipeline stages, and run detail.
5. **Advanced** - a read-only table browser for inspecting the underlying database tables directly, with no arbitrary SQL.

## Reading an article

Open Corpus, select Articles, and expand a row to see the article's DOI, title, year, journal, source, PDF availability, review status, and the search terms that matched. Opening the article detail page shows:

- PDF status and the document reader (when a PDF is available).
- The review workspace.
- A provenance summary and full bibliographic metadata.
- Which recorded search terms matched, and in which fields.
- Related authors and references, stage history, an article-scoped audit timeline, and the raw evidence.

## Recording reviews

A run can have a review context. Choose **Start review** on an article to initialize one; you can confirm a proposed earlier context, choose another, or start empty. From then on, the article review panel lets you record decisions.

Article statuses are: **Not Evaluated**, **In-progress**, **Approved**, **Not approved**, and **Removed**. You can add a reason for any status. For Not approved and Removed, you can also select from a set of sub-statuses such as Duplicate, Retracted, Out of scope, or Predatory/low quality. Saving records one complete immutable state with reviewer and time attribution. If someone else moved the same context head, the viewer shows a conflict and keeps your input for comparison and retry.

## Notes

Notes support headings, paragraphs, block quotes, lists, fenced code, and simple tables. They support links to other content with this syntax:

- `[[note:123|display text]]` - link to another note.
- `[[article:10.1000/example|display text]]` - link to an article by DOI.
- `[[pdf:page=5|display text]]` - link to a page in the PDF.
- `[[anchor:methods-1|display text]]` - link to a PDF anchor.
- `[[ext:https://example.test|display text]]` - link to an external site.

Editing, removing, and restoring a note append new immutable versions, so the full history is preserved. An **Unresolved link** label means the syntax was accepted but the target does not exist in the current context yet; it may resolve later without rewriting the note.

## PDF reading and anchors

When an article has an available PDF, the reader renders one page at a time with selectable text, zoom, rotation, and a dark/light toggle. Selecting text on a page lets you create a **PDF anchor**: a named, work-scoped label tied to that exact document and page. Anchors can be referenced from notes and are stored with the selected text so the context is preserved.

PDF availability has two states:

- **not available** - no validated PDF bytes are present for this DOI. The article is still readable and can still receive reviews and notes.
- **available** - validated PDF bytes exist and the viewer renders them locally.

The viewer never downloads PDFs from external services and never changes the inventory; you add PDFs yourself with the `pdf-store` tool (see [Your Data](Your-Data)).

## Provenance: audit, artifacts, cache, and stages

- **Audit** - a timeline of events grouped by day, with filters for category, action, actor, entity, stage, outcome, and run context. Review decisions compare the previous and new status visibly.
- **Artifacts** - the exact captured inputs, manifests, provider payloads, and outputs for the run, each identified by its content checksum. Previews are bounded for safety.
- **Cache** - how each provider request was served: hit, miss, negative, stale, invalid, or network fetch, and which cached response version the run consumed.
- **Stages** - the run-level progression and per-work outcomes, including discarded work and the reasons.

## Interpretation notes

- **Empty** means the selected scope has no matching records; **Unavailable** or **Not recorded** means required evidence is absent; **Truncated** means the server deliberately bounded a large result. These mean different things.
- Author and reference collections can repeat a conceptual name across revision snapshots; interpret them with the revision and stage context.
- Copied URLs may reveal research identifiers. Treat them as research context, not secrets, and avoid sharing them where the identifiers are sensitive.

See [Examples](Examples) for a complete review walkthrough and its expected outcomes.
