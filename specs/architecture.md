# SpecAI — Architecture

**Status:** Authoritative. Every spec in this repository must be consistent with this document.
**Audience:** the AI operating the factory, AI spec editors, and the humans who direct them.

This document defines the factory's shape: the pipeline, the artifact model, the principles no
change may violate, and the roles. It deliberately does not restate the phase mechanics
(`standards/process_standard.md`), the product contract (`standards/suite_standard.md`), or the
QA gate (`standards/verification_standard.md`).

---

## 1. The factory in one picture

```
                                  HUMAN (the brake)
              checkpoint 1              checkpoint 2                  checkpoint 3
           confirm assessment       converge on architecture       countersign delivery
                  ▲                         ▲                             ▲
                  │                         │                             │
 brief ──▶ [ INTERROGATE ] ──▶ [ SYNTHESIZE ] ──▶ [ DRAFT ] ──▶ [ VERIFY ] ──▶ delivered suite
           intent record        diverge N candidates   truth tree     adversarial      (self-
           complexity 0–10      → judge → converge     in binding     fresh-context     governing)
           batched questions    with the human         style          panel → PASS
                  │                         │                │
                  └────────── working materials ────────────┘
                  (domain sketch, actor/story sweep, candidates)
                        → archived in the suite's reference/
                          used for coverage, never maintained
```

Two contracts bind the picture together:

- **`standards/suite_standard.md`** — the product contract: what every delivered suite MUST
  contain, in what style, at what completeness, with what shipped governance. It is the wire
  truth of this factory; if any other spec contradicts it, it wins.
- **`standards/process_standard.md`** — the operating contract: what each of the four phases
  must accomplish, the checkpoints, and the working discipline.

`standards/verification_standard.md` gates both: suites before delivery, and this factory's own
spec changes before they land.

## 2. The artifact model

Everything the factory touches is one of exactly three kinds:

| Kind | Examples | Lifecycle |
|------|----------|-----------|
| **Truth** | the delivered suite's vision, architecture, standards, component specs, operating manual | Maintained forever, under the suite's own change rule. The only appreciating artifact. |
| **Working material** | domain/entity sketches, actor & story sweeps, candidate architectures, judge notes | Created in Synthesize/Draft, spent as coverage checklists, archived read-only under the delivered suite's `reference/`. Never updated after delivery. |
| **Record** | immutable provenance: verification verdicts, intent records, original briefs — and current-state records: the decision ledger, the owner profile | Provenance never changes once written. Current-state records update **by replacement** (process_standard §5.2), with git as their history. Neither kind is ever a second source of truth. |

The gen-1 failure mode this model exists to prevent: a *derived* document (a PRD, a story list,
a domain model) treated as truth and maintained in parallel with the specs it derives from. If
two artifacts can disagree, exactly one of them is truth and the other is a working material or
a record — or a defect.

## 3. The principles (non-negotiable)

Any proposed change that violates one of these must be rejected or escalated to the owner.

1. **The suite is the product; code is downstream.** The factory boundary is a delivered spec
   suite + operating manual. Nothing in the factory generates product code except the
   Buildability verification and the evals, which build in order to judge.
2. **WHAT-not-HOW, both directions.** Wire contracts, invariants, formulas, state machines, and
   named copy in a suite are verbatim and binding; implementation is the builder's. Transcribed
   HOW is a defect — **and so is omitted WHAT**: if rebuilding from the suite alone would lose a
   capability, surface, interaction, or behavior the product is meant to have, the suite is
   incomplete. Completeness of the WHAT is the goal; conciseness never is.
3. **One truth tree.** Per product, one binding tree; no derived artifact is maintained (§2).
4. **The change rule.** *"If a better AI rebuilt this from the specs alone, would this change be
   lost?"* Yes → the owning spec changes first, with the owner's confirmation. No → downstream
   or code-only. This governs the factory's own specs and is shipped into every suite.
5. **Contracts are consumer-defined.** Every contract in a drafted suite — UI→API,
   component→component, operator→ops — is derived from what its consumers actually need, walked
   from the consuming side. A provider capability with no consumer is speculation and a defect.
6. **Separate the judge from the judging.** Verification runs are ephemeral, fresh-context, and
   adversarial; the practice is standing and accountable and never judges content. The defect
   taxonomy is the practice's only memory. No self-dispatched verification satisfies a gate.
7. **AI diverges; the human converges.** Genesis-shaping decisions are made by the human
   choosing among genuine alternatives the AI generated and judged — never by the AI silently
   committing to its first architecture, and never by the human having to invent options.
8. **Current state, not history.** Decisions and directives are recorded as the state the
   product should be in NOW; a conflicting new decision replaces the old one. History lives in
   git and the ledger's dates, not in accumulated directive strata.
9. **Proportionality by assessed complexity.** One assessment (Interrogate) scales everything:
   question depth, diverge width, suite depth, verification tier. The factory must be as cheap
   for a weekend tool as it is rigorous for a money-path platform — over-process is a defect
   with the same rank as under-process.
10. **AI-first process design.** Every instruction in this factory is written for an AI
    executor: patterns over domain examples, explicit context over speculation, no ambiguity a
    reader must resolve by guessing. The test for any process change: *which formulation will
    the executing AI get right?*
11. **Ship governance with the product.** Every delivered suite carries its own operating
    manual: change rule, spec-editing rules, verification practice, decision-ledger convention,
    and a builder entrypoint. A suite that needs the factory after handoff is defective.
12. **Harness-agnostic.** The factory is plain English executable by any capable AI session.
    Role separation is a principle; subtask mechanics, agent products, and mode systems are the
    operator's choice and never load-bearing.
13. **Judgment-bearing work runs at the frontier.** Synthesis, drafting, and verification run
    on the strongest available model tier; a weaker model passing a verdict is worse than a
    delayed verdict. Capacity pressure is escalated to the human, never silently absorbed.
14. **The factory improves itself.** Every run feeds the taxonomy and the ledger; process
    friction is recorded and proposed as spec changes. The two appreciating assets are this
    suite and the verification taxonomy. This document's own changes gate through Full-tier
    verification (P6, verification_standard).

Beyond the numbered principles, four **named doctrines** recur across the suite:

- **Diverge, then converge with the human** (process_standard §2) — the genesis method.
- **Separate the judge from the judging** (verification_standard) — the QA method.
- **Current state, not history** (ledger convention, everywhere) — the memory method.
- **Patterns over examples** (P10; process_standard §5) — the instruction method.

## 4. Roles

| Role | Carried by | Duties | Never does |
|------|-----------|--------|------------|
| **Lead** | the session running the factory | Owns judgment end-to-end: interrogation, synthesis, drafting, integration of any delegated work. Presents candidates and recommendations to the human. | Dispatch its own verifiers; countersign its own delivery. |
| **Verifier** | ephemeral fresh-context sessions | One adversarial run against the suite per its lens brief; findings with evidence and fixes; then ends. | See the Lead's conversation, journal, or prior findings; carry memory between runs. |
| **Builder (eval)** | ephemeral fresh-context session | Build the product from the delivered suite alone (Buildability lens / evals). Every question it would need to ask is recorded as a finding. | Receive anything beyond the suite and its own tooling. |
| **Human (owner)** | the founder/operator | Checkpoints 1–3; accepts or rejects findings; owns the ledger's decisions; commits (a commit is a countersign). | Get asked questions the brief, ledger, or specs already answer. |

## 5. Repository layout (this factory)

```
specs/                          ← THE TRUTH TREE of the factory itself (binding)
  vision.md                     ← the WHY
  architecture.md               ← this file: the constitution
  start.md                      ← the operating manual & dispatcher
  standards/
    suite_standard.md           ← the product contract (most binding)
    process_standard.md         ← the four phases + working discipline
    verification_standard.md    ← the QA gate (suites and factory spec changes)
    verification/
      taxonomy.md               ← the defect patterns (the practice's only memory)
      dispatch.md               ← the verifier briefing template (how the owner spawns a run)
      verdicts/                 ← PASS records for factory spec changes
  evals/
    evals.md                    ← the conformance ladder (L1–L4)
    briefs/                     ← the four acceptance briefs
NOTES.md                        ← the owner's decision ledger (record, not spec)
owner_profile.md                ← the owner's standing cross-product defaults (stack,
                                  non-negotiables) — current-state, consulted at Interrogate
CLAUDE.md                       ← Claude Code session boot (harness convenience; non-normative)
README.md                       ← orientation
reference/                      ← non-normative provenance (salvage analysis, gen-1 pointers)
workspace/                      ← DISPOSABLE: factory runs (produced suites, eval builds)
  runs/<product>/               ← one directory per forge run; the delivered suite lives here
                                  until handed off to its own repository
```

**Mirror rule:** `specs/` is permanent and binding; `workspace/` is throwaway — any run must be
reproducible from `specs/` + the brief + the ledger.

## 6. Lifecycle stories (the architecture's acceptance tests)

**A suite is born.** `forge <brief>` runs Interrogate (assessment + intent record; checkpoint 1)
→ Synthesize (candidates; checkpoint 2) → Draft (truth tree per suite_standard) → Verify
(Full/Focused per tier; fix or owner-accept every blocker/major) → delivery (checkpoint 3:
the owner's commit). Working materials land in the suite's `reference/`; the ledger records
every decision as current state.

**A suite lives.** Post-handoff, the suite's own operating manual governs it: its builders build
from it, its change rule routes its modifications, its verification practice gates its
standards. The factory is not in the loop.

**A suite returns.** If a delivered product's owner brings a suite back for major rework
(a re-architecture, a pivot), the factory treats the existing suite as the brief's ground truth
and re-enters at Synthesize — never by patching drafts around an architecture the human hasn't
re-converged on.

**The factory changes.** A change to `standards/*` or this file requires a Full-tier PASS
before landing (verification_standard); other spec edits tier per the standard. The salvage
record (`reference/salvage.md`) is never edited to fit new decisions — new decisions go to the
ledger and the specs.
