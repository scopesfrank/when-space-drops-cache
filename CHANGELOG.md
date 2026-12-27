# Changelog

All notable changes to this case study are documented here.
The format is loosely based on [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Added

- Sanitized case study "When space drops cache": prompt-cache economics of context compression in
  a long-running agent session.
- `data/reference-classes.csv` - the neutral comparison values by task class over the eight-day
  window (`2026-12-20 00:00` to `2026-12-27 01:30`).
- `data/daily.csv` - per-day counters with main-chat and compression split.
- `data/by-model-2026-12-26.csv` - model-controlled comparison for the peak day.
- `data/compression-sessions-2026-12-26.csv` - per-session compression spread on the peak day,
  session labels anonymized (`S01`...`S12`).
- `docs/case-study.md` and `docs/case-study.de.md` with the mechanism, the break-even arithmetic,
  the attribution of the day's cache drop and an evidence-status table.
- `docs/diagrams/prefix-cache.svg`.
- Repo self-check (`.github/validate.py`, checks SVG, JSON, CSV shape and local links) and a
  docs workflow with a gitleaks secret scan.

### Notes on the data

- Cost values are the client-side estimate recorded per row, not an invoice.
- Counters are aggregated per session and task class; there are no per-call timestamps, so hourly
  figures are indicative.
- Large integer cells in the CSV files carry a thousands separator as a quoted field
  (for example `"93,441,171"`).
