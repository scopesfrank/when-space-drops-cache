# Disclaimer

This repository is a **sanitized engineering case study**. It describes a measured cost effect of
automatic context compression in a long-running agent fleet - with every identifying detail
removed.

What this is:

- An anonymized reconstruction of one observation (compression calls barely hit the prompt cache
  and rewrite the prefix it depends on), backed by aggregate counters and the arithmetic that
  follows from them.
- A documentation piece: mechanisms are quoted from the agent's own documentation and source
  comments where a claim is about documented behaviour; everything else is measured from the data
  files in `data/`.
- A set of comparison values, not a benchmark. One operator, one fleet, eight days, two main
  models.

What this is **not**:

- Not the production system. No production code, no live configuration, no runtime state.
- No raw data. No prompts, no message content, no session identifiers, no file paths, no account or
  credential material appear anywhere in this repository.
- Not a compliance certification.
- Not a general statement that compression is wrong. It quantifies when compaction does not pay for
  itself, and states where the data cannot separate it from other prefix-rewriting effects
  (delegated child sessions).

If you are reading this as portfolio material: the interesting part is the measurement discipline -
a like-for-like baseline (same source, same window, same definition, same model) before drawing a
conclusion, and an evidence-status table that marks what is not established.
