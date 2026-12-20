# CODEGEN-COMMONS-001 — Observer-local codegen witness

**Class:** research bridge / no operator admission / no schema change.  
**Parent public-source packet:** [ALEX CODEGEN-COMMONS-001](https://github.com/the-static-collective/ALEX.2/tree/main/research/packets/CODEGEN-COMMONS-001).  
**Scope:** only tasks whose owning project requests a source-to-source code transformation comparison.

### What 3rdi may observe

- Original JS/TS file and its exact source SHA; the declared source knowledge cut.
- Candidate transformation policy and version, selected compiler/formatter versions, exact input/output digests.
- Observer-visible diagnostics, IR summaries, loss and refusal receipts.
- Node and Rust fixture outcomes at the declared observation cut.
- Candidate alternative lowering produced later, as a **descendant**, never a rewrite of the earlier observation.

### Separate ledgers

```text
source occurrence != retrieval availability != compiler observation
compiler observation != declared equivalence != admitted equivalence
one observer's output != another observer's evidence
derived Rust text != JavaScript's original meaning
new repair != prior run rewritten
```

**Small falsifier:** generate a deterministic Rust output from JS whose coercion, error, effect, or timing differs, then confirm that the 3rdi projection reports the disagreement without declaring equivalence. A new decoder cannot backdate that discovery into the earlier observer's knowledge.

This bridge imports no upstream code and grants no external execution or write authority. The ALEX packet is a *research pointer*, not 3rdi's constitutional source.
