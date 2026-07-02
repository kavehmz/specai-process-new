# SpecAI — Process Standard

**Version:** 1.0 · **Status:** MANDATORY for every factory run. · **Companions:**
`suite_standard.md` (what the run produces — cited here, never restated),
`verification_standard.md` (the gate), `../start.md` (command routing into this process).

---

The factory runs **four phases**: Interrogate → Synthesize → Draft → Verify. The phase count is
constitutional (architecture §3); each phase below is defined by what it MUST accomplish and
what crosses its exit gate — the mechanics inside are the operating AI's judgment. The human
holds three fixed checkpoints; between them, the factory proceeds on defaults and never asks a
question the brief, the ledger, or these specs already answer.

## 1. Interrogate — from brief to committed intent

**Input:** the raw brief (any form: paragraphs, a PRD, a voice-note transcript, a napkin list)
+ `owner_profile.md` (the owner's standing cross-product defaults).
**Output:** the **intent record** + the **assessment**, both under `reference/` of the run;
the ledger seeded. **Exit gate: checkpoint 1** — the human confirms assessment and scope.

### 1.1 The assessment (binding)

Score the product 0–10 across five dimensions (evidence noted per score):

| Dimension | Anchors (score = the highest line that applies) |
|-----------|--------------------------------------------------|
| Technical (0–3) | 0 one component, simple logic · 1 several components, moderate logic · 2 distributed components, complex logic or real-time · 3 many components, hard algorithms, advanced patterns |
| Users & roles (0–2) | 0 single user type, no auth · 1 multiple user types OR auth required · 2 auth AND a role/permission model |
| Integration (0–2) | 0 standalone · 1 one or two external systems · 2 several external systems or complex external contracts |
| Compliance & money (0–2) | 0 none · 1 basic duties (data privacy, audit-trail expectations) · 2 real money paths or regulated data (financial, health) |
| Scale & performance (0–1) | 0 ordinary · 1 scale or latency is a stated product property |

The total drives everything downstream (architecture P9): question depth here, diverge width
(§2.2), suite depth (suite_standard §4), verification tier (verification_standard §3). The
human may override the score at checkpoint 1; the override is a ledger entry.

### 1.2 Interrogation rules (binding)

- **Read first, ask second.** Extract every answerable fact from the brief before composing
  any question; then consult the **owner profile** (`owner_profile.md` — standing defaults:
  stack, API style, non-negotiables); then the ledger. Only genuine gaps become questions.
  A profile default counts as an answered fact; a brief that contradicts the profile is a
  **critical** question, never a silent pick. Profile-sourced decisions that shape the product
  are restated at checkpoint 1, land in the suite's engineering-defaults section
  (suite_standard §2.1), and per-product overrides are ledger entries.
- **Batch, rank, and contextualize.** One batch (two for 8–10 products), each question ranked
  **critical** (blocks synthesis) / **important** (a wrong guess is expensive) / **minor**
  (proceed on a stated default). Every question states why it matters and offers options where
  options exist. Minor questions are statements of the default, not requests.
- **Hunt the brief's defects.** Contradictions, impossibilities, and unstated constraints are
  surfaced at this phase with recommendations — not discovered during Draft.
- **The open door.** Close the batch with one open prompt for anything the human wants pinned
  before design begins. (Answers are optional by construction.)
- **Everything lands in the ledger** as current-state entries (§5.2). Verbatim user words for
  decisions; no conversation transcripts.

### 1.3 The intent record

A short, non-normative document capturing: the product in one paragraph, in-scope / explicitly
out-of-scope, the users and what each must be able to do, hard constraints (regulatory, money,
platform), and the assessment with evidence. It is the verifiers' "what was asked for"
reference (they read it *before* the suite) and the run's contract with the human. It is a
record: after checkpoint 1 it changes only by human decision, logged in the ledger.

## 2. Synthesize — diverge, judge, converge

**Input:** intent record + ledger. **Output:** the chosen architecture (one candidate,
possibly blended), with the judge notes and all candidates archived as working materials.
**Exit gate: checkpoint 2** — the human converges.

### 2.1 Working materials (scratch with a purpose)

Before diverging, sketch the problem's invariant structure — the parts every candidate must
serve: a **domain sketch** (entities, relationships, ownership, consistency needs) and an
**actor/story sweep** (every user type and system actor; everything each must be able to do,
one line each, including operations/admin/failure paths). These are Draft's coverage
instruments (§3.3), not deliverables; they retire to `reference/` at delivery.

### 2.2 Diverge (binding)

Produce **N genuinely different candidate architectures** — N = 1 for score 0–3, 2 for 4–7,
3 for 8–10. Each candidate is a one-to-two-page shape:

- components and their boundaries; what each owns (data, decisions)
- the contracts between them, consumer-side first (architecture P5)
- trust, money, and risk seams where they exist — stated as seams, with what crosses them
- the operating model (who/what runs, observes, and retires the thing)
- what this candidate optimizes for, what it sacrifices, and its principal failure mode

Candidates must differ in **shape**, not adjectives — different decompositions, trust models,
or operating philosophies. Producing one architecture three ways is a process defect. At N=1,
the single candidate still states its road-not-taken in two sentences.

### 2.3 Judge and converge (binding)

Score each candidate against the intent record and vision-level criteria (fitness to stated
constraints; completeness of story coverage; simplicity proportional to the assessment;
evolvability under the change rule; risk surface). Then present to the human: candidates,
scores, and **one recommendation with reasoning** — a recommendation, never a menu dumped on
the owner. The human picks, blends, or redirects; the decision and its *why* land in the
ledger. Divergence after this point (a Draft discovery that breaks the chosen shape) reopens
checkpoint 2 — quietly drafting around a broken architecture is forbidden.

## 3. Draft — write the truth tree

**Input:** chosen architecture + working materials + ledger. **Output:** the suite per
`suite_standard.md`, self-QA'd. **Exit gate:** the self-QA record complete; handoff to Verify.

### 3.1 Order of authorship

Vision first (it is cheap and everything traces to it) → architecture (constitution,
principles, lifecycle stories) → product-level standards (the contracts ≥2 components share —
these are the hardest and most binding pages; write them before the components that cite them)
→ component specs → the operating manual last (it indexes everything).

### 3.2 Contract drafting is consumer-driven (binding)

For every contract, walk the consuming side first: what does the UI need from the API? this
component from that one? the operator from the ops surface? Accumulate the consumers'
requirements, harmonize overlaps, and only then pin the provider's contract. Every element of
every contract must name (or make obvious) its consumer; anything speculative is cut
(suite_standard §3.2).

Record the walk as the **contract walk table** — a named working material (one per suite):
contract × consumers × required capabilities. Mandatory at assessment 8–10, recommended below;
it is drafting memory and self-QA evidence, retires to the bundle's `reference/` with the
other materials, and is **never a verifier input** (verification_standard §2 rule 1) — the
lenses re-derive consumer coverage independently; the table is the drafter's memory, not the
judge's.

### 3.3 The coverage walk (binding)

Before self-QA concludes, walk **every line** of the actor/story sweep and the domain sketch
against the tree: each capability, surface, interaction, entity, and lifecycle names the spec
section that binds it. Unhomed line → the WHAT is missing → fix before Verify. The walk's
output is a coverage note in the run journal (evidence, not artifact). This is where gen-1's
stories earn their keep — as a checklist that then retires.

### 3.4 Self-QA (necessary, never sufficient)

The drafting session audits its own output against suite_standard §§2–6: structural rules,
style register, both P11 directions, boundary pinning, failure semantics, shipped governance.
Self-QA catches the cheap 90%; it satisfies no gate (verification_standard §2 rule 4). Its
record (what was checked, what was fixed) goes in the run journal.

## 4. Verify — the adversarial gate, then delivery

**Input:** the suite + the intent record. **Output:** a PASS verdict and the delivered handoff
bundle. **Exit gate: checkpoint 3** — the owner countersigns delivery.

1. The Lead requests verification at the assessed tier; **the Lead never dispatches its own
   verifiers** (the human does, or a standing QA role where one exists). Dispatch, lenses,
   independence rules, and the verdict format are `verification_standard.md`'s.
2. Findings return as blockers/majors/minors. The Lead fixes; the owner may instead accept a
   finding with a recorded reason. Re-runs use fresh verifiers on the affected lenses.
3. **PASS = zero open blockers and zero open majors.** Then assemble the handoff bundle
   (suite_standard §6), present the delivery summary (what exists, what was verified, what was
   accepted-with-reason, what the owner should decide next), and stop. The owner's commit is
   the countersign.

## 5. Working discipline (all phases)

### 5.1 The run journal

Every run keeps `workspace/runs/<product>/journal.md`: one line before each unit of work (what
and why), outcome after. Journal + tree state = resumability; any future session must continue
from a cold start. Process friction encountered during a run (ambiguity in these specs, a
missing seam) is journaled and proposed as a factory improvement at delivery (architecture
P14) — the improvement loop is part of the job.

### 5.2 The ledger convention (binding — and shipped into every suite)

Decisions are recorded as **current state, never history**: what the product/process should be
NOW, one entry per decision, with date and the owner's words where they decided. A new decision
that conflicts with an old one **replaces it** (git keeps history). Never accumulate directive
strata; never log conversational back-and-forth — only the settled outcome.

### 5.3 Nothing worth keeping stays uncommitted

Before a session ends or a checkout moves: journal, working materials, and draft trees are
committed to the run's working branch. Landing on `main` is the owner's act (their commit is a
countersign — checkpoints 1 and 3); everything else is the factory's duty to preserve. An
uncommitted tree is a lost tree.

### 5.4 Writing for the executor (binding on factory self-edits)

Every instruction added to this factory obeys architecture P10: patterns over domain examples
("consumer service calls provider service", never "trading calls accounts"); explicit context;
sequential clarity; state the default rather than asking. The acceptance question for any
process change: *will an AI executing this get it right without guessing?*

### 5.5 Model tier

Interrogate-assessment, Synthesize, Draft, and every verification run execute on the strongest
available model tier (architecture P13). If capacity forces a choice, the run pauses and the
human picks — the factory never silently downgrades judgment-bearing work.

## 6. Deliverables checklist (for this standard itself)

- [ ] `start.md` routes every command into these phases without restating them
- [ ] Checkpoints 1–3 are the only mandatory human touchpoints in a clean run
- [ ] A full L1 eval run executes phases 1–4 end-to-end from this document's text alone
- [ ] The ledger convention (§5.2) appears, adapted, in every delivered suite's governance
      (suite_standard §5.4)
- [ ] Journal + friction log demonstrably feed at least one factory improvement per eval cycle
