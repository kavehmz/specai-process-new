# Owner profile — cross-product defaults

Owner-editable, consulted by Interrogate (process_standard §1.2) **before any question is
composed**. These are standing defaults, not law: a brief or a checkpoint answer overrides them
for that product (the override lands in the run's ledger); editing this file changes the
default for every future run. Convention: **current state only** — replace entries, never
accumulate history.

## Technology defaults

- Backend language: Go
- Frontend: TypeScript + React
- Relational store: PostgreSQL
- Packaging: Docker-only; `docker compose up --build` as the universal local acceptance gate
- Money paths (when a product has them): integer minor units only; round half-away-from-zero
  at defined boundaries

## Process defaults

- API style: REST unless the product demands otherwise
- Testing floor: unit tests for core logic, with the suite's worked examples as test cases

## Non-negotiables

Constraints no candidate architecture may trade away without an explicit checkpoint decision:

- (none recorded yet)

---

*Seeded 2026-07-02 from the AI Cities engineering standards — edit freely; this file is the
owner's.*
