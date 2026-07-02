# Salvage analysis — what this rebuild keeps, drops, and imports

**Status:** non-normative provenance record. The `specs/` tree is the truth; this file explains
where it came from, so no future session relitigates these calls without knowing they were made.

**Lineage.** Generation 1 is `ai-it` (2025): ~17K lines of prompts orchestrating an 11-phase
SDLC pipeline (brief → PRD → domain → stories → architecture → APIs → service specs → backend →
frontend track → integration) on Roo custom modes, with a Level 1–11 modification router and
per-phase verification. It reliably produced L1 solutions and stalled below L3. The method donor
is **AI Cities** (`trading-game-specs-reborn`, 2026): a single-product spec suite whose working
discipline — one truth tree, WHAT-not-HOW, the change rule, adversarial verification — proved
out across a real money-path product. This project fuses the two: ai-it's *generality* (any
brief in) with AI Cities' *artifact discipline* (an appreciating suite out).

**The founding diagnosis** (agreed 2026-07-01): ai-it's structure largely compensated for
2025-era model weaknesses — context overflow → fresh subtasks per phase; hallucination →
per-phase checklist verification; weak judgment → rigid templates and complexity tiers. Models
crossed the threshold where judgment outperforms scaffolding, so the rebuild spends structure
only where it still pays: adversarial verification, human convergence, binding style.

---

## Decisions (D1–D16)

**D1 — Reborn, not renovated.** Fresh repo, fresh suite, salvage by decision — the same move as
`ai_trading_game` → `trading-game-specs-reborn`. Editing 17K lines in place would preserve the
disease with the patient.

**D2 — The factory's product is the suite, never the code.** Boundary: brief in → spec suite +
operating manual out. Building the product from the suite is downstream work (`develop`-style,
run by any capable builder AI) and doubles as the factory's acceptance test. The old pipeline's
backend/frontend/integration code phases are out of scope.

**D3 — One truth tree replaces the document cascade.** Gen-1 maintained PRD, domain model,
stories, architecture, API specs, and service specs as parallel artifacts kept consistent by an
11-level cascade router. The rebuild maintains exactly one binding tree (vision / architecture /
standards / component specs / operating manual). Domain models, story sweeps, and candidate
architectures are **working materials**: used during synthesis, archived under the delivered
suite's `reference/`, never maintained.

**D4 — The change rule replaces the modification router.** "If a better AI rebuilt this from
the specs alone, would this change be lost?" answers all eleven router levels: yes → the owning
spec changes first; no → downstream/code-only. The router's one durable insight —
*record current desired state, never history; replace conflicting directives* — survives as the
decision-ledger convention.

**D5 — Four phases replace eleven:** Interrogate → Synthesize → Draft → Verify. The phase count
is a constitution-level fact; adding a phase is an architecture change.

**D6 — Synthesize is diverge/converge with the human.** The genesis method AI Cities used but
never codified (its `studio.md` codified it for design only) becomes the factory's core: the AI
diverges into candidate architectures, judges them, and the human converges. This replaces
gen-1's single-shot architecture generation.

**D7 — Verification is adversarial, not confirmatory.** Gen-1 verify.md files confirmed section
presence. The rebuild imports the AI Cities verification standard: ephemeral fresh-context
verifiers, refute-"done" posture, lens set, PASS = zero open blockers/majors, a curated defect
taxonomy as the practice's only memory — plus one new lens the factory needs that AI Cities
didn't: **Buildability** (a fresh builder derives a build plan from the suite alone; anything it
must invent or ask is a finding).

**D8 — P11 in both directions is the quality bar.** Transcribed HOW is a defect (gen-1's
service specs dictated directory trees and code samples); omitted WHAT is equally a defect
(AI Cities learned this the hard way — grid compressed 1189→220 lines and lost features).
The rebuild-from-suite-alone test applies at authoring time, not only to edits.

**D9 — Complexity scoring survives, retargeted.** Gen-1's five dimensions (technical, users,
integration, compliance, scale; 0–10) were sound. The score no longer selects one of three PRD
templates; it scales suite depth, diverge width, question depth, and verification tier.
Proportionality is a principle, not a template picker.

**D10 — Consumer-driven contracts, generalized.** Gen-1's consumer-driven internal-API design
("consumers define what they need; providers implement accumulated requirements; no
speculation") generalizes to every contract in a drafted suite: UI → API, component → component,
operator → ops surface.

**D11 — Ship governance with the product.** Every delivered suite contains its own operating
manual carrying the change rule, spec-editing rules, verification practice, and decision-ledger
convention. This is what makes a delivered suite *appreciating* rather than a snapshot — and it
is the factory's answer to "who maintains the suite after handoff": the suite does.

**D12 — Harness-agnostic, plain-English manual.** No Roo modes, no "create a subtask with mode:
roo-arch" prose, no coupling to any orchestration product. Role separation (builder / verifier /
judge) is a principle; the mechanics belong to whatever harness runs the factory. Gen-1's
`.roomodes` and subtask choreography are dropped entirely.

**D13 — The evals ladder is the factory's conformance suite.** Gen-1's four projects (PDF
converter → task tracker → collaboration platform → trading platform) survive as acceptance
briefs. A factory release is gated on the ladder, and each rung's pass criterion is D2's
boundary: a fresh builder produces a working product from the generated suite alone.

**D14 — The AI-first design directive survives verbatim in spirit.** Patterns over
domain examples; explicit context over speculation; sequential clarity; "which approach will
work best for AI executing this?" as the test for every process change. (Gen-1 `improve.md` §
AI-First Design Directive — its most timeless page.)

**D15 — Dogfooding.** The factory is itself a spec suite in its own product shape (vision /
architecture / standards / start.md), governed by its own change rule and verification gate.
Its own genesis followed its own process: this rebuild's Interrogate and Synthesize happened in
founder conversation on 2026-07-01; this tree is the Draft; its Full-tier verification is the
Verify.

**D16 — Born independent.** The factory is a general product, not an AI Cities subsystem.
AI Cities is its method donor and first case study; nothing in the truth tree may depend on
AI Cities specifics.

---

## Salvage map (one line each)

**Kept from ai-it:** dispatcher entrypoint · batched questions + user-input checkpoints ·
preferences as current-state directives · complexity dimensions · consumer-driven contracts ·
evals ladder + L1–L4 capability framing · improve loop · role separation (as principle) ·
English style guide for public writing (tooling, not spec).

**Dropped from ai-it:** 11-phase pipeline · Levels 1–11 modification router · three PRD
templates · maintained intermediate artifacts (PRD/domain/stories/service specs as truth) ·
per-phase checklist verification · in-factory code generation · Roo mode coupling · phase
overviews + manifest (context machinery a strong model doesn't need) · self-review-as-second-run.

**Imported from AI Cities:** WHAT-not-HOW + omitted-WHAT-is-a-defect (P11 both directions) ·
the change rule · verification standard (independence rules, lenses, tiers, taxonomy, verdict
format) · binding spec style (glossary-first, worked examples as test cases, invariants, named
sections) · diverge/converge with the human · decision ledger (NOTES.md) · "nothing worth
keeping stays uncommitted" · ship-governance-with-the-product (generalizing its start.md).
