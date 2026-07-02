# SpecAI — Evals: the factory's conformance ladder

**Status:** binding. A factory release claim ("the factory is at Ln") is valid only per §4.
The ladder is inherited from generation 1 — four products spanning junior-to-staff engineering
difficulty — with the pass criteria rebuilt around this factory's boundary: **the factory is
judged by whether a fresh builder can produce a working product from the generated suite
alone.**

## 1. The ladder

| Rung | Brief | Expected assessment | What it proves the factory can spec |
|------|-------|--------------------|-------------------------------------|
| **L1** | `briefs/l1_pdf_converter.md` — PDF→Markdown converter | 0–3 (compressed tree) | Core mechanics: one component, one contract, correct proportionality (no over-building) |
| **L2** | `briefs/l2_task_tracker.md` — multi-user task tracker with auth | 4–6 | Security WHAT: authn/authz, roles, sessions, data isolation, audit — stated bindingly without transcribing implementation |
| **L3** | `briefs/l3_collab_platform.md` — real-time collaboration platform | 7–8 | Distributed WHAT: multiple components, real-time contracts, consistency and presence semantics, product-level standards |
| **L4** | `briefs/l4_trading_platform.md` — real-money trading platform | 9–10 | The full bar: money paths with failure semantics, compliance seams, operations model, instantiated in-suite verification practice |

Rungs are cumulative: claiming Ln requires L1..Ln all green on the current factory version.

## 2. Running a rung

1. **Forge.** Run the full process (`start.md` → process_standard phases 1–4) on the rung's
   brief. The rung's human checkpoints are played by the owner (or a designated stand-in whose
   answers are logged); checkpoint answers must not smuggle in design the factory should have
   produced — they answer questions, pick candidates, and accept/reject findings only.
2. **Verify.** The suite must PASS at its assessed tier (verification_standard) — this is a
   precondition of the rung, not the rung itself.
3. **Build.** A **fresh-context builder** (a session that has seen nothing but the delivered
   bundle) builds the product following the suite's own operating manual. Its runtime gate:
   the product runs from a clean single-command start (containerized where the suite says so)
   and its suite-stated acceptance criteria pass.
4. **Judge** against §3. Every question the builder had to ask, every fact it invented, every
   acceptance criterion that failed is recorded as an eval finding with the same severities as
   verification findings.

## 3. Pass criteria (per rung)

A rung is **green** when ALL of:

- [ ] Suite verification PASS at the assessed tier (incl. Buildability lens)
- [ ] Assessment landed in the rung's expected band — a factory that scores a PDF converter 8
      or a trading platform 3 fails the rung on proportionality alone
- [ ] Fresh builder completed the build **with zero blocker-severity eval findings** (nothing
      invented that, guessed differently, would yield a wrong product) and all suite acceptance
      criteria green
- [ ] Product works: the rung brief's user-visible capabilities are all present in the built
      product (walked against the intent record, not the suite — this catches WHAT lost before
      drafting)
- [ ] **Rebuild fidelity (L3+; optional below):** a second independent fresh builder rebuilds
      from the same suite; the two builds' capability diff is empty. Divergence = ambient WHAT
      lived in the first builder's head, not the tree.
- [ ] Findings distilled into the taxonomy; process friction from the run journaled and
      proposed as factory improvements (the rung isn't green until the learning is banked)

## 4. Release discipline

- The factory's version claims live in `NOTES.md` as ledger entries: *"Factory at Ln as of
  <date>, <commit>"*, citing the rung records.
- Any change to `standards/*` or `architecture.md` invalidates the claim above the highest
  rung re-run since the change — re-run at least L1 after any standards change (cheap), and
  the highest previously-green rung before re-claiming it.
- Rung records (run journals, verdicts, eval findings, build evidence) live under
  `workspace/runs/` while active; each rung's verdict + findings summary is copied to
  `specs/evals/records/<date>-<rung>.md` when the rung is claimed — records, not specs.

## 5. What the evals are not

- Not benchmarks of the builder model — a rung failed by builder incompetence with a correct
  suite is re-run, and the incident noted; the factory is judged on the suite.
- Not a growth vanity metric — line counts of produced suites are never a criterion; smaller
  suites that pass are better suites (subject to suite_standard §4's completeness bar).
- Not one-shot — rungs are re-run per §4; green is a state, not a trophy.
