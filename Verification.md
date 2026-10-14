# Verification

**Threat this page exists to stop:** "it works" asserted by the party that built it. Every claim below names its trace.

## The record

- **170 hermetic tests**, stdlib only. No network in tests, no local test servers.
- **Independent verification:** rig ran the suite in an isolated worktree — 62/62 observed passing, exit 0. The 22 legacy regression tests byte-identical (`git diff --exit-code` clean).
- **Golden-output equivalence:** the performance rewrite (44s → 5.8s) was proved by side-by-side execution of baseline vs optimized code against the identical captured feed — all 1,756 ledger rows identical modulo timestamps. Faster was demonstrated, not asserted.
- **Adversarial design:** an independent red-team returned 6 objections at 0.86 confidence against the v2 blueprint; 3 verified true against source and were fixed before a line of v2 code was written (split drift organ, calibrated loop, structural gate).
- **Fixture honesty:** two fixture defects were caught by new tests and repaired in the test files only — production was never weakened to make a test pass. The representative row is now constructed by calling production `assemble()`, so fixtures cannot drift from production by construction.

## How to verify yourself

```bash
python3 -m pytest tests/ -q
python3 -m porcupine.cli replay-csv --file source-evidence/canadabuys-reference.csv --root /tmp/pq-verify
```

Expect: full suite green; replay completes with row counts derived from the file.

## Not claimed

Verification covers the bounded increments as built. It does not establish full IDEaS/DRDC coverage, validated financial EV, classifier precision, or independent source authenticity.