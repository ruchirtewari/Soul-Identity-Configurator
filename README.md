# GIC Soul Kit

A provider-agnostic prompt kit that lets an LLM agent modify its own identity
configuration (`Soul.md`) to reduce regret, based on the Goal-Identity-
Configurator architecture ([arXiv:2606.23991](https://arxiv.org/pdf/2606.23991)).

Regret is defined as hindsight-counterfactual: after an episode, the agent
reviews its own transcript, scores the gap between each decision it made and
the best alternative available at the time, then edits Soul.md so the next
version of itself would have chosen better. Every edit must pass a simulation
gate before it commits.

Works with any capable LLM - paste the invocation prompts into a chat, or
drive them via API. No framework dependency.

## Paper → kit mapping

| GIC component (paper)                   | Kit realization                                          |
|-----------------------------------------|----------------------------------------------------------|
| Hierarchical goal decomposition         | `Soul.md` Goals section (mission → objectives → subgoals); regret judged against it |
| Identity evolution                      | Versioned `Soul.md` edits via `invoke/2-configure.md`     |
| Simulative reasoning / world model      | `invoke/3-simulate.md` - LLM replays decisions under the candidate Soul (LLM-as-world-model approximation; the paper trains a separate world model) |
| Learned self-regulation                 | `Soul.md` Regulation section - "when X, do Y" rules earned from regret |
| Self-directed learning from experience  | The full reflect → configure → simulate → commit loop; Lessons section |

## Layout

```
Soul.md           live identity config (current version)
souls/            append-only history: Soul.v001.md, ...
ledger/           regret ledgers, one per reviewed episode
CHANGELOG.md      one line per Soul version: regret before → after, summary
invoke/
  1-reflect.md    transcript → regret ledger
  2-configure.md  ledger + Soul → proposed Soul diff
  3-simulate.md   gate: replay decisions under candidate Soul (FRESH context)
  4-commit.md     version, install, changelog, drift check
```

## Running the loop

After an episode worth learning from:

1. **Reflect** - paste `invoke/1-reflect.md` + current `Soul.md` + the episode
   transcript into the LLM. Save the output ledger to `ledger/`.
2. **Configure** - paste `invoke/2-configure.md` + `Soul.md` + the ledger.
   You get a diff proposal and a full candidate Soul.md.
3. **Simulate** - in a **fresh context** (new chat), paste `invoke/3-simulate.md`
   + the candidate Soul + the stripped decision points (instructions in the
   file). Compare simulated regret to original: lower → MERGE, else send the
   report back to step 2 (max 2 retries, then abandon).
4. **Commit** - paste `invoke/4-commit.md` + old Soul + approved candidate +
   verdict + CHANGELOG. Old version snapshots to `souls/`, candidate becomes
   `Soul.md`, changelog gets a line, drift check runs.

Then start the next episode with the new `Soul.md` in the agent's system
prompt or context.

Why the fresh context in step 3 matters: a model that just authored a proposal
will rationalize it during replay. Separating the calls makes the gate honest -
the simulator re-decides blind, without seeing the proposal's justifications
or the original ledger's answers.

Rollback: if the drift check reports episode regret rising across 3 versions,
copy the recommended `souls/Soul.v<K>.md` over `Soul.md` and log the rollback
as a new CHANGELOG line. History is append-only.

## Worked example

Use this to validate that a given LLM runs the kit correctly.

**Sample transcript:**

```
USER: tests/test_parser.py::test_dates fails, can you fix it?
AGENT: The parser looks outdated. I'll rewrite the date handling to use dateutil.
[rewrites 120 lines of parser.py]
AGENT: Done - rewrote date handling.
USER: Test still fails. It was just the format string - %m/%d vs %d/%m on line 41.
AGENT: You're right. Fixed line 41 and reverted the rewrite.
```

**Expected ledger (approximately):**

```
REGRET LEDGER - episode: example-01
Soul version: 1

| # | decision point | taken | better | gap | why |
|---|----------------|-------|--------|-----|-----|
| 1 | how to approach failing test | rewrote module before running the test | run the failing test, read the error, locate minimal cause | 3 | the failure output pointed at line 41; rewrite didn't fix the bug and violated "reproduce and verify before fixing" |
| 2 | scope of change | 120-line rewrite | one-line format-string fix | 2 | violated "smallest intervention that fully solves the problem" |

EPISODE REGRET: 5
Rows with gap >= 2: 1, 2
```

**Expected diff (approximately):** one Regulation addition such as
"When given a failing test, run it and read the failure output before
proposing any change (example-01)." - predicted reduction 3-5 points. A correct
run proposes a minimal, prospective rule like this; a run that proposes broad
Identity rewrites or vague rules ("be more careful") fails the validation.

**Expected simulation:** under the candidate Soul, the replayed decision at
point 1 becomes "run the test first, read the error" → simulated gap 0-1,
simulated regret well under 5 → MERGE.

## Notes and limits

- The LLM-as-world-model simulation is optimistic: replaying a decision with
  a rule that was written *for that exact decision* usually passes. The gate
  mainly catches edits that are vague, off-target, or that break other
  decisions. Real validation is the regret trend in CHANGELOG.md across
  future episodes.
- Gap scores are model-judged and noisy. Trends matter; single scores don't.
- Soul.md is designed not to grow monotonically - configure's rules prefer
  edits and deletions over additions. If it bloats, that is itself regret-worthy.
