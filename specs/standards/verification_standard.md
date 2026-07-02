# SpecAI — Verification Standard

**Version:** 1.0 · **Status:** MANDATORY for every suite before delivery and for this factory's
own spec changes per §3. · **Doctrine:** separate the judge from the judging — verification
*runs* are ephemeral, fresh-context, and adversarial; the *practice* is standing, accountable,
and never judges content.

*(Adapted from the AI Cities verification standard v1.1, the donor practice that caught a real
blocker or major in every single use — including in its own authors' output. The adaptation:
targets here are spec suites, so the lens set gains Buildability and Completeness and drops
runtime-only lenses; a suite delivered at tier 8–10 instantiates a full practice of its own
inside the product — suite_standard §5.3.)*

---

Self-QA (process_standard §3.4) is necessary and runs first — it catches the cheap 90%. It is
not sufficient: a drafter's blind spots are **correlated** — the same misreading of the intent
produces both the gap and the self-check that passes it. This standard adds the independent
second pass.

## 1. Glossary

| Term | Meaning |
|------|---------|
| **Verifier** | An ephemeral, fresh-context AI session performing one run under one lens brief, then ending. |
| **Dispatcher** | Whoever briefs verifiers and assembles the verdict: the owning human at bootstrap; a standing QA role where one exists. Never the Lead that drafted. |
| **Lens** | One adversarial perspective a verifier is briefed with (§4). |
| **Finding** | `{where, severity: blocker|major|minor, issue, evidence, fix}` — located, evidenced, actionable. |
| **Acceptance** | A finding the owner explicitly chooses not to fix, recorded with reason. |
| **Verdict** | PASS / FAIL with the full findings record, one file per target per cycle, amended in place across re-runs. |
| **Taxonomy** | The curated catalog of defect patterns (`verification/taxonomy.md`) — the practice's only persistent memory. |

## 2. The independence rules (binding)

1. **Fresh context.** A verifier never sees the drafting conversation, the run journal, prior
   findings, or the Lead's claims — only: the **intent record and original brief**, the suite
   under review, its lens brief, and the taxonomy.
2. **Intent-first derivation.** The verifier reads the brief + intent record and derives its
   own expectation of what the suite must contain **before** opening the suite — then refutes
   the suite against its own expectations. The artifact must never teach the verifier what
   "correct" means.
3. **Adversarial posture.** The job is to refute "deliverable", not confirm it. Section
   presence is not evidence; a checklist-confirmation run is itself a defect (taxonomy #14).
   Praise is not a deliverable.
4. **Independent dispatch.** The Lead never orchestrates its own verifiers; self-dispatched
   verification satisfies no gate.
5. **Recompute, don't trust.** Every worked example is recomputed; every citation resolved;
   every pinned value cross-checked at each mention. For the Buildability lens, the build plan
   is actually derived (and at eval time, actually executed) — never assessed as "looks
   buildable".
6. **Proceed on defaults; pause only when truly blocked.** A run executes its full lens scope
   autonomously and pauses only for a real blocker (target unreachable, destructive action).
   The human checkpoint is the verdict countersign, not the setup.
7. **Re-runs are fresh.** Re-verification after fixes uses fresh verifiers on the affected
   lenses; they never see the prior report — its findings, resolutions, or the Lead's fix
   claims. Distilled learnings reach them only spec-side: the taxonomy and the lens briefs.

## 3. Tiers

| Tier | Applies to | Depth |
|------|-----------|-------|
| **Full** | delivered suites assessed 8–10 · any suite whose compliance & money dimension scores 2 (real money / regulated data) · changes to this factory's `standards/*` or `architecture.md` | panel of ≥3 fresh verifiers, distinct lenses, independent runs; Buildability mandatory |
| **Focused** | delivered suites assessed 4–7 · substantive factory spec edits below standards level | 1–2 verifiers; lenses targeted by the dispatcher (recorded in the verdict); Buildability mandatory for suites |
| **Exempt** | suites assessed 0–3 (self-QA + a single Buildability pass + owner review) · typo/clarity factory edits | no panel |

The Lead proposes the tier; the dispatcher confirms; disagreement escalates to the owner.
When in doubt, tier up. A change set verifies as one unit at the highest tier any touched
artifact triggers; cascaded edits verify together with the triggering change.

## 4. The lens set

Briefs for each lens live beside the taxonomy as the practice accumulates them; until then this
table is the brief. A recurring taxonomy pattern earns a lens.

| Lens | Hunts for |
|------|-----------|
| **Consistency / contract** | dangling citations · pinned-value drift between mentions · duplicate definitions of one fact · unversioned contract changes · cross-file contradictions |
| **Outcomes** | recompute every worked example from its formula · re-derive rules from their stated invariants · check every boundary (interval closure, rounding, tie-breaks, unknown enum values) is pinned and self-consistent |
| **Adversarial user / abuse** | money- and data-path holes · missing idempotency/failure semantics · what a hostile or careless user can do that no spec forbids · trust-boundary gaps |
| **Lifecycle / time** | birth, change, and retirement of every component covered · versioning + migration real · the suite's own governance operable (change rule, cascade graph, ledger actually usable) |
| **Altitude / style** | P11 both directions: transcribed HOW (suite_standard §3.2) *and* binding claims too vague to build from · register violations · filler |
| **Completeness** | independent sweep for omitted WHAT: derive actors/capabilities from brief + intent record alone, then hunt each in the tree · experience-led products: interactions enumerated as behavior (suite_standard §3.3) |
| **Buildability** *(the factory's own lens)* | a fresh builder derives a complete build plan — components, contracts, tests, acceptance — from the suite **alone**; every fact it must invent, every question it would need to ask, every ambiguity it must resolve by guessing is a finding at severity: would the guess produce a wrong product (blocker), drift/rework (major), or polish (minor). At eval time this lens builds for real (evals.md). |

## 5. Findings and the verdict

Severity: **blocker** = the suite would produce a wrong or contradictory product; **major** =
will cause drift or rework; **minor** = polish. **PASS requires zero open blockers and zero
open majors** — each fixed (with a fresh-verifier re-run of the catching lens reporting no
finding at that location) or owner-accepted with recorded reason. Minors may ride.

Verdict file: one per target per cycle, amended in place across re-runs — for a suite, in the
run's `workspace/runs/<product>/` and copied into the delivered bundle's `reference/`; for a
factory spec change, under `specs/standards/verification/verdicts/<date>-<target>.md`,
referenced from the landing commit message. Format:

```
target · version token · date · tier · dispatcher
  (version token: the suite's base-commit SHA + diff digest, or the spec's Version field)
per-lens runs: lens · run date · token verified
findings (full list, severities, evidence, fixes)
resolutions: fixed (reference + re-run evidence) | accepted (owner, reason) — per finding
verdict: PASS | FAIL   (the final report carries the token of the LAST verified state)
```

The fixed-determination rule is mechanical so the dispatcher never judges content: FIXED = fix
reference recorded AND a fresh re-run of the catching lens is silent at that location, matched
**by location**, never by re-judging. Ambiguity escalates to the owner.

## 6. The taxonomy

Home: `verification/taxonomy.md` — part of the appreciating factory suite, not any run. Entry
shape: `{pattern, where it bites, lens that catches it, real example}`. Findings are distilled
in after each cycle; stale entries pruned; every change is a reviewed commit. Verifiers receive
the taxonomy in their briefing — the deliberate exception to statelessness: **process knowledge
persists as a transparent artifact; run familiarity persists nowhere.**

## 7. Gates

1. **Delivery gate:** no suite is delivered without a PASS at its tier (suite_standard §7).
2. **Eval gate:** an evals rung passes only with the run's PASS *and* the executed-build
   criteria of `evals/evals.md`.
3. **Factory self-gate:** edits to this factory's `standards/*` or `architecture.md` require a
   Full-tier PASS before landing on main — the edit is prepared on a branch, verified as a
   diff, and the verdict committed and cited in the landing commit. **This standard applies to
   itself.** Records under `verification/` (verdicts, taxonomy) are gated by what they record;
   committing them triggers nothing further.

## 8. What this standard is not

- Not a replacement for self-QA — the drafter's audit runs first, always.
- Not the delivered product's QA — a suite at tier 8–10 instantiates its own practice inside
  the product (suite_standard §5.3); this standard gates the *suite*, that one gates the
  *product's builds*.
- Not a build harness — the Buildability lens derives (and at evals, executes) a build to judge
  the suite, then throws the build away. The code is evidence, never product.

## 9. Deliverables checklist

- [ ] Taxonomy seeded from gen-1 and donor-project history (`verification/taxonomy.md`)
- [ ] Dispatch briefing template at `verification/dispatch.md`, used from the genesis
      verification onward (it implements §2 and may never weaken it)
- [ ] Verdict directory + format in use from the first factory spec change onward
- [ ] Lens briefs split out of §4 into `verification/lenses/` once any lens accumulates
      seeded pitfalls of its own
- [ ] One rehearsed end-to-end cycle on a real suite (the L1 eval): dispatch → findings →
      fix/accept → countersigned PASS
