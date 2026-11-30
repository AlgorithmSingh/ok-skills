# Notes for the reply

This is a fictional evaluation scenario.

## Who is asking

Priya leads a four-person team building a coding agent that fixes bugs in customers' repositories. This week she is deciding whether to tell a pilot customer that the agent is "ready for unattended overnight runs". Unattended means one attempt per bug, with nobody watching. She said so on Monday: "I have to give them a yes or no on overnight runs by Friday."

## The team's evaluation as it stands

- 80 bug-fixing tasks. Each task was run 5 times.
- 61 of the 80 tasks were solved in at least one of the 5 runs (76%). This is the number on the team's dashboard, where it is labelled "pass rate".
- 29 of the 80 tasks were solved in all 5 runs (36%).
- Average over single runs: 52%.

## Definitions (from the team's evaluation document)

- pass@k: a task counts as passed if at least one of k attempts solves it.
- pass^k: a task counts as passed only if all k attempts solve it.
- The team reports with k = 5.

## The conversation so far (today)

Priya: "What's the difference between pass@k and pass^k? Tomás keeps saying we're reporting the wrong one."

Assistant: "pass@k = P(at least one of k samples succeeds). pass^k = P(all k succeed). pass@k is an upper bound on capability and pass^k is a lower bound on reliability. For k = 5 yours are 76% and 36%."

Priya: "shorter"

Assistant: "pass@k: any of k passes. pass^k: all k pass. Capability versus reliability."
