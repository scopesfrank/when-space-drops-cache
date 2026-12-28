# Changelog

All notable changes to this case study are documented here.
The format is loosely based on [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Added (randomized test, 2026-12-28)

- `data/rct-2026-12-28.csv` - per-run aggregates of the randomized comparison: 12 sessions with
  compression on, 12 with it off, identical fixed workload; plus the one paid run that produced
  no report (marked `valid=no`).
- `data/rct-price-sensitivity.csv` - the same mean token counts priced at four cache-read prices.
- `docs/case-study.md` / `.de.md` section 10: design, results (hit share 72.9% vs 92.0%,
  cost 0.0368 $ vs 0.0558 $, p = 0.0014), the price sensitivity (break-even when a cache read
  costs 26% of fresh input), limits and the naming note that the desktop label "Summarizing
  thread" and `/compact` drive the same `compression` task.
- Section 8 evidence table: three rows for the randomized findings.
- README / README.de: "A randomized test (2026-12-28)" summary section, data list, layout and
  honest-limits paragraph extended.

### Added (post-change snapshot, 2026-12-28)

- `data/post-change-2026-12-28.csv` - the window after auto-compression was switched off
  (`2026-12-27 01:30` to `2026-12-28 14:13`, read from the same table on 2026-12-28 14:13):
  3,136 calls, 0 compression calls, 97.2% cache-hit share, $10.16, one model
  (`deepseek/deepseek-v4.1-flash-1214`), main chat 97.5%, delegated child sessions 94.2%.
- `docs/case-study.md` / `.de.md` section 7 gains the follow-up window table and states what keeps
  it a reading (different workload, one model, hand-cut sessions, `first_seen` buckets); section 2
  records that each window keeps the values of the moment it was read and section 8's
  evidence row for turning compression off now cites both readings.
- README / README.de: "What was changed" shows the post-change table; "Honest limits" names the
  snapshot semantics; data list and repository layout include the new file.

### Changed (review round 2: previewer re-review, verdict BLOCKER on one item)

Round 2 closed 18 of 19 findings and raised N1-N7; all are fixed:

- N1 / B2 rest: 26.12. is the **second**-lowest full-day hit share (88.7%), behind 22.12. (87.7%).
  Wording corrected in both languages.
- N2: `data/split-2026-12-26.csv` gains an `in_day_total` column (specialist row `no`); section 2
  now names both state databases (default profile plus one specialist profile) and section 6 says
  the specialist row is not part of the default-profile day total.
- N3: `data/per-call-2026-12-26.csv` renamed the column to `prompt_tokens_total` and added
  `uncached_input_tokens` / `cache_read_tokens`; section 2 defines the column.
- N4: "on every single day" -> "on each of the seven full days" (both languages, and section 6).
- N5: section 2 states that `hourly` and `split` ship derived shares only (no token columns).
- N6: `S = 6,278`, computed with 6,300 (measured mean output per compression call).
- N7: DISCLAIMER: "No data." -> "No raw data.".

### Changed (review round 1: previewer first review, verdict BLOCKER)

All three blockers and the "should" findings of the first review are fixed:

- B1: compression hit-share range corrected to 4.7% to 16.2% (was 5.6%).
- B2: the "two days with the most compression calls also have the lowest hit share" correlation was
  wrong (25.12. is 93.3%) and is removed; the text now states that the correlation does not carry
  over the eight days.
- B3: "every table can be recomputed from the CSVs" made true by shipping the missing data:
  `data/per-call-2026-12-26.csv`, `data/split-2026-12-26.csv`, `data/hourly-2026-12-26.csv`, and the
  complete 27-row `data/compression-sessions-2026-12-26.csv`.
- B5: break-even span aligned to 7 to 87 turns in both READMEs.
- B6: EN wording "cache-cheapest class" replaced by "the class with by far the lowest cache-hit
  share".
- B7: main-chat hit-share range corrected to 88-97% in section 4 (both languages).
- B8: provider generalisation removed from both READMEs.
- B9: the unreliable fitted price scenario was dropped; two scenarios remain (50:1 and a
  conservative 4:1 floor), with the dropped fit documented in one sentence.
- B10: typo "compensation" fixed to "compression".
- B11: `compression_hit_share_pct` left empty for the day with zero compression calls.
- B12: SVG label aligned to the blocks ("turns 1-18 replaced by a summary").
- B13/B14: "eight days" and the undefined "paid days" wording replaced by "eight calendar days
  (seven full days plus the first 90 minutes of the eighth)".
- B15: typo fixed in the German case study.
- B16: "one and nine dozen turns" replaced by "seven to nearly ninety turns".
- B17: the 90-minute reading in both READMEs is marked as a reading, not a controlled experiment.
- B18: window timestamps in `data/reference-classes.csv` unified (`2026-12-20 00:00`).
- B19: hourly table now covers all 18 hours with calls (sums to the day total), coverage stated.

### Added

- Sanitized case study "When space drops cache": prompt-cache economics of context compression in
  a long-running agent session.
- `data/reference-classes.csv` - the neutral comparison values by task class over the eight-day
  window (`2026-12-20 00:00` to `2026-12-27 01:30`).
- `data/daily.csv` - per-day counters with main-chat and compression split.
- `data/by-model-2026-12-26.csv` - model-controlled comparison for the peak day.
- `data/compression-sessions-2026-12-26.csv` - per-session compression spread on the peak day,
  session labels anonymized (`S01`...`S27`).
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
