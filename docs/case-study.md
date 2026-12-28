# When space drops cache

*Prompt-cache economics of context compression in a long-running agent session.*

Sanitized engineering case study, 2026-12-27. Aggregate counters only - no prompts, no message
text, no session identifiers, no paths, no credentials.
See [DISCLAIMER.md](../DISCLAIMER.md) and [SECURITY.md](../SECURITY.md).

---

## 1. The session that got expensive

A single operator runs a fleet of long-lived agent profiles on one machine: a main chat, several
specialist profiles, delegated sub-sessions and scheduled jobs. Every profile talks to model
providers through one gateway. The provider bills **cached prompt tokens at a fraction of the full
input price**, and the agent is built around that: the system prompt, tools and the conversation
are sent as a stable prefix so the provider can reuse it.

The fleet had been running for days with **automatic context compression** enabled: once a session
passed a token threshold, the agent replaced the middle of the transcript with a model-written
summary and continued. Over eight days the compressor ran **714 times**.

Over those same eight days the cache-hit share of ordinary calls sat at 92.1%. The compressor's own
calls sat at 9.9% - and produced a third of all output tokens. That is the observation this case
study is about.

![Prefix cache before and after compaction](diagrams/prefix-cache.svg)

## 2. How the numbers were made

**Source.** Local SQLite state databases of the agent runtime, table `session_model_usage`: the
default profile's database for every row except one, plus one specialist profile's database for
the single row in section 6 (flagged `in_day_total = no` in `data/split-2026-12-26.csv`). Each
row aggregates one session, one model and one task class (`''` for ordinary turns, `'compression'`
for summarisation calls, plus small auxiliary classes such as title generation). Columns used:
`api_call_count`, `input_tokens` (uncached prompt tokens), `cache_read_tokens`, `output_tokens`,
`estimated_cost_usd`, `first_seen`.

**Window.** `2026-12-20 00:00` to `2026-12-27 01:30` local time - eight calendar days: seven full
days plus the first 90 minutes of the eighth. 2026-12-27 is a partial day and is labelled as such.
The pre-change values are a snapshot read on 2026-12-27; the post-change window (2026-12-27 01:30
to 2026-12-28 14:13) was read from the same table on 2026-12-28 14:13
(`data/post-change-2026-12-28.csv`). Because rows are keyed by `first_seen`, a later read returns
larger counts for old buckets, so each window keeps the values of the moment it was read.

**Definitions.**

- `cache_hit_share = cache_read_tokens / (input_tokens + cache_read_tokens)`. The runtime stores
  uncached prompt tokens in `input_tokens`, so the denominator is the whole prompt.
- *Compression* = rows with `task = 'compression'`; *non-compression* = every other task class.
- *Main-chat* (in the day table) = rows with an empty task class.
- Cost = the client's own estimate recorded per row, summed. **Not an invoice**; it is the runtime's
  pricing table applied to the token counts. Provider-side price snapshots may differ.
- Rows are per session and task, not per call: there are no per-call timestamps, so hourly numbers
  come from bucketing the aggregated rows by their first seen time. Treat them as indicative.

**Sanitisation.** Session identifiers were replaced by ranked labels (`S01`...`S27`), profile and
bot names are not published, model names are kept because price and cache behaviour depend on
them. The data files in `data/` ship with the repository; every table in this document can be
recomputed from them (hit share, per-call averages and break-even are arithmetic on those files).
Two files carry derived shares only: `data/hourly-2026-12-26.csv` and `data/split-2026-12-26.csv`
have no token columns. `prompt_tokens_total` in `data/per-call-2026-12-26.csv` is
`uncached + cache_read`.

## 3. The neutral comparison values

The important part is not a single number but a like-for-like baseline. Three comparisons are
available without extra assumptions: by task class over the whole window, by day, and by model
within one day.

### 3.1 Task class, eight days

| Class | Calls | Uncached input | Cache read | Hit share | Output | Est. cost |
|---|---:|---:|---:|---:|---:|---:|
| All calls | 15,214 | 93,441,171 | 975,300,795 | **91.3%** | 19,944,236 | $27.84 |
| Non-compression | 14,500 | 83,448,375 | 974,199,238 | **92.1%** | 13,616,303 | $24.74 |
| Compression | 714 | 9,992,796 | 1,101,557 | **9.9%** | 6,327,933 | $3.10 |
| *Compression share* | *4.7%* | *10.7%* | *0.1%* | | *31.7%* | *11.1%* |

Compression is a small share of calls and a large share of everything expensive: more than one in
ten uncached input tokens, nearly one in three output tokens, and 11.1% of spend. Its cached share
is negligible (0.1%).

### 3.2 Day by day (same accounting, no model-mix correction)

| Date | All calls | Hits | Main-chat hit | Compression calls | Compression hit |
|---|---:|---:|---:|---:|---:|
| 2026-12-20 | 1,661 | 92.9% | 94.1% | 69 | 5.6% |
| 2026-12-21 | 2,272 | 91.9% | 93.1% | 89 | 6.7% |
| 2026-12-22 | 1,321 | 87.7% | 88.2% | 31 | 4.7% |
| 2026-12-23 | 1,835 | 90.7% | 91.5% | 66 | 6.8% |
| 2026-12-24 | 748 | 93.5% | 94.1% | 27 | 9.8% |
| 2026-12-25 | 3,216 | 93.3% | 93.9% | 113 | 7.6% |
| 2026-12-26 | 3,857 | 88.7% | 89.4% | 319 | 16.2% |
| 2026-12-27 (00:00-01:30) | 304 | 97.6% | 97.4% | 0 | n/a |

Two observations that survive the noise:

- The compressor's hit share is **4.7% to 16.2% on each of the seven full days**; the main chat is
  88-97% every day. That gap does not depend on which day you pick.
- The day with the most compression calls (26.12. with 319) also has the second-lowest overall hit
  share of the seven full days (88.7%), behind 22.12. (87.7%), which had only 31 compression calls.
  Over the eight days the correlation therefore does **not** carry - see section 6 for what else
  drives the number.

### 3.3 Same day, same model (2026-12-26)

Model identity is part of the cache key and prices differ per model, so the cleanest comparison
holds the model fixed:

| Model | Class | Calls | Uncached input | Cache read | Hit share | Est. cost |
|---|---|---:|---:|---:|---:|---:|
| deepseek/deepseek-v4.1-flash-1214 | non-compression | 1,022 | 7,865,219 | 55,687,604 | 87.6% | $1.225 |
| deepseek/deepseek-v4.1-flash-1214 | compression | 115 | 1,176,559 | 181,096 | 13.3% | $0.119 |
| xiaomi/mimo-v2.6-flash | non-compression | 2,516 | 19,613,219 | 183,139,981 | 90.3% | $5.082 |
| xiaomi/mimo-v2.6-flash | compression | 204 | 1,900,591 | 412,158 | 17.8% | $0.571 |

The gap holds inside both models. It is not a model-mix artefact.

### 3.4 Per-session spread on 2026-12-26

The 319 compression calls of that day were spread over 27 sessions; the top four alone carried 161
(the full list is in `data/compression-sessions-2026-12-26.csv`):

| Session | Compression calls | Uncached input | Cache read | Hit share | Output | Est. cost |
|---|---:|---:|---:|---:|---:|---:|
| S01 | 53 | 482,623 | 84,224 | 14.9% | 405,364 | $0.052 |
| S02 | 37 | 517,745 | 34,816 | 6.3% | 249,618 | $0.142 |
| S03 | 37 | 452,853 | 81,016 | 15.2% | 202,443 | $0.114 |
| S04 | 34 | 357,769 | 53,888 | 13.1% | 271,232 | $0.035 |

Fifty-three compactions inside a single day in one session is the "too much, too early" pattern in
its purest form: each of them rewrote the same conversation again.

### 3.5 Counterfactual on the same rows

The compression requests moved **11,094,353** prompt tokens (uncached + cached). If they had been
served at the measured 91.3% cache-hit baseline of all calls, only **965,209** of those tokens
would have been paid at full price. They paid **9,992,796** - a factor of **10.4**, i.e.
9,027,587 uncached input tokens that a warm prefix would have avoided. This is arithmetic on the
measured token counts; it assumes the baseline hit rate is the right reference, which is exactly
what a compressor request structurally cannot have (section 4).

## 4. Why compression is cache-hostile

Three mechanisms, each documented in the agent's own source and documentation:

1. **Prefix matching.** Cache hits require the prefix to match. *"Adding or removing messages in the
   middle invalidates the cache for everything after"* (agent documentation, section "Cache-aware
   design patterns"). A compaction does exactly that: it replaces a range of messages with a
   summary. The same documentation notes the system-prompt breakpoint survives and the rolling
   window re-establishes caching within one or two turns - which is why the main chat still shows
   88-97% and does not collapse to zero.
2. **System-prompt rebuild.** `agent/system_prompt.py` builds the prompt once per session and
   rebuilds it *only* on context compression; the module docstring gives the reason: *"so the
   upstream prefix cache stays warm"*. Every compaction therefore also re-renders the volatile tier
   (skills index, memory, timestamp line) - a second change to the prefix.
3. **The summary is a one-shot request.** `is_one_shot_request()` in the cache module returns true
   for requests *"no later call can read back from cache: no tools, no assistant/tool turns, at most
   one user turn (compression summaries, titles, MoA synthesis). A marker there only buys a cache
   write ... that nothing ever reads."* Compression is named there explicitly.

So a compaction costs three times: it pays full price to read the region it summarises, it writes
the summary as output tokens, and the rewritten transcript is a cold prefix for the next turn.

## 5. Too early, too often - the arithmetic

Measured on 2026-12-26 (319 compression calls; raw sums and per-call averages in
`data/per-call-2026-12-26.csv`):

| | Compression call | Ordinary main-chat call |
|---|---:|---:|
| Prompt tokens per call | 11,506 | 77,286 |
| Output tokens per call | 6,278 | 2,152 |

The compressor is short and output-heavy; the ordinary turn is long and input-heavy. That is why a
compaction is cheap per call and expensive per event once the prefix has to be rebuilt.

Break-even illustration. One compaction of a `C`-token context costs `C * P_in` (the summariser
reads the region) plus `S * P_out` (the summary) plus `C_r * P_in` (the rewritten prefix is cold on
the next turn). Each following turn saves `(C - C_r) * P_cache_read`. Solve for the number of turns
that pays it back:

`turns = (C * P_in + S * P_out + C_r * P_in) / ((C - C_r) * P_cache_read)`

With `C = 64,000` (the configured trigger), `C_r = 12,800` (20% of `C`, the configured target
ratio), `S = 6,278` - computed with 6,300 (measured mean output per compression call, see
`data/per-call-2026-12-26.csv`), prices per 1M tokens:

| Price scenario | Input | Cache read | Output | Ratio | Break-even |
|---|---:|---:|---:|---:|---:|
| A: catalogue list price of a cheap model | 0.14 | 0.0028 | 0.28 | 50:1 | **87 turns** |
| B: conservative 4:1 on the cheap model | 0.14 | 0.035 | 0.28 | 4:1 | **7 turns** |

Scenario A is exact for `xiaomi/mimo-v2.6-flash` (catalogue price reproduces the recorded cost to
the last digit on that day's rows). Scenario B is the deliberately conservative floor: if a cached
read cost a quarter of a fresh input token instead of 1/50, the break-even shrinks to 7 turns. A
fit of the recorded deepseek costs gave a 4:1 ratio as well; it is not published as a scenario
because its per-row error is too large (37% mean relative error over 106 rows) to carry a day total.
The honest reading: **the break-even is between roughly seven and nearly ninety turns.** A session that
compacts every 10 to 30 turns never gets there, and every compaction before that point is a net
loss against simply carrying the cached context. The configuration that was measured
(`threshold_tokens: 64000`, `target_ratio: 0.20`) promises the opposite: with 5-8k tokens of new
content per turn, a long session reaches the next trigger within roughly ten turns.

## 6. What else moved the number

Attribution on 2026-12-26, from the same rows, split by session kind (main-chat sessions have ids
with the local prefix, delegated child sessions do not; `data/split-2026-12-26.csv`):

| Session kind | Calls | Hit share | Est. cost |
|---|---:|---:|---:|
| Local (main-chat) sessions | 2,859 | 90.5% | $3.43 |
| Delegated child sessions | 998 | 84.5% | $3.57 |

**The largest single driver of that day's cache drop was not compression - it was delegation.**
Each child session starts with a fresh prefix: it has to write its own cache and pays full price for
its system prompt before it ever gets a hit. Nearly 1,000 calls at 84.5% cost more than the
compressor's 714 calls over eight days.

A specialist bot profile that ran heavily that day is **not** a cache problem either: 913 calls,
95.0% hit share, $1.10 (`data/split-2026-12-26.csv`, third row - its own state database, not part
of the default-profile day total). It is volume, not cache.

So the honest statement is: compression is **the class with by far the lowest cache-hit share** (9.9% vs
92.1% span over eight days, in both models, on each of the seven full days) and it is **one of two**
prefix-rewriting
drivers; delegation is the other and was larger on the peak day. The two cannot be separated
cleanly in aggregated counters - a child session that compresses is counted once as child and once
as compression. Section 8 records that as a limit instead of hiding it.

Within-day hourly numbers on 2026-12-26 (all tasks, buckets by first-seen; all 18 hours with calls,
summing to the day's 3,857 calls and 319 compression calls; `data/hourly-2026-12-26.csv`):

| Hour | Calls | Hit share | Compression calls |
|---|---:|---:|---:|
| 00 | 86 | 93.6% | 0 |
| 01 | 534 | 91.8% | 37 |
| 03 | 6 | 99.9% | 0 |
| 04 | 10 | 93.2% | 0 |
| 05 | 45 | 88.0% | 4 |
| 06 | 2 | 100.0% | 0 |
| 08 | 6 | 74.6% | 0 |
| 11 | 815 | 94.8% | 8 |
| 12 | 43 | 54.1% | 34 |
| 14 | 139 | 90.9% | 0 |
| 15 | 141 | 92.0% | 13 |
| 16 | 226 | 92.1% | 10 |
| 17 | 209 | 84.4% | 24 |
| 18 | 490 | 82.5% | 27 |
| 19 | 142 | 86.2% | 60 |
| 21 | 779 | 85.1% | 87 |
| 22 | 32 | 89.5% | 0 |
| 23 | 152 | 86.3% | 15 |

The clearest hour is 12:00: 43 calls, 34 of them compression calls, 54.1% hit share. The busiest
hour, 11:00 (815 calls), sits at 94.8% with only 8 compression calls, and 21:00 combines 87
compression calls with 779 calls at 85.1% - consistent with delegation as well. Hour buckets come
from the first-seen time of aggregated rows, so they are indicative; treat this table as context,
not as evidence.

## 7. What was changed

- **Auto-compression off** in the local configuration: `compression.enabled: false`. The threshold
  (`threshold_tokens: 64000`) stays in the file but has no effect while the switch is off. New
  sessions pick up the setting; a running session keeps the old behaviour until it restarts.
- **Session cut by hand instead.** A short starter file (task, problems -> solutions, open items,
  and the last answer verbatim) opens the next session, the old transcript stays in the session
  list and can be resumed. That trades a lossy in-place rewrite for a deliberate boundary with a
  known, small prefix.
- **What the first 90 minutes look like:** 2026-12-27 00:00-01:30, 304 calls, 0 compression calls,
  97.6% hit share, $0.564. This is a partial day and includes the session that made the change -
  it is a reading, not a controlled before/after experiment.
- **The follow-up window.** Read from the same table on 2026-12-28 14:13 and starting where the
  90-minute reading ends (2026-12-27 01:30), about 37 hours:

  | Window | Calls | Uncached input | Cache read | Hit share | Output | Est. cost | Compression calls |
  |---|---:|---:|---:|---:|---:|---:|---:|
  | 2026-12-27 01:30-24:00 | 1,903 | 11,187,897 | 287,092,666 | **96.2%** | 1,765,849 | $4.93 | 0 |
  | 2026-12-28 00:00-14:13 | 1,233 | 4,962,808 | 280,034,176 | **98.3%** | 905,475 | $5.23 | 0 |
  | **Total** | **3,136** | **16,150,705** | **567,126,842** | **97.2%** | **2,671,324** | **$10.16** | **0** |

  Main chat 97.5% over 2,851 calls, delegated child sessions 94.2% over 311 calls; the window was
  100% `deepseek/deepseek-v4.1-flash-1214`. Raw values:
  `data/post-change-2026-12-28.csv`. What keeps this a reading rather than an experiment: the
  workload differs from the pre-change days (no delegation peak, 311 child calls in these 37 hours
  against 998 on the peak day 2026-12-26 alone), sessions are cut by hand instead of automatically,
  and rows are bucketed by `first_seen` - a call made after the switch from a session opened before
  it remains in the old bucket. The pre-change tables are a snapshot taken 2026-12-27; re-reading
  them from a live database later returns larger counts for the same buckets (the 00:00-01:30 slice
  already read 452 calls at the 2026-12-28 snapshot, not 304), which is why they are not
  recomputed.

![Prefix cache before and after compaction](diagrams/prefix-cache.svg)

## 8. Evidence status

| Claim | Basis in this repository | Strength |
|---|---|---|
| Compression calls have a far lower cache-hit share than other calls | `data/reference-classes.csv`, `data/daily.csv`, `data/by-model-2026-12-26.csv` | measured (8 days, two models) |
| Compression carries a disproportionate share of uncached input, output and cost | `data/reference-classes.csv` | measured |
| Compression moves prompt tokens 10.4x more often at full price than the baseline | arithmetic on `data/reference-classes.csv` | arithmetic, baseline-dependent |
| A compaction invalidates the cache behind the rewritten range | agent documentation section "Cache-aware design patterns" (quoted in section 4) | documented behaviour, not re-measured here |
| The system prompt is rebuilt only on compression | module docstring of the system-prompt builder (quoted in section 4) | source code statement |
| Compression requests are classified as one-shot / unreadable from cache | `is_one_shot_request` in the cache module (quoted in section 4) | source code statement |
| One compaction only pays back after 7 to 87 further turns | break-even formula in section 5 with two price scenarios | illustrative arithmetic, assumptions listed |
| Compression caused the drop in the day's overall hit share | section 6 | **not established** - delegation was larger that day |
| Turning auto-compression off improves the hit share | section 7: 90 minutes (304 calls) and a 37-hour window read on 2026-12-28 (3,136 calls, 0 compression calls, 97.2%) | weak (two readings, confounded: different workload, one model, first-seen buckets) |
| Compression lowers the cache-hit share in a randomized comparison | section 10, `data/rct-2026-12-28.csv` | measured (24 runs, 72.9% vs 92.0%, p < 0.00001) |
| Compression lowers session cost at the recorded price for this model (cache read 90% of input) | section 10, `data/rct-2026-12-28.csv`, `data/rct-price-sensitivity.csv` | measured for this workload, price-dependent |
| Compression lowers cost in general | section 10 sensitivity table | not claimed - at a 50:1 cache price the sign flips |
| Results generalise beyond this fleet | - | not claimed |

## 9. Reproduce it

The CSVs in `data/` are the complete dataset behind every table above (hit share, per-call
averages and break-even are arithmetic on them). To rebuild them from
a local agent state database, aggregate `session_model_usage` grouped by day and task class:

```sql
select strftime('%Y-%m-%d', first_seen, 'unixepoch', 'localtime') as day,
       sum(api_call_count)            as calls,
       sum(input_tokens)              as uncached_input,
       sum(cache_read_tokens)         as cache_read,
       round(100.0 * sum(cache_read_tokens) /
             (sum(input_tokens) + sum(cache_read_tokens)), 1) as hit_share_pct,
       sum(output_tokens)             as output,
       round(sum(estimated_cost_usd), 3) as cost_usd
from session_model_usage
where first_seen >= strftime('%s', '2026-12-20 00:00', 'utc')
  and first_seen <= strftime('%s', '2026-12-27 01:30', 'utc')
group by day
order by day;
```

Related reading in the same series: the prompt-caching and model-routing ADR in
`scopesfrank/ai-system-architecture`, which documents the cost side of the same mechanism (a 95.6%
cache hit rate and blended cost of $0.02 per 1M tokens over 30 days). This case study is its
counter-example: what the same cache looks like when a process keeps rewriting the prefix.

## 10. A randomized test: identical work, compression on and off

The before/after readings in section 7 are observations. To get a causal answer, the same work
was run 24 times on 2026-12-28 in fresh sessions, randomized between compression on and off.

**Design.** Unit: a fresh subagent session in the profile that holds the fleet's compression
history. Workload: a fixed audit of 12 English documentation files (661,107 bytes, about 165k
tokens), each read in full, with five deterministic counters per file and a short summary - the
same brief, the same files (pinned by sha256), the same model
(`deepseek/deepseek-v4.1-flash-1214`) every time. Arm A: `compression.enabled: true` with
`threshold_tokens: 64000` (the setting measured in section 3); arm B: `compression.enabled:
false`. 24 runs in 6 blocks of 4 with 2 A and 2 B each, arm order shuffled per block (seed
recorded). A run counts only if its output matches the expected values for the 12 files.

**Result.** All 24 valid runs produced correct answers; arm A showed 4-10 compression calls per
session, arm B none. One additional A run hit the iteration limit and produced no report; it is
listed as invalid and was repeated - its cost is counted in the sensitivity line below.

| Endpoint (per session) | A (compression on) | B (off) | Difference A - B [95% CI] |
|---|---:|---:|---:|
| Cost, USD | 0.0368 +/- 0.0124 | 0.0558 +/- 0.0114 | **-0.0190 [-0.0284; -0.0093]** (p = 0.0014) |
| Cache hit share | 72.9% +/- 6.3 | 92.0% +/- 1.6 | -19.1 points [-22.9; -15.5] (p < 0.00001) |
| Uncached input | 430,566 | 230,636 | +199,930 |
| Cache read | 1,280,427 | 2,775,136 | -1,494,709 |
| Output | 51,007 | 12,398 | +38,610 |
| API calls | 36.1 | 20.1 | +16.0 |
| Compression calls | 6.7 (4-10) | 0 | |

(mean +/- SD over 12 sessions per arm; CI bootstrap, p exact permutation test over all
assignments.)

**The direction is the opposite of the hypothesis.** Compression cost the session 34% less, not
more - even though the hit share collapsed exactly as section 3 describes, and even though the
session made 80% more API calls, four times the output tokens and 1.9 times the uncached input.

**Why.** Every compaction cuts the context to about a fifth. The saved cache reads are worth
more than the added uncached input and summary output - at this provider's cache price. The
recorded cost estimate prices a cache read at $0.018 per 1M tokens against $0.020 for fresh
input: a 10% discount, a ratio of 1.1:1. Cached tokens are therefore almost as expensive as
uncached ones, and the dominant driver is total prompt volume, not the hit rate. With the
catalogue prices used in the section 5 scenarios the same token counts flip the result:

| Cache-read price, $ per 1M (% of input price) | A cost | B cost | A - B |
|---|---:|---:|---:|
| 0.018 (90%) - recorded for this model | 0.0368 | 0.0558 | -34% |
| 0.00526 (26%) - break-even | 0.0204 | 0.0204 | 0% |
| 0.0028 (14%) - the 4:1 scenario of section 5 | 0.0173 | 0.0136 | +27% |
| 0.0004 (2%) - the 50:1 scenario of section 5 | 0.0142 | 0.0070 | +104% |

The causal statement this supports: at a shallow cache discount, in a bounded session with many
turns after the compaction, compaction pays for itself; at a steep cache discount it does not.
That is the arithmetic of section 5, measured instead of illustrated.

Counting the paid-but-unusable A run (0.0615 $) against the arm: cost per valid report is
0.0419 $ for A against 0.0558 $ for B (-25%); per attempt 0.0387 against 0.0558 (-31%,
p = 0.0039). Attrition was 1 of 13 A runs against 0 of 12 B runs.

**Limits.** One workload, one model, one threshold, subagent sessions (short-lived, 13-54 calls)
- not the long-lived main chat that produced the eight-day data. Cost is the client's estimate
from the provider's published price for the model. Whether compression saves or costs money in
a long-lived conversation with a human in the loop remains unmeasured.

**Naming note.** The desktop client labels the running compression "Summarizing thread"; the
manual `/compact` command drives the same compressor. Both are the single `compression` task
class in the accounting - there is no separate summarising call to look at.
