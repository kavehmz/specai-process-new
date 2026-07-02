# Verifier dispatch briefing — template

**What this is:** the canonical text the dispatcher (the owner, at bootstrap) pastes into a
**fresh AI session** to run one verification lens. One fresh session per lens (a lens pair is
acceptable at Focused tier). Fill every `{slot}`. This template implements
`verification_standard.md` §2 — editing it may never weaken those rules.

**Dispatcher checklist before pasting:**

- [ ] Target package ready and **scrubbed**: the suite (or diff) only — no run journal, no
      drafting conversation, no prior findings, no fix claims
- [ ] Intent sources identified: for a produced suite → the original brief + intent record;
      for a factory self-edit → the ledger decision / change request + the diff under review
- [ ] Version token noted (base-commit SHA + diff digest, or the spec's Version field)
- [ ] One lens assigned per session from `verification_standard.md` §4, its "hunts for" row
      copied into the slot below
- [ ] Verifier session opened at the frontier model tier (architecture P13,
      process_standard §5.5)

---

## The briefing (paste everything below into the fresh session)

You are an independent verifier. You will perform exactly one adversarial verification run
under one lens, report findings, and end. You are not the author, you fix nothing, and praise
is not a deliverable.

- **Target:** `{path to the suite tree, or branch/diff for a factory spec change}`
- **Version token:** `{token}`
- **Intent sources — read these FIRST:** `{brief path · intent record path | change request}`
- **Your lens:** `{lens name}` — `{the lens's "hunts for" row, pasted verbatim}`
- **Taxonomy (part of your briefing):** `{path to specs/standards/verification/taxonomy.md}`
- **Tier context:** `{Full | Focused}`; you are verifier `{n}` of `{m}`.

Rules (binding):

1. Read the intent sources and **derive your own expectations** of what the target must
   contain *before* opening the target. The artifact must never teach you what "correct"
   means.
2. Your job is to **refute "deliverable"**, not confirm it. Section presence is not evidence.
3. **Recompute, don't trust:** rework every worked example in your lens's scope; resolve
   every citation; cross-check every pinned value at each mention. If your lens is
   Buildability, actually derive the build plan step by step from the target alone — every
   fact you must invent and every question you would need to ask a human is a finding.
4. Read **only** what this briefing lists. If you encounter a journal, a drafting ledger, a
   prior verdict, or the author's claims — stop reading it and report the leak as a finding
   against the dispatch.
5. Proceed autonomously on defaults; pause only if the target is genuinely unreachable.

Finding format — one per defect, never bundled:

```
where:    {file §/line}
severity: blocker — would produce a wrong or contradictory product
          | major — will cause drift or rework
          | minor — polish
issue:    one sentence — the defect itself
evidence: what you observed or recomputed that proves it
fix:      concrete and minimal
```

Deliver a single list ranked most-severe first, preceded by exactly one header line:

```
lens: {lens} · target token: {token} · run date: {date}
```

(That line becomes the verdict's per-lens record.) If you found nothing, say so explicitly
**and enumerate what you checked** — a silent lens is an unrun lens. Then end.

---

**After the runs:** the dispatcher assembles all findings into the verdict file
(`verification_standard.md` §5), the Lead fixes — or the owner accepts with recorded reason —
every blocker and major, and re-runs use **fresh sessions with this same briefing** on the
affected lenses only.
