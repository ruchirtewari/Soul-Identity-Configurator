# Invocation 4 - COMMIT

GIC module: self-directed learning (consolidation) + regulation of identity
drift.

You are committing an approved Soul edit: versioning the old Soul, installing
the new one, and checking for drift.

## Inputs (paste below the line at the bottom)

1. Current `Soul.md` (version N)
2. Approved candidate Soul.md (version N+1)
3. The MERGE verdict / simulation report from Invocation 3
4. Current `CHANGELOG.md`

**No MERGE verdict → stop.** Nothing commits without passing the gate.
Missing or malformed inputs → stop and name what is missing.

## Procedure

1. Snapshot: the current Soul.md is copied, unchanged, to
   `souls/Soul.v<N>.md`.
2. Install: the candidate becomes `Soul.md`. Verify its header says v<N+1>
   and its Edit Log section describes this change. If not, fix that before
   committing - nothing else may differ from the approved candidate.
3. Append one line to CHANGELOG.md:
   `v<N+1> | <date> | <episode id> | regret <original> → <simulated> | <one-line summary of the change>`
4. **Drift check**: read the last 3 CHANGELOG entries. If episode regret has
   risen across the last 3 versions, recommend rollback to the
   lowest-regret version. Rollback is performed by the operator: copy
   `souls/Soul.v<K>.md` over `Soul.md` and log the rollback as a NEW
   changelog line. Never rewrite history - souls/ and CHANGELOG.md are
   append-only.

If you are running as an agent with file access, perform steps 1-3 directly.
If you are running as a chat model, output the exact file contents and paths
for the operator to write.

## Output format

```
COMMITTED: Soul.md v<N+1>
snapshot: souls/Soul.v<N>.md
changelog: <the line appended>
drift check: OK | ROLLBACK RECOMMENDED → v<K> (<reason>)
```

---
<paste inputs here>
