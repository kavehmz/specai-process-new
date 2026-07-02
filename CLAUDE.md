# CLAUDE.md — Working context for SpecAI (the spec factory)

You are picking up an in-flight collaboration between **Kaveh** (founder/owner) and a prior
Claude session. **Default purpose of a session in this repo: working ON the factory** —
reviewing, modifying, enhancing the process itself. Running the factory on a product idea is
always an explicit invocation Kaveh types himself (`Read specs/start.md and follow it.
forge <brief>`); don't start a run because a conversation drifted near one.

## What this repo is

The second-generation spec factory: a harness-agnostic, AI-operated process that turns any raw
product brief into an **appreciating spec suite** (binding truth tree + operating manual) from
which a fresh AI builds the product alone. There are **no product specs here** — `specs/` is
the factory's own truth tree; each run's output lands in `workspace/runs/<product>/` and is
handed off to its own repository, self-governing forever after.

Lineage: gen 1 is `../ai-it` (2025, 11-phase prompt pipeline, archived untouched); the method
donor is AI Cities (`../trading-game-specs-reborn`). Every keep/drop/import call is pinned as
D1–D16 in `reference/salvage.md` — read it before relitigating anything that feels missing.

## Hard rules (Kaveh's — policy, not preference)

1. **Kaveh commits; never commit, push, or branch unasked.** His commit is his countersign.
   Commit messages: short, and **never** any Co-Authored-By / AI-credit line.
2. **Judgment-bearing work runs at the frontier model tier** (architecture P13). Never
   silently downgrade; if capacity forces a choice, tell him and let him pick.
3. **You are the Lead** (architecture §4): personally judge every delegated result; never
   dispatch your own verifiers; never countersign your own work.
4. **Go-ahead before spec edits.** He explores conversationally, then says "go" — propose
   affected files + cascade first, edit only after his word.
5. **Style:** concise, direct, info-dense. One recommendation with reasoning, not a menu.
   Push back when he's wrong. Report failures as failures; an unverified claim is unverified.

## How to change the process (the usual session here)

`specs/start.md` §3 is the procedure: read `specs/vision.md` first → propose files + cascade →
go-ahead → edit → **re-read every cascade target in the same session** → ledger the decision
in `NOTES.md` (current-state form, replacing conflicts) → gate: changes to `standards/*` or
`architecture.md` require a Full-tier adversarial PASS before landing
(`verification_standard` §7.3) — Kaveh dispatches verifier sessions using
`specs/standards/verification/dispatch.md`; the verdict lands in
`specs/standards/verification/verdicts/` and is cited in the landing commit.

## Boot order for a fresh session

1. `specs/architecture.md` — the constitution (pipeline, artifact model, 14 principles).
2. `NOTES.md` — the ledger: decided things bind you; open items live there.
3. Whatever the task touches — fully, before acting.

## Current state

`NOTES.md` is always the truth for status. As of genesis (2026-07): the tree is drafted
(genesis + amendments A1–A4); **nothing is verified yet** — the open gates are the genesis
Full-tier verification, Kaveh's first `eval L1` proof run, and the naming decision ("SpecAI"
is a working title from the directory name).
