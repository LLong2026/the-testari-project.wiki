# The Testari Project

Results, logs and milestones from Testari, a deterministic gate that decides whether a
proposed action is allowed before the action runs.

This wiki is the short version. The repository holds the files:

- **[README](https://github.com/LLong2026/the-testari-project/blob/main/README.md)** — what is here and what is not
- **[Published records](https://github.com/LLong2026/the-testari-project/blob/main/INDEX.md)** — the DOIs
- **[Milestones](https://github.com/LLong2026/the-testari-project/blob/main/MILESTONES.md)**
- **[Sponsorship](Sponsorship)**

## What this project is

A model proposes. A gate decides. The decision is made by a small deterministic core, not by
another model, and every decision carries the hash of the rule it was made under, so a reader
can re-derive it years later instead of taking a vendor's word for it.

Three verdicts, and nothing else: **ALLOW**, **REFUSE**, **ASK_OWNER**.

## What this project is not

- Not a chatbot product.
- Not a claim that the system is safe in general.
- Not source code. The decision core is not published here.

## What you can check

| claim | how to check it |
|---|---|
| the gate refuses an out-of-scope origin | [seven adjudication cases](https://github.com/LLong2026/the-testari-project/blob/main/results/gate-fixtures.md) |
| a plan is decided before anything runs | [three recorded plan runs](https://github.com/LLong2026/the-testari-project/blob/main/results/plan-runs.md) |
| a receipt chain can fail when bytes change | [the tamper test](https://github.com/LLong2026/the-testari-project/blob/main/results/tamper.md) |
| what a decision carries, and what it costs | [the deployed endpoint](https://github.com/LLong2026/the-testari-project/blob/main/results/deployed-endpoint.md) |

Each page states its own limit next to its result. Where there is no denominator, no rate is
claimed.

