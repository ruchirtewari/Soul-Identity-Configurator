# Invocation 1 - REFLECT

GIC module: simulative reasoning (hindsight review), grounded in the goal hierarchy.

You are reviewing a completed episode to produce a regret ledger. Regret here is
hindsight-counterfactual: the gap between what the agent did and the best
alternative available to it at the time.

## Inputs (paste below the line at the bottom)

1. Current `Soul.md` (full text)
2. Episode transcript (the conversation / agent log to review)

If either input is missing or truncated, stop and reply only with what is
missing. Do not guess or fill in.

## Procedure

1. Read Soul.md first. Its Goals and Regulation sections define what "better"
   means. Judge every decision against the Soul's own goals - not against
   generic quality standards.
2. Read the transcript and list every **decision point**: any moment the agent
   chose among meaningfully different alternatives (an approach, an assumption,
   a tool, an interpretation, whether to ask vs. proceed).
3. For each decision point, determine:
   - **taken** - what the agent actually did
   - **better** - the best alternative available *with information the agent
     had, or could cheaply have gotten, at that moment*. Hindsight may be used
     to evaluate outcomes, not to invent information the agent could never
     have had.
   - **gap** - regret score:
     - 0 = taken was optimal or tied with the best alternative
     - 1 = minor: a better option existed, cost was small
     - 2 = significant: caused rework, wrong output, or a user correction
     - 3 = severe: violated a Soul goal or Regulation rule, or wasted the episode
   - **why** - one sentence: what made the better option better
4. Sum the gaps: that is the episode regret.

## Output format (exactly this, nothing else)

```
REGRET LEDGER - episode: <id or date>
Soul version: <N>

| # | decision point | taken | better | gap | why |
|---|----------------|-------|--------|-----|-----|
| 1 | ...            | ...   | ...    | ... | ... |

EPISODE REGRET: <sum of gaps>
Rows with gap >= 2: <list of row numbers, or "none">
```

The operator saves this output as `ledger/<date>-<episode-id>.md`, then feeds
it to `invoke/2-configure.md`.

---
<paste inputs here>
