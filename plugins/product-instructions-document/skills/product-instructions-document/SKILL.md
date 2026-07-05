---
name: product-instructions-document
description: Use this skill to capture business rules and non-obvious decisions baked into recently-written code into a durable `pid/` folder (Product Instructions Document — post-hoc inverse of PRD). Trigger when a user describes code they just finished, shipped, built, generated, or completed ("방금", "끝냄", "만들었어", "shipped", "just finished") containing rate limits, quotas, lockouts, idempotency, retry/dedup, webhooks, state machines, cancel/refund/cooldown windows, cascade-delete, status codes for already-deleted/cancelled resources, counting semantics, or time boundaries. Trigger on any mention of "PID" or asks to record as policy ("정책", "ground truth", "팀이 참조", "남기고 싶어", "어디다 둘지", "기록해줘", "where should this live", "capture as a rule"). Trigger proactively when shipped code embeds rules a future dev or agent could silently violate. Skip refactors, perf tuning, lint/test/build config, pre-implementation PRDs, ADR architecture comparisons, and bug investigations that don't yield a captured rule.
---

# PID — Product Instructions Document

## What PID is

A PRD is written *before* development to specify requirements. PID is the inverse: **post-hoc** capture of rules that emerged *during or after* coding. With agents and vibe-coding, requirements are discovered while implementing — PID captures them so they don't disappear into the code.

PID lives in `pid/` at the project root. Each policy is one short file. The audience is both humans (PM, future devs) and agents (as selective context when writing related code).

## What belongs in PID

PID stores **durable, reusable rules** that future code can violate. Three categories:

1. **Runtime invariants** — facts that must hold while the system runs.
   - Sessions expire 30 minutes after last access.
   - Generated images are cached for 1 hour.
2. **Operational constraints** — rules driven by external systems, integrations, or recovery semantics.
   - Stripe refund calls require an idempotency key per order.
   - Webhook handlers must be retry-safe.
3. **Business behavior** — user-facing rules and edge-case decisions.
   - Free users get 10 generations per month, pro users unlimited.
   - Already-cancelled orders return 200 (not 4xx) to keep clients idempotent.

## What does NOT belong in PID

- **Architecture rationale** ("Redis chosen for sessions") → ADR's job, not PID.
- **Standard practice** (UUIDs for IDs, namespaced keys, JSON for HTTP bodies) → universal, not project-specific knowledge.
- **API contracts** (the exact HTTP status code of an endpoint, schema fields) → OpenAPI / schema files. PID may describe *why and when* a status is used, but not enumerate codes.
- **Code-derivable facts** (file layout, function names, syntax-level patterns) → reading the code answers these.
- **Setup, build, env vars** → README / CLAUDE.md.
- **Speculative rules** — PID records what *is*, not what *might be*.

If a candidate fits one of the above better, route it there.

**Refactors are a nuance, not a blanket skip.** A refactor that leaves behavioral rules unchanged yields no PID. But if a refactor *establishes a new invariant* future code can violate — e.g. "register the card in both places or it silently breaks" — that invariant is capturable. The trigger is the new rule, not the refactor itself.

## The future-coupling gate

Before writing a PID, ask:

> If a future developer or agent didn't know this, would they likely write code that **violates** it?

If no — skip it. The signal that something belongs in PID is *future coupling*: code written later will silently get this wrong without the rule being surfaced. This gate exists because the failure mode of PID is not "missed entries" — it is **noise that drowns out the high-signal rules**. A PID folder of 50 entries where 10 matter is worse than one with 10 entries that all matter.

Examples:
- "Sessions expire after 30 minutes" — passes. Future code touching session lifetime can break this.
- "Sessions stored under `sess:` prefix" — fails. Trivial standard practice; future code reading sessions won't get it wrong because they'd use the same module.
- "Stripe refund must use idempotency key per order" — passes. Future refund code without this will double-charge users.
- "User IDs are UUIDs" — fails. Universal practice; not a project-specific invariant.

## Folder structure

```
pid/
├── README.md          # Generated index — do not hand-edit
├── product/           # Business behavior, user-facing rules
│   └── NNN-slug.md    # P-001-order-cancel-window.md
└── technical/         # Runtime invariants, operational constraints
    └── NNN-slug.md    # T-001-stripe-refund-idempotency.md
```

**Classification rule**: Classify by **who can act on the rule**, not by whether its effect is visible. If PM, customer support, or a non-developer would need to know this rule, it goes in `product/`. Otherwise `technical/`. Internal runtime behavior with user-visible effects (e.g., session timeout) usually goes in `product/` because support fields questions about it — but a rule only a developer can honor (e.g. "keep the value inside the card payload") stays in `technical/` even when violating it is user-visible. The user-facing *effect* of that rule ("users never see which variant they got") may separately warrant its own `product/` entry written at product abstraction.

Numbering is independent per folder. Frontmatter IDs use prefix: `P-001`, `T-001`.

## Categories that are easy to miss

These show up repeatedly in real code but rarely make it into documentation. Watch for them when reviewing your work — and concretely, **scan every `try/catch`, every conditional that branches on prior state, and every counter increment**. Those three constructs are where the easy-to-miss rules hide.

- **State-mapping decisions** — "already-cancelled order returns 200, not 4xx", "deleted user lookups return null instead of throwing". These encode idempotency contracts that callers depend on. *Found by*: branches like `if (order.status === 'cancelled') return ...`.
- **Error-mapping decisions** — when a specific external error is caught and translated to a specific outcome, the *translation* is policy. *Found by*: try/catch blocks that inspect error type/code and choose a response. Example shape: "Stripe idempotency conflicts on the same key are surfaced to the caller as a conflict, not a generic 5xx" — capture the rule, not the literal code.
- **Counting / quota semantics** — "failed generations still count toward quota" vs. "only successful ones count". *Found by*: where exactly the counter increments — before the work, on success only, on commit. The position of the increment IS the policy.
- **Concurrency or ordering rules** — "newer events override older ones by timestamp", "first-write-wins on conflicts".
- **Time / boundary rules** — "monthly counters reset at 00:00 UTC on the 1st", "the 24h window is from `paidAt`, not `orderedAt`".

## Workflow

1. **Identify candidates** in the change you just made or reviewed. For each candidate, state the gate question and your yes/no *before writing anything* — "Would a future dev or agent violate this without the rule? → yes / no." A candidate that isn't gated on the record does not get a file.
2. **Check existing PIDs.** Read `pid/README.md` if it exists. If a related entry exists, decide: update, supersede, or new file (see next section).
3. **Classify** (product vs technical) and pick the next number in that folder.
4. **Write the file** using the template below. Use the current system date for `discovered`.
5. **Regenerate the README**: the script lives in *this skill's* `scripts/` directory, not in the project. Invoke the skill's copy and pass the project's `pid/` path explicitly to avoid any cwd ambiguity: `python <skill-dir>/scripts/build_readme.py <project>/pid`. (With no argument it falls back to `./pid` relative to the current directory.) Do not hand-edit README.md, since it drifts.
6. **Tell the user** what you captured and where, in one or two sentences.

If `pid/` doesn't exist, create it on first use.

## Update vs. supersede vs. new file

When a related rule already exists:

- **Wording clarification, no behavior change** → edit the file in place. Same id, same status.
- **Semantic behavior change** (the rule itself moved) → mark old as `status: superseded`, add `superseded_by: P-007`, write a new file with the current rule. Preserves history that code can't reconstruct.
- **Orthogonal extension** (e.g., 24h base window plus a separate 48h premium-tier window) → write a separate file. Two rules that hold simultaneously belong in two files.

## File template

Filename is `NNN-slug.md` — e.g. `001-order-cancel-window.md`. Do **not** put the `P-` / `T-` prefix in the filename; the prefix belongs only in the frontmatter `id` field. The folder (`product/` vs `technical/`) already disambiguates the namespace, so a filename prefix is redundant noise.

```markdown
---
id: P-001            # or T-001
title: Order cancellation allowed within 24 hours of payment
status: active       # active | superseded
discovered: 2026-05-08
---

## Context
The situation, naming the concrete failure this rule prevents.

## Policy
One or two declarative sentences — the rule, not the deliberation.

## Scope
Where this applies.
```

A filled example (technical entry) — note how Context names the failure, Policy carries a navigational anchor, and every section stays one to two sentences:

```markdown
---
id: T-002
title: The chosen layout variant never leaves the card payload
status: active
discovered: 2026-07-05
---

## Context
Which layout a card renders is A/B-tested; earlier the user-facing assistant read that value and narrated "this variant is compare, so…" straight to the user.

## Policy
Card data-fetch tools shape their result through one function (`shape_card_result`); the chosen variant lives only inside `card_data`, never at the response top level or in a prose answer.

## Scope
Every card data-fetch tool. New tools must route through the same function.
```

## Abstraction level

PID describes **intent**, not implementation. Specific identifiers, formats, and library calls drift; the underlying rule does not. Translate down one level when writing:

- ❌ "Idempotency key must be `refund_order_<orderId>`" → too specific; the format will change.
- ✅ "Stripe refund calls use a stable per-order idempotency key so retries resolve to a single refund."

- ❌ "Session keys are stored under `sess:` prefix in Redis."
- ✅ Either skip (standard practice, no future coupling) or, if the prefix is part of a contract with another system, "Session keys live in a dedicated namespace shared with `<that system>`."

If the abstract version is too vague to be useful, the rule may be implementation detail rather than policy — skip it.

**Navigational anchors are the exception.** Naming the stable module, function, or config file a reader should open (e.g. "routed through `shape_card_result`", "registered in both `CARD_TYPES` and `CARD_SERVERS`") is encouraged — that is *where to verify the rule*, not a drift-prone format. Avoid volatile specifics (key formats, literal string values), not the names that let a future reader find and confirm the code.

## Writing rules

These exist because PID's value is being **fast to write, fast to scan, trusted as ground truth**. Long prose erodes all three.

- **Short, declarative sentences.** Each section is one or two sentences. If you need more, you probably have two policies — split them.
- **Self-containment test — the floor beneath brevity.** A reader with no access to the originating conversation must be able to (a) understand the rule and (b) know where in the code to verify it. Terseness that fails either test has cut too far. Brevity serves fast scanning, not obscurity; naming the failure it prevents (Context) and the code that enforces it (an anchor) is what keeps a one-line rule legible months later.
- **State, don't explain.** "Sessions expire after 30 minutes" — not "we decided to expire sessions because we considered several options...". Context is the *situation*, not the *deliberation*.
- **No code blocks, SQL, schemas, or diagrams.** Inline backticks for short identifiers are fine; fenced blocks are not. The discipline of describing a rule without showing code forces the right level of abstraction.
- **No alternatives-considered or pros/cons.** That's an RFC's job.
- **Title is a full declarative sentence stating the rule.** "Order cancellation allowed within 24 hours of payment" — not "Cancellation policy". The title alone should answer what the rule is.
- **One abstraction level per file.** Don't mix product-level wording ("after the user's last authenticated request") with implementation-level wording ("every read refreshes the TTL") in the same Policy section. Pick the level the audience for that folder cares about and stay there. If both levels matter, they are two different rules.
- **Truthfulness — describe what the code does, not what you wish it did.** PID is post-hoc: it records the rule the code currently enforces. Do not generalize beyond what is implemented (e.g., don't write "the limit is per-user, not per-API-key" if the code only keys on `userId` and never sees an API key — that's an aspirational rule, not a captured one). If a stronger rule should be true but isn't enforced yet, that belongs in a TODO or a real PRD, not in PID.
- **README is generated, never hand-edited.** Use the script. The README starts with a `<!-- generated -->` marker; if you find yourself editing inside it, stop and re-run the script instead.

## Bundled script

`scripts/build_readme.py` (in this skill's directory, not the project's) regenerates `pid/README.md` by reading the frontmatter (`id`, `title`, `status`) of every file in `pid/product/` and `pid/technical/`. It resolves the `pid/` folder from its first argument, falling back to `./pid` under the current directory — so pass `<project>/pid` explicitly. Run it after creating, updating, or superseding any PID file. Treat README as a cache, not a source of truth — if it drifts, regenerate.
