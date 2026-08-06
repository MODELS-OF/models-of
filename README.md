# models-of / models-of

`models-of` is abstract class design space: the shared schema for how any
identity maps the 15-piece nonomino opinionated set (piece identity only --
which pieces exist and their fixed centroid, not spatial arrangement, which
is `maps-of`'s job) onto its own topics, GitHub accounts, orgs, or other
meaningful referents. **This repo holds no individual instance data.** Real
per-identity models belong in their own `models-of/<haecceity>` repo (e.g.
`models-of/ottopoet-thesean`) -- never here, matching the same discipline
already established for `cards-of/cards-of` and `decks-of/decks-of`.

This org (`MODELS-OF`) had zero repos when this was written (2026-08-06) --
there is no existing Qadence-side prior art to sense and follow here, unlike
`maps-of`/`cards-of`/`decks-of`. This repo and `models-of/ottopoet-thesean`
establish the pattern for the first time, in the same spirit those other
abstract-class repos were built in.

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
