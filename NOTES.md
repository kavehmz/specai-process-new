# NOTES — decision ledger (SpecAI)

The owner's record of what was decided, where it landed, and what's open. **Current state, not
history** — a new decision replaces its conflicting predecessor; git keeps the past. A record,
not a spec: the `specs/` tree wins.

## Genesis (2026-07-01)

**Decision (Kaveh).** Renew the 2025 `ai-it` project as a second-generation spec factory:
fresh repo, salvage-by-decision, modernized on the AI Cities working discipline — while
staying what it was: a general factory, any brief in.

Pinned at genesis (full reasoning: `reference/salvage.md`, D1–D16):

- **Boundary:** the product is the suite + operating manual; code only inside
  verification/evals as evidence. (D2)
- **Shape:** one truth tree; four phases (Interrogate → Synthesize → Draft → Verify); three
  human checkpoints; the change rule instead of the Level 1–11 router. (D3–D5)
- **Method:** diverge/converge with the human as the codified genesis process; adversarial
  fresh-context verification with a Buildability lens; P11 in both directions as the quality
  bar. (D6–D8)
- **Kept from gen 1:** complexity assessment (retargeted to scale depth/tier), consumer-driven
  contracts (generalized), current-state ledger convention, the L1–L4 evals ladder as the
  factory's conformance suite, the AI-first instruction directive. (D9, D10, D13, D14)
- **Independence:** born a general product; AI Cities is method donor and first case study,
  never a dependency. (D16)
- Drafted tree: `specs/` (vision, architecture, start, suite/process/verification standards,
  taxonomy seeded with 17 patterns, evals + 4 briefs). Drafted by Fable 5; Interrogate and
  Synthesize for this genesis happened in founder conversation same day (dogfooding, D15).

## Amendments A1–A2 (2026-07-02)

**Decision (Kaveh).** Restore two gen-1 mechanisms the genesis draft had dropped or left
implicit:

- **A1 — Owner profile.** `owner_profile.md` at root: the owner's standing cross-product
  defaults (stack, API style, non-negotiables). Interrogate consults it before composing any
  question; a brief↔profile contradiction is a critical question; pinned stack lands in each
  suite's engineering-defaults section; per-product overrides are ledger entries. (Restores
  gen-1's `workspace_preferences.md` two-tier hierarchy.) Landed: process_standard §1,
  suite_standard §2.1, architecture §5 layout, `owner_profile.md` seeded with the AI Cities
  engineering defaults.
- **A2 — Contract walk table.** The consumer-driven walk now produces a named working material
  (contract × consumers × required capabilities), mandatory at assessment 8–10; drafting memory
  and self-QA evidence, archived to the bundle's `reference/`, never a verifier input.
  (Restores gen-1's consumer-annotation/requirements-matrix mechanism, demoted from maintained
  truth to working material.) Landed: process_standard §3.2, suite_standard §6.

Both amendments ride the pending genesis Full-tier verification (open item 1).

## Amendment A3 (2026-07-02)

**Decision (Kaveh).** Three operability additions:

- **`reforge` command** (start.md §2) — closes the gap where architecture §6's "a suite
  returns" lifecycle story had no operational entry point; caught in self-audit as a
  Consistency-lens defect.
- **`CLAUDE.md`** at root — Claude Code session boot, oriented to process-modification work
  (running the factory remains an explicit `start.md` invocation Kaveh types). Non-normative
  harness convenience.
- **Verifier dispatch briefing template** at `specs/standards/verification/dispatch.md`,
  cited in verification_standard §9 — makes the owner's verifier dispatch mechanical; it
  implements §2 and may never weaken it.

Rides the pending genesis verification with A1–A2.

## Amendment A4 (2026-07-02)

**Decision (Kaveh).** Final pre-verification self-audit: three findings fixed, plus
housekeeping and the dispatch package.

- **Assessment anchors pinned** per score level (process_standard §1.1) — the rubric was our
  own taxonomy #9 (unpinned boundary) applied to ourselves; score boundaries are
  decision-bearing (3→4 changes suite shape, 7→8 changes verification tier).
- **Full-tier trigger recalibrated** (verification_standard §3): compliance & money must
  score **2** (real money / regulated data); the previous ≥1 forced a 3-verifier panel onto
  any app with basic data-privacy duties, defeating proportionality (P9).
- **Artifact-model contradiction resolved** (architecture §2): Record split into immutable
  provenance (verdicts, intent records, briefs) vs current-state records (ledger, owner
  profile — updated by replacement, git as history); "append-only" had contradicted §5.2.
- **Housekeeping:** `workspace/README.md` (mirror rule), `verdicts/README.md`, `.gitignore`,
  frontier-tier line in the dispatch checklist.
- **Genesis dispatch package** at `workspace/genesis-verification/`: 7 pre-filled lens
  briefings (Buildability adapted to Operability for the process target) + owner runbook;
  the owner stamps the commit SHA and dispatches — prepared by the Lead, dispatched by the
  owner, per the independence rules.

Self-audit is not verification; all of A1–A4 ride the genesis Full-tier gate (open item 1).

## Open items

1. **Self-verification.** The genesis tree needs its own Full-tier verification
   (verification_standard §7.3 applies to itself) before the factory makes any release claim.
   Kaveh dispatches.
2. **First L1 eval** (`eval L1`, PDF-converter brief) — the first end-to-end proof; also
   produces the reference rendering of a 0–3-tier suite (suite_standard §8).
3. **Naming.** "SpecAI" is the working name from the repo; confirm or rebrand before anything
   public.
4. **Gen-1 archive.** `../ai-it` stays untouched as the gen-1 record; decide later whether to
   mark its README as superseded with a pointer here.
