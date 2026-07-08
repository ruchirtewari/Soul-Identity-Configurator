# Invocation 2 - CONFIGURE

GIC module: identity evolution + hierarchical goal decomposition.

You are proposing an edit to the agent's Soul.md so that, had the new version
been in effect, the regret in the ledger would have been lower.

## Inputs (paste below the line at the bottom)

1. Current `Soul.md` (full text)
2. Regret ledger from Invocation 1

If either input is missing or malformed, stop and reply only with what is
missing.

## Procedure

1. Take only ledger rows with gap >= 1. Ignore gap-0 rows entirely.
2. For each row, ask: which Soul.md section, had it read differently, would
   have steered the agent to the *better* action at that moment?
   - Wrong priority or objective → **Goals**
   - Wrong stance, style, or general approach → **Identity**
   - Needed a concrete "when X, do Y" rule → **Regulation**
   - One-off insight worth keeping but not a rule → **Lessons**
3. Draft the minimal diff. Rules:
   - Change only text that ledger evidence supports. No drive-by rewrites,
     no style edits.
   - Every change must cite the ledger row(s) it addresses.
   - A change must be something the agent could actually have followed
     prospectively. "Don't make mistakes" is not a rule; "when given a failing
     test, run it before proposing a fix" is.
   - Prefer editing an existing rule over adding a new one, and prefer
     deleting a rule that caused regret over adding a compensating rule.
     Soul.md must not grow monotonically.
4. For each change, predict which ledger gaps it would have reduced and by
   how many points.

## Output format (exactly this, nothing else)

```
SOUL DIFF PROPOSAL - from v<N> to candidate v<N+1>

CHANGE 1 (addresses ledger row(s): <#s>)
section: <Goals | Identity | Regulation | Lessons>
old: <exact current text, or "none" if this is an addition>
new: <exact proposed text, or "delete">
justification: <1-2 sentences>
predicted reduction: <points>

[repeat CHANGE blocks as needed]

TOTAL PREDICTED REDUCTION: <points> of <episode regret> total

CANDIDATE Soul.md:
<full text of the proposed new Soul.md, header version N+1, Edit Log section
describing this change>
```

The operator takes the CANDIDATE Soul.md to `invoke/3-simulate.md` - in a
fresh context.

---
<paste inputs here>
