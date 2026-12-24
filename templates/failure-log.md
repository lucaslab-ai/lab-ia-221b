# Failure log template

One file per record. Records are never rewritten: if something changes, open a new record that points to the old one. A separate summary table lists all records.

## Record

| Field | What to write |
|---|---|
| ID | Sequential number, for example NC-001 |
| Date | When the failure happened |
| Type | NC (nonconformity: the answer was wrong or broke a rule) or OP (opportunity: the answer was acceptable but could be better) |
| Context | The task in one line, with no confidential data |
| What was expected | The answer or behavior you needed |
| What happened | The answer or behavior you got |
| Impact | What it would have cost if nobody had caught it: rework, wrong decision, wasted time |
| Root cause | One category from your own list (see below) |
| Instruction involved | Which instruction, preference or rule should have prevented it, or "none" if there was a gap |
| Hypothesis | The change you think would prevent it next time |
| Status | Open, in test, closed |

## Root cause categories

Build your own list from real records instead of starting with a long one. Give each category a code and a short nickname so it is easy to remember. Examples:

- Premise treated as fact
- Calculation done in text instead of code
- Missing data not asked for
- Instruction ignored
- Instruction too vague to apply

## How records are used

Recurring root causes become hypotheses. Each hypothesis is tested against a measured baseline, one controlled change at a time, before it goes into the instructions.
