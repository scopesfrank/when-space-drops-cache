# Security and redaction

This repository is a public snapshot of a case study. It was produced from a private system under
one rule: **no detail of the system under study or of its operator may identify a person, a machine,
a channel or a credential.** (The repository's own authorship is public by design: the LICENSE
copyright and the repository owner are the author's published identity, not the operator of the
reconstructed system.)

## What is deliberately excluded

- **Identity (of the system under study):** no operator name, no personal data, no account
  identifiers.
- **Content:** no prompts, no message text, no tool output, no summaries.
- **Environment:** no absolute filesystem paths, hostnames, usernames, or machine identifiers.
- **Channels and sessions:** no chat, channel, board, or session identifiers. Per-session rows use
  ranked labels (`S01`...`S12`), which carry no time or identity information.
- **Secrets:** no API keys, tokens, passwords, or any credential material.
- **Live data:** no runtime state, no event ids, no raw database rows.

Kept on purpose: model names (price and cache behaviour depend on them), task classes
(`compression`, main chat), date, and aggregate counters. Profile and bot names are not published.

## What is included, and why it is safe

- **Aggregate counters** (`data/`) that describe token volumes, cache reads, output and an
  estimated cost. They contain no content and no identifiers. Large integers carry a thousands
  separator as a quoted CSV field.
- **A hand-authored diagram** (self-contained SVG, no external references, no remote fonts, no
  scripts).
- **Documentation** that quotes the agent's own public documentation and source-code comments and
  otherwise describes mechanisms without reconstructing any private configuration.

## Controls on this repository

- A **secret scan** (gitleaks) runs on every push and pull request to the default branch.
- A **self-check** validates every SVG as well-formed XML, every JSON as valid, every CSV as
  rectangular and every local link target as existing (anchor fragments are not validated).
- The `.gitignore` blocks common sensitive binary types (`*.wav`, `*.glb`, `*.safetensors`, `*.mp4`,
  `*.db`) and local secret files.

## Reporting

If you believe something here still reveals identifying or sensitive information, please open an
issue (without pasting the detail) and it will be redacted.
