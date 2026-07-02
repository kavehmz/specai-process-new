# Defect taxonomy — the verification practice's only memory

Curated catalog of what actually goes wrong in spec suites. Entry shape:
`{pattern · where it bites · lens · real example}`. Verifiers receive this file in every
briefing; findings are distilled in after each cycle; stale entries are pruned. Seeded from
generation-1 (`ai-it`) and the donor project (AI Cities), whose examples are real.

| # | Pattern | Where it bites | Lens | Real example |
|---|---------|----------------|------|--------------|
| 1 | **Transcribed HOW** — directory trees, code samples, library choices, class names stated as normative | component specs, "service spec" style documents | Altitude/style | gen-1 service.md mandated directory structures and code snippets per service |
| 2 | **Omitted WHAT** — a capability/surface/interaction the product needs, absent from the tree; rebuild would lose it | experience-led products; "concise" rewrites | Completeness, Buildability | AI Cities grid spec compressed 1189→220 lines; a spec-faithful build shipped missing player features |
| 3 | **Worked example asserted, never recomputed** — arithmetic in an example doesn't follow from the formula | pricing/settlement sections, any formula | Outcomes | AI Cities digitsync EV pinned 3.5% where exact recomputation gave 3.49% |
| 4 | **Pinned-value drift** — one fact defined in two places, values diverged | version headers, thresholds cited across files | Consistency | AI Cities platform standard body at v5.1 while its header said 5.0 for 19 days |
| 5 | **Unversioned contract change** — wire schema/settling formula edited without bump + migration note | product-level standards | Consistency, Lifecycle | donor-project comms change set that "forgot the header bump" |
| 6 | **Undefined term in a binding rule** — a formula references a quantity no spec defines | risk rules, limits | Outcomes, Buildability | AI Cities `reserve_multiple`: "liquid balance headroom" undefined; builds guessed Σ(player balances) |
| 7 | **Colliding contract routes/names** — two meanings share one shape; disambiguation left to luck | endpoint tables, event names | Consistency, Adversarial | `/api/contracts/{id}` vs `/api/contracts/{player_id}` distinguishable only by id format |
| 8 | **Missing failure semantics on a critical path** — retry/timeout/unresolved behavior unstated where double-execution or loss costs money/data | money movements, external calls | Adversarial | donor project had to pin FAILED-only-after-reconciling-read to prevent blind-refund double-credit |
| 9 | **Unpinned boundary** — interval closure, rounding, tie-break, or unknown-enum handling left to the builder's guess | tier tables, thresholds, enums | Outcomes | AI Cities grid tier caps: behavior at exactly P=2% / 0.1% undefined until pinned left-closed |
| 10 | **Governance not shipped** — suite lacks change rule / editing rules / verification practice / ledger; can't evolve without its factory | operating manuals | Lifecycle | gen-1 outputs: preferences existed, but no self-governing manual shipped with the product |
| 11 | **Impressionistic UX** — experience-led surface described in one mood paragraph instead of enumerated surfaces/controls/interactions | games, consumer UIs | Completeness | AI Cities pre-enrichment product specs; four QA layers passed motion bugs the spec never bound |
| 12 | **Speculative provider capability** — contract element with no traceable consumer | internal APIs, "future-proof" endpoints | Consistency, Altitude | gen-1's own consumer-driven rule existed precisely because speculative APIs kept appearing |
| 13 | **Derived document maintained as truth** — a PRD/story list/domain model kept "in sync" with the tree | any suite with legacy artifacts | Lifecycle, Altitude | gen-1's 11-artifact cascade; the Level 1–11 router existed to service this defect |
| 14 | **Checklist-confirmation verification** — verifier confirms sections exist instead of refuting content | verification practice itself | (dispatcher audit) | gen-1 verify.md files: "Are all required sections present?" passed suites that couldn't build |
| 15 | **Missing glossary / assumed domain knowledge** — binding text uses domain terms the tree never defines | specs written by domain-fluent authors | Buildability | donor project made glossary-first mandatory after builds mis-read undefined trading terms |
| 16 | **Cross-file cascade not re-read** — an edit lands without re-checking the files that cite the edited fact | any multi-file tree | Consistency | donor project's spec-editing rule ("re-read cascade targets in the same session") exists from repeated instances |
| 17 | **Silent scope loss at checkpoint** — human converged on shape A; drafts quietly embody A′ | Synthesize→Draft seam | Completeness (vs intent record) | gen-1 history: "confident but slightly off documents; corrections arrived after generation" |
