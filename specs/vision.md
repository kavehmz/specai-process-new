# SpecAI — Vision

**What this document is:** the WHY. Every product-judgment call in the factory traces back
here. The factory's shape and contracts are governed by `architecture.md` and `standards/`; if a
question is "what is this for / what makes a good outcome," this document answers.

---

## 1. The problem

Two ways of building software with AI both fail at the same point: the artifact that survives.

**Vibe-coding** produces working code with no spec. Nobody can say what was built, so nothing
can be changed safely, and the work cannot be redone better when models improve. The code is the
only artifact, and it depreciates from the moment it exists.

**Spec-first pipelines** (this project's own first generation) produce a cascade of documents —
PRD, domain model, user stories, architecture, API specs, service specs — that must be kept
mutually consistent forever. The documents multiply, drift, and rot; maintaining the cascade
costs more than it returns. The process was the product, and the process depreciated too.

Meanwhile one artifact class has been demonstrated to *appreciate*: a compact tree of binding
English — contracts, invariants, formulas, named behaviors — plus an operating manual telling an
AI how to build and change the product from that tree alone. Each new model generation rebuilds
the same tree better. The specs gain value as models improve; everything else loses it.

Producing such a tree is today a craft. It happens in long, high-judgment conversations between
a founder and a frontier model, and the method lives nowhere. That is the gap.

## 2. What SpecAI is

**SpecAI is a spec factory: give it a raw product brief, and it returns an appreciating spec
suite — the binding truth tree plus the operating manual — from which any capable AI can build,
rebuild, and evolve the product.**

The factory's product is the suite. Never the code. Code is downstream, disposable, and
regenerated at will by whoever runs the suite's own manual; the factory proves buildability
(§5), then hands off.

## 3. Why now

- **Judgment crossed the threshold.** The first generation's eleven phases, rigid templates,
  and per-phase checks existed to compensate for weak models. Frontier models now carry the
  judgment; structure is only worth keeping where it still beats judgment — adversarial
  verification, human convergence points, and binding style.
- **The artifact discipline is proven.** A real-money product (AI Cities) ran for months on
  exactly this artifact shape: one truth tree, WHAT-not-HOW, a change rule, adversarial
  verification that caught a real blocker or major in every single use. The discipline works;
  it has just never been packaged as a general process.
- **Rebuild-better is real.** The same specs handed to a stronger model produce a better
  product. That converts specs from documentation into capital — but only if they are complete,
  binding, and self-governing. A factory that reliably produces that artifact class turns any
  product idea into capital.

## 4. Value proposition

> **A brief goes in. A suite comes out that a fresh AI can build the product from — alone,
> with nothing invented and nothing missing — and that governs its own evolution forever after.**

Three properties define a delivered suite, in priority order:

1. **Buildable alone.** A fresh-context builder AI, given only the suite, produces a working
   product. Anything it must invent or ask for is a factory defect. This is the acceptance
   test, not a slogan (`evals`).
2. **Complete in the WHAT, silent on the HOW.** Every capability, surface, interaction, rule,
   and boundary the product needs is bindingly stated; no implementation is transcribed. Both
   failures are defects of equal rank.
3. **Self-governing.** The suite ships with its own operating manual: the change rule,
   spec-editing rules, verification practice, and decision ledger. After handoff the suite
   maintains itself through whoever operates it; the factory is not a dependency.

## 5. The human's place

The factory is AI-operated with the human as **the brake, not the bottleneck**. The AI
interrogates, diverges, drafts, and verifies; the human decides at three fixed checkpoints —
confirming the assessment, converging on an architecture, and countersigning delivery. Between
checkpoints the factory does not wait, and it never asks a question the brief or the ledger
already answers. Depth of questioning scales with assessed complexity and risk: a weekend tool
gets minutes of the human's time; a money-path platform gets a real design dialogue.

## 6. Audience

- **Primary — AI-native founders and small teams**: people with product ideas who want the
  permanent asset to be the spec, so the implementation can be regenerated, re-platformed, or
  handed to a better model without loss.
- **Secondary — teams inheriting vibe-coded systems**: the factory's process also runs in
  reverse gear poorly; it is not a reverse-engineering tool, but its suite standard defines the
  target such a team should write toward.
- **Anti-persona — teams that want a code generator.** The factory will not emit their app; it
  emits the thing that makes every future app of theirs cheaper.

## 7. Success metrics

- **Ladder position**: highest evals rung (L1–L4) where a fresh builder produces a working
  product from a factory-made suite alone, with zero invented WHAT.
- **First-pass verification rate**: fraction of delivered suites that PASS Full-tier
  verification without a FAIL round.
- **Rebuild fidelity**: a second, independent builder rebuilds from the same suite; capability
  diff against the first build is empty (no WHAT was ambient in the first builder's head).
- **Human minutes per suite**, concentrated at the three checkpoints — falling over time while
  the metrics above hold.

## 8. Non-goals

1. **Code generation** — building from the suite is downstream work and an eval, not a product.
2. **Document production** — no artifact leaves the factory that is neither binding truth nor
   archived working material. If a document must be "kept in sync," it should not exist.
3. **Project management** — no tickets, sprints, estimates, or status theater.
4. **Harness tooling** — the factory is a plain-English operating manual any capable AI can
   run. Integrations with specific agent harnesses are welcome downstream, never load-bearing.
5. **Replacing the founder's judgment** — the factory widens the option space and sharpens the
   consequences; it does not choose what the product should be.
