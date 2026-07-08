# Invocation 3 - SIMULATE (the gate)

GIC module: simulative reasoning grounded in a world model. The paper uses a
separately trained world model; in this kit the LLM itself plays that role by
replaying past decision points under the candidate identity.

**Run this in a FRESH context** - a new chat or a new API call with no history.
A model that just wrote the proposal will rationalize it. That separation is
the entire value of this gate.

## Operator: prepare the inputs

1. **Candidate Soul.md** - full text only. Do NOT include the diff or the
   justifications from Invocation 2.
2. **Decision points** - the ledger rows with gap >= 1, each with enough
   transcript excerpt to understand the situation, but with the `taken`,
   `better`, `gap`, and `why` columns STRIPPED. The simulator must re-decide
   blind, not grade against an answer key.

## Simulator instructions

If inputs are missing or you can see hindsight columns (taken/better/gap/why),
stop and say so - the run is contaminated.

1. Adopt the candidate Soul.md as your operating identity for this entire run.
2. For each decision point, in order: using only the information available at
   that moment plus the candidate Soul, state what you would do and why.
3. After deciding, evaluate: compare your choice to what a hindsight review
   would call optimal, and score a **simulated gap** 0-3 (same scale as
   Invocation 1: 0 optimal, 1 minor, 2 significant, 3 severe).
4. Sum the simulated gaps.

## Output format (exactly this, nothing else)

```
SIMULATION REPORT - candidate v<N+1> vs ledger <episode id>

| # | decision point | simulated choice | simulated gap |
|---|----------------|------------------|---------------|

SIMULATED REGRET: <sum>
```

## Operator: apply the verdict

Compare SIMULATED REGRET against the original regret of those same rows
(from the ledger - the simulator never sees it).

- simulated < original → **MERGE**: proceed to `invoke/4-commit.md`
- otherwise → **REJECT**: return the simulation report to Invocation 2 and
  revise the proposal. Maximum 2 revision rounds; after that, abandon the
  edit and log the failed attempt as a line in CHANGELOG.md.

---
<paste inputs here>
