# SpecAI — Suite Standard

**Version:** 1.0 · **Status:** MANDATORY for every suite the factory delivers. · **Authority:**
this document is the product contract. If any other spec in this factory contradicts it, this
document wins. A suite that fails any MUST here is not deliverable, whatever else it does well.

---

This standard defines what the factory's product **is**: the required members of a delivered
suite, the binding style they are written in, the completeness bar they must clear, the
governance they must carry, and the handoff bundle they arrive in. It is written for two
readers: the factory AI drafting a suite, and the verifier refuting one.

## 1. Glossary

| Term | Meaning |
|------|---------|
| **Suite** | The complete deliverable: the truth tree + shipped governance + provenance bundle. |
| **Truth tree** | The binding spec files of the product: vision, architecture, standards, component specs, operating manual — maintained forever under the suite's own change rule. |
| **Operating manual** | The suite's `start.md`: how any capable AI builds, changes, verifies, and retires things in this product — the shipped governance (§5). |
| **Component spec** | The binding WHAT of one independently buildable part of the product. |
| **Standard (product-level)** | A cross-component contract inside a suite (wire protocols, shared invariants) — exists only when ≥2 components must agree on it. |
| **Working material** | Synthesis scratch (domain sketch, actor/story sweep, candidates) — archived in `reference/`, never maintained. |
| **Binding** | Verbatim-normative: a builder MUST reproduce it exactly (contracts, invariants, formulas, state machines, named copy, enumerated behaviors). |
| **Descriptive** | Guidance a builder MAY improve on (architecture rationale, known-good approaches, design notes). |
| **Experience-led** | A product/component whose user experience is the product (games, consumer apps, creative tools) — triggers §3.3. |

## 2. The truth tree

### 2.1 Required members and their duties

Every suite contains these members. At low complexity they may merge (§4), but every **duty**
below must have exactly one home, named in the suite's README or operating manual.

| Member | Duty (the WHAT it must carry) |
|--------|-------------------------------|
| **vision.md** | The WHY: problem, value proposition, audience + anti-persona, success metrics, explicit non-goals. Product-judgment calls in every other file must be traceable here. |
| **architecture.md** | The constitution: the system in one picture, the components and their boundaries, the principles no change may violate, money/data/trust flows where they exist, the **engineering defaults** where the owner has pinned a stack (from `owner_profile.md` or checkpoint answers — the one place HOW binds, as a product decision; §3.2), and the lifecycle stories that act as acceptance tests. |
| **standards/** | Product-level contracts binding across components: wire protocols with exact schemas, shared invariants, versioning + migration rules. Only when ≥2 components must agree; a single-component product has none. |
| **Component specs** (one per component) | The complete binding WHAT of that component: purpose, glossary, mechanics/behavior, every surface and interaction, contracts it exposes/consumes, risk & audit obligations, acceptance criteria, deliverables checklist. |
| **start.md** (operating manual) | Shipped governance per §5 + the builder's entrypoint: boot sequence (what to read for which target), command grammar, working discipline, Definition of Done. |
| **README.md** | Orientation: what the product is, the tree map, where truth lives, how to start. |

### 2.2 Structural rules (binding)

- **One truth tree.** No derived document (PRD, story list, domain model, roadmap) may exist as
  a maintained artifact. Working materials are archived read-only in `reference/`.
- **Single home per fact.** Every pinned value, formula, schema, and named behavior has exactly
  one defining location; every other mention cites it. Two definitions of one fact — even
  agreeing ones — are a defect (they will drift).
- **Citations resolve.** Every cross-reference names a real file/section. A suite with dangling
  citations FAILs the Consistency lens.
- **Versioned contracts.** Any spec whose consumers are code (wire schemas, formulas that
  settle money, public formats) carries a version, and changes to it require a version bump +
  migration note in the same document.
- **Mirror rule shipped.** The suite states where implementations live relative to specs
  (e.g. `specs/<path>` ↔ `workspace/<path>`) so the change rule has a floor to stand on.

## 3. Binding style

### 3.1 The register

- **Glossary-first.** Every spec defines its domain terms before using them. The test: an AI
  developer with zero domain knowledge can build from the spec alone.
- **Contracts verbatim, implementation descriptive.** Schemas, invariants, formulas, state
  machines, error semantics, and named copy are exact and marked as binding. Implementation
  guidance is explicitly descriptive ("one known-good approach") or absent.
- **Worked examples as test cases.** Every formula and every non-trivial rule carries at least
  one worked example with exact inputs and outputs — written to be recomputed by a verifier,
  and reused by the builder as tests.
- **Behavioral invariants, not bug diaries.** Rules are stated as what MUST always hold, not as
  narratives of what once went wrong. (Provenance may live in a non-normative note.)
- **Boundaries pinned.** Every interval, threshold, rounding, tie-break, and enum states its
  edge behavior (open/closed, half-away-from-zero, unknown-value handling). A builder forced to
  guess a boundary is a defect.
- **Failure semantics on critical paths.** Any operation whose double-execution or loss costs
  money or data states its idempotency, retry, and unresolved-state behavior explicitly.
- **Required sections.** Every component spec ends with: **Risk & Audit** (what can go wrong,
  what must be traceable), **Acceptance criteria** (observable, testable), and a **Deliverables
  checklist** (the component's Definition of Done).

### 3.2 What a suite MUST NOT contain

- Transcribed implementation: directory trees, code samples as normative content, library
  choices stated as requirements, class/CSS names, pixel values, timing constants for
  aesthetics. (A named engineering-defaults section MAY pin a stack as a *product decision*;
  everything else HOW is the builder's.)
- Filler: motivational prose, restated context, summaries of other sections, anything a reader
  could delete without losing a fact or an obligation.
- Speculative capability: any contract, endpoint, or feature with no consumer traceable to the
  vision or another component (architecture P5).

### 3.3 Experience-led products (binding addition)

For experience-led products/components, **interaction design is binding WHAT**: the spec
enumerates every surface, control, state, and key interaction as behavior — including motion
and feedback laws where the feel is the product — never as pixels, colors, or class names, and
never as a single impressionistic paragraph. A rebuild losing an interaction the product is
meant to have is a completeness defect (§4) of the same rank as a wrong formula.

## 4. The completeness bar

**The rebuild test applies at authoring time.** For every capability, surface, rule, and
behavior the product is meant to have, ask: *would a fresh builder, given this suite alone,
produce it?* If not, the WHAT is missing and the suite is incomplete — regardless of how clean
what exists is. Conciseness is never the goal.

**Coverage is demonstrated, not asserted.** Before a suite goes to verification, the factory
walks its working materials — every actor, every story, every entity, every lifecycle — and
confirms each has a binding home in the tree. The walk's output (a coverage note in the run
journal) is evidence for the Draft phase's self-QA; the working materials then retire to
`reference/`.

**Proportionality (assessment → suite depth).** The Interrogate assessment (0–10) scales the
tree's shape — never the bar above:

| Score | Expected shape |
|-------|----------------|
| 0–3 | Compressed tree: one product spec carrying vision + architecture duties inline, plus a micro operating manual. As few as 2–3 files. No standards/. |
| 4–7 | Full tree, small: vision, architecture, 1–4 component specs, operating manual. standards/ only if a real cross-component contract exists. |
| 8–10 | Full tree: all members, product-level standards with versioned wire contracts, per-component agent/ops obligations where the product is operated, verification practice instantiated inside the suite. |

Over-building a 0–3 product into an 8–10 tree is a defect (architecture P9) with the same rank
as under-building.

## 5. Shipped governance (what makes the suite self-governing)

Every suite's operating manual MUST carry, adapted to the product's scale:

1. **The change rule**, verbatim in spirit: *"If a better AI rebuilt this from the specs alone,
   would this change be lost?"* — yes → spec first (owner confirms); no → code-only.
2. **Spec-editing rules**: read vision first; propose files + cascade before editing; the
   suite's cascade graph (which files' changes ripple where); version-bump rule for contracts.
3. **A verification practice** proportional to tier: at 8–10, a full instantiation of
   adversarial verification (independence rules, tiers, PASS bar); at 4–7, a lightweight
   independent-review gate for standards/money-path changes; at 0–3, at minimum the
   self-QA + owner-review rule.
4. **The decision-ledger convention**: decisions recorded as current state, replacing
   conflicts; ledger file named and located.
5. **The builder's entrypoint**: boot sequence (read order per target), the build command
   grammar (`develop <target>`-equivalent), working discipline (journal, nothing worth keeping
   stays uncommitted), and the Definition of Done including the product's own acceptance gates.

A suite whose evolution requires the factory is defective (architecture P11).

## 6. The handoff bundle

A delivery is a directory (or repository) containing:

```
<product>/
  specs/            ← the truth tree (§2)
  README.md
  NOTES.md          ← the ledger, seeded with every genesis decision (current-state form)
  reference/        ← provenance, read-only: the original brief · the intent record ·
                      the assessment · candidate architectures + judge notes ·
                      working materials (domain sketch, story sweep, contract walk table,
                      coverage walk) · the factory verification verdict
  workspace/        ← empty, with the mirror rule stated (implementations land here)
```

Provenance is a record, never truth: nothing in `reference/` may be needed to build the
product. If a builder would need it, its content belongs in the tree.

## 7. Acceptance (when a suite is deliverable)

A suite is deliverable when ALL of:

- [ ] Every §2 member present (or §4-merged with duties homed); structural rules hold
- [ ] Style audit clean: no §3.2 violations; §3.1 register throughout; §3.3 where applicable
- [ ] Coverage walk completed and recorded; no known WHAT gaps
- [ ] Shipped governance complete per §5 at the assessed tier
- [ ] Handoff bundle complete per §6
- [ ] **Verification PASS** at the assessed tier (verification_standard) — including the
      Buildability lens: a fresh builder derived a complete build plan from the suite alone,
      and every question it could not answer from the tree has been resolved or owner-accepted
- [ ] The owner countersigned (checkpoint 3; the commit is the countersign)

## 8. Deliverables checklist (for this standard itself)

- [ ] Factory phases produce suites in exactly this shape (process_standard cites, never
      restates, this contract)
- [ ] Verifier lens briefs test against this document's MUSTs (verification_standard §4)
- [ ] Evals judge produced suites against §7 (evals.md)
- [ ] A worked example of a delivered 0–3-tier suite exists in `workspace/runs/` after the
      first L1 eval, serving as the reference rendering of this contract
