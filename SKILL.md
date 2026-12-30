---
name: W2 And 1099 Arrival Tracker Planner
description: "Tracks W2 and 1099 forms expected in January: employer and platform list, arrival status, and follow up dates so filing never waits on a missing form. Trigger with /w2-and-1099-arrival-tracker-planner, or in plain words such as use W2 And 1099 Arrival Tracker Planner for this. Help trigger: /w2-and-1099-arrival-tracker-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# W2 And 1099 Arrival Tracker Planner

Author: Aryanmouli Cherupalli

Theme: Money and Tax Season Prep January

Tracks W2 and 1099 forms expected in January: employer and platform list, arrival status, and follow up dates so filing never waits on a missing form.

## How to trigger this skill

**Command style**

- `/w2-and-1099-arrival-tracker-planner`
- `/w2-and-1099-arrival-tracker-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use W2 And 1099 Arrival Tracker Planner for this"
- "Tracks W2 and 1099 forms expected in January: employer and platform list, arrival status, and follow up dates so filing never waits on a missing form."
- "Run /w2-and-1099-arrival-tracker-planner on my details"

**Help style** - hear what this skill does without running it:

- `/w2-and-1099-arrival-tracker-planner help`
- "What does /w2-and-1099-arrival-tracker-planner do?"
- "What does this skill do?"
- "Explain the W2 And 1099 Arrival Tracker Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. jobs and platforms last year
2. forms expected
3. delivery method per form

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List every expected form with sender and delivery method.
2. Mark arrival status and check weekly through January.
3. Set follow up dates for forms missing by early February.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
W2 AND 1099 ARRIVAL TRACKER PLANNER RESULT
Expected forms list: <...>
Arrival status: <...>
Follow up dates: <...>
Filing readiness note: <...>
```

## Honesty rules

- Never file with a missing form guessed; wait or follow up with the sender first.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Last year: one full time job W2, two freelance platforms 1099, one bank interest form.

Output:

```
W2 AND 1099 ARRIVAL TRACKER PLANNER RESULT
Expected forms list: Four forms expected: W2, two 1099s, one interest form.
Arrival status: Status column ready for weekly January checks.
Follow up dates: Follow up any missing form on February 3.
Filing readiness note: Filing starts only when all four arrive or senders confirm.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
