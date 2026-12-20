---
name: 3rdi
description: Use when a task depends on what a specific observer could lawfully know, see, or infer at a particular cut; when occurrence, availability, attention, and later relevance must stay separate; when comparing observers, audiences, locations, or decoders; or when guarding against hindsight leakage, retrocausality, receiver collapse, edge-birthday loss, or reinterpretation that overwrites prior projections.
---

# 3rdi

**See from somewhere without pretending it was everywhere.**

`3rdi` is a provenance-first projection organ. It compiles an observer-local view while leaving the witnessed field alone.

Hold one sentence through the run:

> **Occurrence is anchored. Availability changes. Attention moves. Relevance can grow. Causation does not rewrite itself.**

Never collapse:

```text
occurrence != availability != attention role != relevance
relevance != causation
carrier != formation hypothesis != decoder != projection
projection != source != authority
historical cut != current hindsight
actual future != anticipated future
visible != traversable != admitted
gate result != side effect
```

## Pick the smallest eye

| Mode | Use it for |
|---|---|
| `CUT` | One observer at one temporal/knowledge horizon |
| `PARALLAX` | Compare observers, cuts, audiences, locations, or decoders |
| `REINTERPRET` | Apply a new decoder without overwriting the old projection |
| `GATE` | Evaluate pure `pass | fail | unresolved` admission conditions |
| `LAB` | Try to break the projection with a hostile control |

Do **not** wake `3rdi` for ordinary summarization, a simple chronology, generic graph analysis, or to turn an attractive interpretation into evidence.

## Run the aperture

`LOCATE -> CUT -> DECODE -> GATE -> PROJECT -> PRESSURE -> RECEIPT`

1. **LOCATE** — name the owner question, source cut, observer/audience, `focus_at`, `known_at`, decoder constitution, and authority boundary.
2. **CUT** — keep occurrence time on occurrences and availability on exposure receipts. Historical mode forbids `known_at > focus_at`.
3. **DECODE** — preserve `CARRIER -> DECODER RECEIPT -> PROJECTION -> FORMATION TRACE`. A new decoder creates a descendant projection.
4. **GATE** — gates are pure predicates. A result never sends, writes, admits, or authorizes anything by itself.
5. **PROJECT** — emit only observer-visible content. Keep causal and relevance ledgers separate. Edge existence is not global edge availability.
6. **PRESSURE** — run the smallest control that could falsify the result: earlier cut, second observer, alternate decoder, shuffled chronology, frozen causal ledger, or metaphor removal.
7. **RECEIPT** — return the requested projection plus decisive cut coordinates, decoder receipts, causal/relevance results, gate states, hindsight/freshness notices, withheld categories, residual fog, and verification evidence.

If the task becomes subtle, read the [operator field guide](references/operator-field-guide.md). For break conditions use the [constitutional core](references/constitutional-core.md); for executable controls use the [hatch labs](references/labs.md); for structured output use the [receipt contract](references/receipt-contract.md); for invocation and misuse pressure cases use [operator evals](references/operator-evals.md).

## GlyphTrace sidecar

For a declared symbol carrier with candidate drawing histories, use the GlyphTrace foreign-domain sidecar. Formation is reconstructed motion, not carrier evidence; semantic interpretation must never back-propagate into formation assessment. The renderer consumes only a formation receipt.

```bash
python3 skills/3rdi/scripts/compile_glyph_formation.py FIELD.json --formation FORMATION_ID
python3 skills/3rdi/scripts/render_glyph_trace.py RECEIPT.json --output glyphtrace.html
```

## Executable floor

```bash
python3 skills/3rdi/scripts/compile_projection.py FIELD.json --cut CUT_ID
python3 skills/3rdi/scripts/run_labs.py --check
```

The bundled compiler is a reference implementation—not a production event store, permission system, numerical CRS engine, historical truth engine, or universal truth machine. Frontier fixtures and experiments belong behind repo-owned references rather than being copied into the entrypoint.

## Optional source-to-source codegen witness

When a task requires observing a deterministic code-writing transformation across distinct source/derived states, see [CODEGEN-COMMONS-001 observer bridge](../../research/CODEGEN-COMMONS-001-OBSERVER-BRIDGE.md). It points to ALEX's external technical-source catalog; it is not a new 3rdi kernel operation, proof of equivalence, or execution permission.
