# CoGen - Corpus Generator

Welcome to the CoGen wiki. CoGen is a research-corpus tool that turns literature exports from Scopus, IEEE Xplore, and Web of Science into an immutable, searchable SQLite corpus, and provides a local viewer for browsing that corpus and recording structured reviews of the collected articles.

This wiki is written for researchers and operators who want to build and work with a literature corpus. It is intentionally non-technical: it explains concepts, gives reproducible examples, and states the outcome you should expect from each example. The developer-level documentation lives in the repository under `docs/` and is linked where useful.

## Why CoGen is useful

- It brings exports from three different databases into one consistent, comparable corpus.
- It removes duplicate records, enriches metadata with data from Crossref, OpenAlex, and ORCID, and validates and normalizes every record.
- It keeps a complete, immutable history. Every step of a run is recorded as evidence, so you can always inspect where a value came from and why a record was accepted or discarded.
- It provides a local-only viewer for browsing articles, inspecting their provenance, and recording reviews, notes, links, and PDF annotations without modifying the underlying evidence.

## The big picture

1. You export search results from Scopus, IEEE Xplore, and/or Web of Science into files.
2. CoGen reads those files, removes duplicates, enriches the records with provider data, validates and normalizes the metadata, and stores everything in a SQLite database with a complete audit trail.
3. You open the local viewer, browse the corpus, and record per-article reviews and notes that are kept as an immutable version history.

## Where to go next

- [Getting Started](Getting-Started) - install, build, run your first corpus, and open the viewer.
- [How It Works](How-It-Works) - what happens between an export file and the final corpus.
- [Configuration](Configuration) - the configuration files that describe your searches and workspaces.
- [Your Data](Your-Data) - what CoGen stores and why records never change.
- [The Viewer](The-Viewer) - browse the corpus, inspect provenance, and record reviews.
- [Examples](Examples) - step-by-step walkthroughs with expected outcomes.
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ) - common issues and their fixes.
