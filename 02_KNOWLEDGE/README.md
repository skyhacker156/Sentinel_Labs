# 02 Knowledge

How knowledge is graded and recorded.

## Evidence grades

| Grade | Meaning | Typical basis | Allowed wording |
|---|---|---|---|
| **E0** | Untested idea | Reasoning, hypothesis | "We propose / ask…" |
| **E1** | Anecdotal or single observation | One case, informal check | "In one case we observed…" |
| **E2** | Systematic but limited | Planned study, small or single setting | "Preliminary evidence suggests…" |
| **E3** | Replicated | Independent repeat or multiple settings agree | "Evidence indicates…" |
| **E4** | Established | Consistent replicated evidence plus external literature | "It is well supported that…" |

Downgrade one level for serious unaddressed bias, undisclosed analysis changes, or unavailable data or code.

## SL-K record template

Copy into a new file named `SL-K-NNNN.md`.

```markdown
# SL-K-NNNN: <one-line claim or question>

- Status: draft | reviewed | superseded
- Evidence grade: E0–E4 (reason in one line)
- Source commit: <full SHA the record was written against>
- Research question: <ID from RESEARCH_MAP.md>

## Scope
What population, setting, and conditions this covers.

## Evidence
What was done or cited, with links to public sources only.

## Limitations
What this does not show; known biases; what would change the grade.

## Reuse
How others can apply or test this; prerequisites.

## History
- YYYY-MM-DD: created
```

## Worked example (FICTIONAL)

> **This example is invented to show the format. It reports no real study or result.**

```markdown
# SL-K-0000: Repeat readings of a fictional sensor drift within a session

- Status: draft (fictional example)
- Evidence grade: E1 (single imagined session, no replication)
- Source commit: 0000000000000000000000000000000000000000 (placeholder for illustration)
- Research question: A1

## Scope
One imaginary temperature sensor, read 20 times in one session in a fictional lab.

## Evidence
The fictional log shows readings rising slowly across the session.

## Limitations
One device, one session, no control for room temperature. Would move to
E2 only with a planned multi-session study.

## Reuse
Shows how to record a stability check; does not support any claim about real sensors.

## History
- 2026-12-19: created as a template example
```
