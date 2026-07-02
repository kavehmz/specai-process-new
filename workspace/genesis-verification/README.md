# Genesis verification — dispatch package

Prepared by the Lead per verification_standard §7.3: the genesis tree + amendments A1–A4 gate
through a **Full-tier adversarial verification** before any release claim. The Lead prepares
the package; **the owner dispatches** (independence rule 4).

## How to run it (owner)

1. **Commit the tree** (the commit is the version-token source), then stamp the briefings:

   ```bash
   sed -i '' "s/{TOKEN}/$(git rev-parse --short HEAD)/g" workspace/genesis-verification/briefings/*.md
   ```

2. **Open 7 fresh AI sessions at the frontier tier** — one per briefing, in numbered order or
   parallel. Each session must see nothing except the repo and its pasted briefing. Paste one
   briefing file per session, whole.
3. **Save each reply** to `findings/<n>_<lens>.md` (names mirror the briefings).
4. **Bring the findings to a Lead session**: it fixes — or you accept with recorded reason —
   every blocker and major, assembles the verdict at
   `specs/standards/verification/verdicts/<date>-genesis.md`, and re-runs the affected lenses
   with fresh sessions until PASS.

Notes: the 7 briefings cover the full §4 lens set; Buildability is adapted to *Operability*
for a process target (adaptation text is inside briefing 7). Expect a FAIL round on the first
pass — that is the practice working, not failing.
