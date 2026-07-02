# SpecAI — the spec factory

Give it a raw product brief; it returns an **appreciating spec suite** — a binding truth tree
(vision · architecture · standards · component specs) plus an operating manual — from which any
capable AI can build, rebuild, and evolve the product. The factory's product is the suite,
never the code: code is downstream and disposable; the specs are the capital.

**Second generation.** Gen 1 (`ai-it`, 2025) was an 11-phase prompt pipeline that proved the
idea to L1 and stalled. This rebuild keeps its generality (any brief in) and its best ideas
(batched interrogation, consumer-driven contracts, the evals ladder, current-state preferences)
and replaces its machinery with the artifact discipline proven on a real-money product
(AI Cities, 2026): one truth tree, WHAT-not-HOW in both directions, the change rule, and
adversarial verification. Provenance and every salvage decision: `reference/salvage.md`.

## Use it

```
Read specs/start.md and follow it.    # then, in that session:
forge <path/to/brief.md>              # brief → delivered suite (4 phases, 3 human checkpoints)
eval L1                               # run a conformance rung
improve: <observation>                # change the factory itself (gated)
```

Any capable AI session is the runtime — the factory is plain English, harness-agnostic.

## The map

```
specs/                          the factory's own truth tree (binding)
  vision.md                     WHY — the problem, the value, the non-goals
  architecture.md               the constitution — pipeline, artifact model, 14 principles
  start.md                      the operating manual & dispatcher (start here to run it)
  standards/
    suite_standard.md           THE PRODUCT CONTRACT — what every delivered suite must be
    process_standard.md         the four phases: Interrogate → Synthesize → Draft → Verify
    verification_standard.md    the adversarial QA gate (suites and factory self-edits)
    verification/taxonomy.md    the defect patterns (the practice's only memory)
  evals/                        the conformance ladder (L1–L4) + the four acceptance briefs
NOTES.md                        the owner's decision ledger
owner_profile.md                the owner's standing defaults (stack, non-negotiables)
reference/                      non-normative provenance (salvage analysis)
workspace/runs/                 disposable: forge runs, eval builds
```

Rule of thumb: if it's in `specs/`, it's binding; if it's in `reference/`, it's history; if
it's in `workspace/`, it can be deleted and regenerated.

## Status

Genesis draft, 2026-07-01. Own Full-tier verification and the first L1 eval run pending —
see `NOTES.md`.
