# models-of / models-of

`models-of` is abstract class design space for **any** kind of model an
identity keeps of itself or its own equipment -- mental models, data
models, and (as of 2026-08-09) LLM/runtime models are all appropriate here.
The org's semantic scope was always this broad; the first schema built here
(`models-of.v0`, below) just happens to be one narrow instance of it -- the
nonomino-piece-to-topic mapping -- not the whole of what "model" means in
this namespace. Per the Org Lead directly: "The initial purpose was for
mental models/data models. All are appropriate as long as the right
disambiguation node is present."

**Disambiguation is mandatory, not optional, the moment a second schema
exists.** Each distinct kind of model gets its own `schemas/<kind>.v0.
schema.json` file with its own `"schema": "<kind>.v0"` constant, and its own
per-identity filename under `models-of/<haecceity>/` -- never a shared file
that two different schemas both write into. Schemas registered so far:

- `models-of.v0` -- nonomino-piece-to-topic mapping (below). Per-identity
  file: `model.json`.
- `llm-runtime-model.v0` -- local LLM runtime installs and downloaded model
  weight files (`schemas/llm-runtime-model.v0.schema.json`). Per-identity
  file: `llm-model.json`. Exists so "which models have I downloaded, and
  are they verified working" is a durable lookup, not a filesystem sweep
  repeated every time it's asked.
- `model-task-evaluation.v0` -- accumulating (harness, model, task) trial
  data for routing decisions between full-reasoning, lighter-subagent, and
  zero-quota-local compute tiers (`schemas/model-task-evaluation.v0.schema.
  json`). Per-identity file: `model-task-evaluation.json`. Modeled on a
  hiring manager's real interview notes, not a vendor benchmark: honest
  pass/partial/fail judgment per trial, `routing_conclusions` traceable
  back to specific `trial_id`s rather than asserted independently of them.

**This repo holds no individual instance data of any kind.** Real
per-identity models belong in their own `models-of/<haecceity>` repo (e.g.
`models-of/ottopoet-thesean`) -- never here, matching the same discipline
already established for `cards-of/cards-of` and `decks-of/decks-of`.

This org (`MODELS-OF`) had zero repos when this was first written
(2026-08-06) -- there was no existing Qadence-side prior art to sense and
follow here, unlike `maps-of`/`cards-of`/`decks-of`. This repo and
`models-of/ottopoet-thesean` established the pattern for the first time, in
the same spirit those other abstract-class repos were built in.

## `models-of.v0`: nonomino-piece-to-topic mapping

## What a model is

A model is a flat assignment: each of the 15 real pieces from the current
epoch's opinionated set (`bestiary-of/TDOTDH`, permutation indices) gets
paired with one real topic -- a GitHub org this identity actually belongs
to, the identity's own account, or another genuinely meaningful referent.
The fixed centroid piece (`#03` in the current AWG26 epoch) is naturally
suited to `topic_type: "self"` -- the one piece that is structurally
different from the other 14 in every arrangement, same as the identity
itself relative to everything it's a member of.

Deliberately **not** in scope here: spatial arrangement, coastline,
enclosure, or any other geometry -- that axis belongs entirely to
`maps-of`/`island-of`/`archipelago-of`. A model can exist and be complete
with zero arrangement decisions made.

## Path conventions

```text
models-of/<haecceity>/model.json
```

One repo per real identity, same pattern as `cards-of`/`decks-of`/`maps-of`.

## Groups: the release valve for overflow

A flat model runs out of room the moment an identity belongs to more real
topics than there are non-centroid pieces (14). `models-of/ottopoet-thesean`
hit exactly this in practice: 16 real org memberships, only 14 slots. Two
answers exist, and a model can mix them:

- **`topic_type: "reserved"`** -- a piece deliberately left open for a
  future individual topic, not filled with anything real yet. State why in
  `notes`.
- **`topic_type: "group"`** -- one piece stands in for a real cluster of
  topics too numerous to each get their own piece. The cluster's actual
  members are declared in the top-level `groups` object (name -> real
  members), never left implicit. This is the honest way to make more real
  topics fit, not a way to hide low-signal ones -- every real member must
  still appear somewhere, in a group's member list if not its own piece.

A future higher-order model (centroid = an identity, neighbors = *entire
groups* rather than individual topics) is exactly what a `group`-typed
assignment already describes at the model layer -- this schema doesn't need
a separate top-level construct for it, just the discipline of naming real
members instead of dropping them.

## Honesty requirements

- `ordering_rule` must state plainly how pieces got paired to topics. Do not
  imply a deeper meaning (chronological join order, importance ranking) than
  can actually be verified -- if the real join order isn't knowable, say so
  and use a disclosed, deterministic rule instead (alphabetical, etc.).
- `excluded_candidates` must list any real topic that was deliberately left
  out (not silently dropped) and why.
- Real per-identity data never leaks into this repo -- if it does, that's a
  bug here, not a second valid location for it, same standard as every
  other `*-of/*-of` abstract-class repo.
