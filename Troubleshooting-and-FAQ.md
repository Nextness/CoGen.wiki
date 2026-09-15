# Troubleshooting and FAQ

This page collects common situations and what to do about them. Every answer states the expected behavior so you can tell whether CoGen is doing what it should.

## The run fails because an export file is missing

**Symptom:** `make run` fails during preflight with a message about a missing expected file.

**Cause:** a source in the configuration points at a file that does not exist.

**Fix:** confirm the file exists at the path declared in `expected_file`, and that the `file_type` matches the actual format (`csv` or `bib`). Paths are resolved relative to the configuration directory, so from `config/workspace.something` you reference the repository `corpus/` folder as `../corpus/...`. The configuration tells CoGen exactly which file to expect, so keep the declared path and the real file in sync.

**Expected after the fix:** the run proceeds past preflight and the source is parsed.

## The viewer will not start

**Symptom:** `make serve DB=corpus.metadata.db` exits with an error.

**Check in order:**

1. The database exists, is a regular file, and is a fully migrated metadata database. The viewer never creates or migrates databases. If the database is missing or older than the current schema, apply pending migrations first: `make migrate DB=corpus.metadata.db`.
2. The frontend assets are built: run `make frontend-build`.
3. You are using an exact loopback address such as `127.0.0.1:8080`; the viewer rejects any other host.

**Expected after the fix:** the viewer serves Home at `http://127.0.0.1:8080`.

## The pipeline says a matching plan is already running

**Symptom:** you re-run a workspace and it reports that a matching plan already has a running attempt, and `--fresh` does not bypass it.

**Cause:** an earlier run was interrupted (for example, the machine crashed or the process was killed) and the attempt is still marked running.

**Fix:** after confirming no older pipeline process is still active, mark the abandoned attempt failed and retry:

```sh
make recover DB=corpus.metadata.db RUN_ID=123
```

Use the run ID reported by the error, or find it in the viewer's run table.

**Expected after the fix:** the attempt becomes **failed** with an operator audit event, and the original run command can start a new attempt.

## The pipeline stopped after pressing Ctrl-C

**Symptom:** you interrupted a run and want to know what happened.

**Expected behavior:** SIGINT and SIGTERM cancel the current run, stop provider requests, and finalize the attempt as **failed** with an audit event. The work already recorded remains inspectable. You can then recover or simply re-run; a matching completed plan is still reused where applicable.

## Enrichment fails or is slow

**Symptom:** the pipeline logs provider errors, rate limiting, or timeouts, or takes a long time.

**Expected behavior:** enrichment contacts public providers only while the pipeline runs, never while the viewer serves. Provider responses are cached; a negative result is kept for the configured `negative_ttl_days`. The raw payloads are preserved as artifacts even when enrichment fails.

**Tips:**

- If you do not need enrichment, set `enrichment_enabled = false`; the pipeline then runs fully offline.
- Check the configured request rate, timeouts, and retries in `config/workspace.something`.
- A run interrupted or failing partway retains the evidence already gathered; nothing already persisted is erased.

## PDF status stays "not available"

**Symptom:** an article has no PDF even though you expected one.

**Expected behavior:** every normalized DOI is registered in the PDF companion as **not available** automatically. Availability only changes when you add validated bytes yourself:

```sh
./build/pdf-store add --db corpus.metadata.db --doi <doi> --file <pdf>
```

The tool requires a valid PDF signature and a size of 20 MB or less. The viewer never downloads PDFs or changes inventory, so availability never changes on its own.

## My review says there is a conflict

**Symptom:** saving a review or note reports a conflict because the context head moved.

**Expected behavior:** only one head per context can move; a conflict means a newer version was already saved (for example from another tab). The viewer keeps your input for comparison and retry. Reload the current history and save again, or deliberately start from the newest version.

## I see "Unresolved link" in a note

**Expected behavior:** the note syntax was accepted, but the target does not exist in the current context yet. It may resolve later without rewriting the note version. Confirm the target type and identifier, for example `[[article:10.1000/example|text]]` for an article (the DOI uses the `article` type, not `doi`).

## I deleted something and want it back

- **A trashed run:** Home offers Restore; trashing only changes visibility and never deletes evidence.
- **A note or review:** editing, removing, and restoring append immutable versions, and the history is retained. Removing a note keeps its tombstone and history.
- **Corpus evidence:** pipeline revisions, artifacts, and audit events are never deleted by the viewer or the pipeline.

## I want to know where a value came from

Open the article's **Provenance** destination and inspect the audit timeline, the artifacts (including raw provider payloads), the cache decisions, and the pipeline stages. Every step of the run is recorded.

## I want to share the corpus

Use the sanitized export, not a raw copy of your working files:

```sh
make prepare-to-osf DB=corpus.metadata.db CONFIG=config/workspace.something OUT=build/osf-export
```

This redacts reviewer identity and produces an `export-manifest.json`. The manifest explicitly notes that browser drafts and arbitrary research text were not scanned; review the bundle before sharing it. Treat the corpus and any copied URLs as research context, not secrets.

## FAQ

**Do I need a database server?** No. Everything lives in SQLite files (`corpus.metadata.db` and `corpus.pdf.db`) that CoGen creates and migrates.

**Can the viewer be reached from another computer?** No. It binds only to a loopback address and is intended for local use only.

**Does the viewer change my data?** It records run-scoped reviews, notes, links, and anchors as new immutable versions and moves only the run-context head. It never modifies corpus evidence, never writes to the PDF companion, and never deletes anything.

**Is enrichment required?** No. Set `enrichment_enabled = false` to build a corpus entirely from your exports.

**What happens if I run the same command twice?** A matching completed plan is reused as a no-op by default; only the DOI inventory and search-term reconciliation still run. Use `FRESH=1` for a new attempt.

**Where do my export files go?** Under `corpus/` at the repository root, referenced from a workspace configuration as `../corpus/...` because paths resolve relative to the configuration directory.
