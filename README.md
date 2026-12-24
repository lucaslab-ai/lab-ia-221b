# Lab IA 221B

An evaluation harness for people who use Claude every day and want to know whether changing their instructions actually makes the answers better.

## Why

Most evaluation tooling is built for developers testing models through an API. Lab IA 221B is built for the other side: a single power user, working in the Claude app on real tasks, who wants the same discipline an operations team applies to any process change.

The method comes from Lean Six Sigma:

1. Measure a baseline on a fixed set of real test cases.
2. Change the instructions as one controlled package, with a backup.
3. Run the same cases again and compare.
4. Log every failure with a root cause, and turn recurring causes into new hypotheses.

## How it works (overview)

The lab runs as a small team of agents, each with one job:

- Orchestrator: plans the round, picks the model for each task, and asks for approval before using a large share of the weekly usage limit.
- Executor: runs the test cases.
- Investigator: researches hypotheses, including ideas taken from public Anthropic documentation.
- Judge: scores the answers blind, without knowing which version produced them.
- Reviewer: audits changed, doubtful and randomly sampled cases.
- Security layer: screens inputs for prompt injection before anything runs.

## Status

Early stage. Two rounds have been run on a private set of cases built from real work. The test cases themselves stay private because they come from real business tasks.

Available now:

- [Failure log template](templates/failure-log.md)

Coming next to this repository:

- Agent instructions
- Test case template and scoring criteria
- Round report template

## Author

Lucas Garcia. Operations and logistics executive, Lean Six Sigma Green Belt. Not a software engineer, which is the point.
