# product-instructions-document

A skill that captures business rules and non-obvious decisions baked into recently-written code into a durable `pid/` folder — the **post-hoc inverse of a PRD**.

## Why

A PRD is written *before* development. With agents and vibe-coding, requirements are often discovered *during or after* implementation. The rules end up buried in code: idempotency handling, rate limits, state-mapping for already-deleted resources, counting semantics, time windows. Code review catches bugs; PID captures the rules so future developers and agents don't silently violate them.

## What it does

When you finish writing or generating code that contains durable, non-obvious rules, the skill:

1. Applies a **future-coupling gate** — only writes a PID if the rule is something future code could realistically violate. Standard practice (UUIDs, JSON bodies, Express middleware) does not qualify.
2. Classifies the rule as **product** (PM/CS would care) or **technical** (only developers care).
3. Writes a short, declarative file under `pid/product/` or `pid/technical/`, following a strict template (`Context`, `Policy`, `Scope` — each at most two sentences, no code blocks).
4. Regenerates `pid/README.md` via the bundled `scripts/build_readme.py` so the index never drifts.

## Folder structure

```
pid/
├── README.md          # generated index — do not hand-edit
├── product/           # business behavior, user-facing rules
│   └── NNN-slug.md
└── technical/         # runtime invariants, operational constraints
    └── NNN-slug.md
```

## What does NOT belong in PID

- Architecture rationale (ADR's job)
- Standard practice (universal, not project-specific)
- API contracts (OpenAPI's job)
- Setup/build/env vars (README's job)
- Speculative or aspirational rules — PID records what *is*, not what *might be*

## Triggering

The skill triggers proactively when you describe code you just finished, shipped, or generated that contains rules a future dev could violate. It also triggers on any mention of "PID" or explicit asks to capture as policy.

For best results, finish a non-trivial code change and describe what it does — including any rate limits, quotas, idempotency rules, state transitions, time windows, or error mappings.

## Installation

Install via the marketplace this plugin is published in.
