# When space drops cache

[![when-space-drops-cache docs](https://github.com/scopesfrank/when-space-drops-cache/actions/workflows/when-space-drops-cache-docs.yml/badge.svg)](https://github.com/scopesfrank/when-space-drops-cache/actions/workflows/when-space-drops-cache-docs.yml)

**A sanitized engineering case study about what context compression costs in a prompt-cached
long-running agent session.** It documents, with the measured comparison values, how compacting
the conversation too early and too often spends the one thing that made the session cheap: a warm
prompt-cache prefix.

> **Status: sanitized reference case study.** Aggregate counters only. No prompts, no message
> content, no session identifiers, no file paths, no credentials, no account data. See
> [DISCLAIMER.md](DISCLAIMER.md) and [SECURITY.md](SECURITY.md).

## The one-sentence version

Freeing context space moves the cost onto the cache: over the eight-calendar-day window (seven full
days plus the first 90 minutes of the eighth) the compressor's own requests were **4.7% of all API calls, but 10.7% of the uncached input tokens, 31.7% of the output tokens
and 11.1% of the spend - with a 9.9% cache-hit share against 92.1% for everything else.**

## The neutral comparison values

All rows come from the same source (`session_model_usage` in the local agent state database), the
same eight-day window (`2026-12-20 00:00` to `2026-12-27 01:30`, local time), the same definition of
cache hit share (`cache_read / (uncached_input + cache_read)`) and the same cost accounting (the
client's own estimate, not an invoice).

| Class | Calls | Uncached input | Cache read | Hit share | Output | Est. cost |
|---|---:|---:|---:|---:|---:|---:|
| All calls | 15,214 | 93,441,171 | 975,300,795 | **91.3%** | 19,944,236 | $27.84 |
| Non-compression calls | 14,500 | 83,448,375 | 974,199,238 | **92.1%** | 13,616,303 | $24.74 |
| Compression calls | 714 | 9,992,796 | 1,101,557 | **9.9%** | 6,327,933 | $3.10 |
| *Compression share of total* | *4.7%* | *10.7%* | *0.1%* | | *31.7%* | *11.1%* |

The same comparison, day by day and without mixing model generations:

| Date | All calls hit | Main-chat hit | Compression calls | Compression hit |
|---|---:|---:|---:|---:|
| 2026-12-20 | 92.9% | 94.1% | 69 | 5.6% |
| 2026-12-21 | 91.9% | 93.1% | 89 | 6.7% |
| 2026-12-22 | 87.7% | 88.2% | 31 | 4.7% |
| 2026-12-23 | 90.7% | 91.5% | 66 | 6.8% |
| 2026-12-24 | 93.5% | 94.1% | 27 | 9.8% |
| 2026-12-25 | 93.3% | 93.9% | 113 | 7.6% |
| 2026-12-26 | 88.7% | 89.4% | 319 | 16.2% |
| 2026-12-27 (00:00-01:30) | 97.6% | 97.4% | 0 | n/a |

Model-controlled, same day (2026-12-26):

| Model | Class | Calls | Hit share |
|---|---|---:|---:|
| deepseek/deepseek-v4.1-flash-1214 | non-compression | 1,022 | 87.6% |
| deepseek/deepseek-v4.1-flash-1214 | compression | 115 | 13.3% |
| xiaomi/mimo-v2.6-flash | non-compression | 2,516 | 90.3% |
| xiaomi/mimo-v2.6-flash | compression | 204 | 17.8% |

Counterfactual on the same rows: the compression requests moved 11,094,353 prompt tokens. At the
measured 91.3% baseline only 965,209 of them would have been paid at full price - they paid
9,992,796, a factor of **10.4** (9,027,587 uncached input tokens).

Raw values: [data/reference-classes.csv](data/reference-classes.csv),
[data/daily.csv](data/daily.csv), [data/by-model-2026-12-26.csv](data/by-model-2026-12-26.csv),
[data/compression-sessions-2026-12-26.csv](data/compression-sessions-2026-12-26.csv),
[data/per-call-2026-12-26.csv](data/per-call-2026-12-26.csv),
[data/split-2026-12-26.csv](data/split-2026-12-26.csv),
[data/hourly-2026-12-26.csv](data/hourly-2026-12-26.csv).

## Why space costs cache

- Prompt caching is **prefix matching**: a changed message in the middle invalidates the cache for
  everything behind it (the agent documentation says so verbatim).
- In this agent, the system prompt is built once per session and rebuilt **only on context
  compression** - the code comment calls that out as the reason the prefix cache stays warm.
- The compression request itself is a **one-shot request**: no tools, one user turn, so the cache
  machinery explicitly classifies it as something no later call can read back (see
  `is_one_shot_request` in the cache module).
- The summary has to be paid as **output tokens**. On 2026-12-26 the compressor produced 2,002,813
  output tokens across 319 calls - 21.8% of that day's output.

## What was changed

Auto-compression is off in the local configuration (`compression.enabled: false`, threshold kept at
`64000` without effect). A session is cut by hand: a compact starter file (problems -> solutions,
plus the last answer verbatim) opens the next session, and the old transcript stays in the session
list. The first 90 minutes after the switch: 0 compression calls, 97.6% hit share over 304 calls (a
reading, not a controlled experiment).

## Read the full case study

| Part | EN | DE |
|---|---|---|
| Full document | [docs/case-study.md](docs/case-study.md) | [docs/case-study.de.md](docs/case-study.de.md) |

The case study adds the mechanism, the break-even arithmetic (one compaction pays back only after
7 to 87 further turns, depending on the cache price), the honest attribution (delegated child
sessions were the largest single driver that day) and an evidence-status table for every claim.

## Repository layout

```text
.
├── README.md / README.de.md
├── DISCLAIMER.md                   # what this is and is not
├── SECURITY.md                     # redaction rules for the snapshot
├── CHANGELOG.md
├── LICENSE                         # MIT
├── docs/
│   ├── case-study.md / .de.md
│   └── diagrams/prefix-cache.svg
├── data/
│   ├── reference-classes.csv
│   ├── daily.csv
│   ├── by-model-2026-12-26.csv
│   ├── compression-sessions-2026-12-26.csv
│   ├── per-call-2026-12-26.csv
│   ├── split-2026-12-26.csv
│   └── hourly-2026-12-26.csv
└── .github/workflows/when-space-drops-cache-docs.yml + .github/validate.py
```

## Honest limits

One operator, one fleet, eight calendar days (seven full days plus the first 90 minutes of the
eighth), aggregated counters per session and task. The counters carry no per-call timestamps, so a
"before and after the compaction" delta cannot be isolated from the hourly roll-up, and child
sessions with fresh prefixes pull the same numbers down. Cost is the client's estimate. Nothing
here proves compression is always wrong - it shows when it does not pay.

## Development & provenance

Isolated local development; sanitized public snapshot without private history; secrets removed
before publication; no history rewrites, no back-dating. Authored 2026-12-27.
