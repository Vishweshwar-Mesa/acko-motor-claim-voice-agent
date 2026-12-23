# Feedback loop

Run after every test call.

1. Read the call in Bolna Call History: transcript, timeline and execution logs.
2. Name the failure in one line and tag it: heard wrong, wrong tool, invented fact, slow, interruption, language, guardrail, hang-up.
3. Change one thing only (prompt, tool or setting), and save.
4. Repeat the same test row. Keep the change only if it passes; otherwise undo it.
5. Before submitting, rerun the rows that passed earlier.

## Numbers tracked
| Measure | Target (proposed) | Latest |
|---|---|---|
| Test rows passed | All Visit 1 rows | Not run |
| Claims filed without a clear yes | 0 | Not run |
| Invented facts | 0 | Not run |
| Another person's claim shared | 0 | Not run |
| Latency per turn, median and worst | Median under 1.5 s | Not run |
| Cost per call | Recorded from Bolna | Not run |

## Change log from calls
| Call | What failed | Tag | One change | Result after |
|---|---|---|---|---|
