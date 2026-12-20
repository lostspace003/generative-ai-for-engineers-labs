# Lab 4 - Write, review, then decide

## Goal

Your team wants a tool that drafts engineering documents, such as postmortems and design notes. A draft is only useful
if someone checks it before it ships. In this lab you build one pipeline that checks its own work: a writer, a judge, a
gate that turns scores into a decision, one revision with the judge's notes, and a release check across three kinds of
document.

This lab is the short, hands-on version of Module 4.

## Before you start

- **Keys:** an OpenAI API key in the `.env` file in the lab folder (`OPENAI_API_KEY`). The model is `gpt-4o-mini`.
  The lab makes about fourteen calls with longer documents; it still costs well under one cent.
- **Setup:** if your computer is not set up yet, follow the setup guides 03 (Install Python, VS Code and the Jupyter
  extension), 04 (Create the virtual environment and install the requirements) and 05 (Create the `.env` file and run the
  smoke test).
- **Files:** `labs\lab-04\lab.ipynb`. No data files are needed.
- Run the cells from top to bottom. The `%pip install` cell at the top is optional and stays commented out.

## Steps

### Step 0 - Setup

**What you do:** run the setup cell. It loads your key and defines the `chat()` helper from Lab 1.

**What you should see:** nothing.

### Step 1 - The writer and the judge

**What you do:** run the cell that defines `write()` and `judge()`.

- `write()` is a senior backend engineer persona. It is told to use only the facts in the task and to leave out any date,
  time, name or number that is not given. It returns the text and the `finish_reason`.
- `judge()` is a strict reviewer. It scores correctness, completeness and actionable from 1 to 5 (5 means nothing at all
  could be improved) and returns JSON with the scores and the fixes it wants.

**What you should see:** nothing. This cell only defines the two functions.

**What it means:** writer and judge are separate calls with separate jobs, so the judge never grades its own work.

### Step 2 - The gate: ship it, or send it back once

**What you do:** run the `pipeline()` cell on the task "Draft a short postmortem for a 22-minute checkout outage caused by
connection-pool exhaustion after a deploy." The gate needs an average of 4.5. Two plain code checks come first: a cut-off
draft (`finish_reason` is `length`) and a draft with a placeholder such as `[Insert Date]` always go back.

**What you should see:**

```
attempt 1: {'correctness': 5, 'completeness': 4, 'actionable': 4} -> 4.3 NEEDS REVISION
attempt 2: {'correctness': 5, 'completeness': 4, 'actionable': 5} -> 4.7 NEEDS REVISION ['Remove every placeholder in square brackets.']

 NEEDS REVISION 4.7
# Postmortem: Checkout Outage Due to Connection-Pool Exhaustion

## Summary
On [Insert Date], our checkout service experienced a 22-minute outage caused by connection-pool exhaustion following a recent deployment. This incident impacted the ability of users to complete purchases, leading to a significant disruption in service.
```

The rest of the document is in the notebook: incident details, metrics, four action items with owners, and a conclusion.

**What it means:** three things happened, and each one is a lesson.

- The first draft scored 4.3, below the bar, so it went back with the judge's notes. The loop really ran.
- The second draft scored 4.7, above the bar, but it still says `[Insert Date]`, even though the writer was told never to
  do that. The judge did not mind; the plain code check did. The gate returned NEEDS REVISION, and the loop stopped
  because of its cap. A person takes over from here.
- Read the "Metrics" section of the second draft: a pool of 50 connections, a 40% traffic surge, a 95% error rate. None
  of those numbers were in the task. The judge asked for metrics, so the writer invented them, and the judge still gave
  correctness a 5. A model judge does not check facts it was never given. That is why a gate needs plain checks too, and
  why Module 9 grounds answers in real documents.

### Step 3 - Change one thing: a release check

**What you do:** run the release-check cell. It runs the pipeline on a postmortem, an API design note and a capacity plan.

**What you should see:**

```
attempt 1: {'correctness': 5, 'completeness': 4, 'actionable': 4} -> 4.3 NEEDS REVISION
attempt 2: {'correctness': 4, 'completeness': 4, 'actionable': 3} -> 3.7 NEEDS REVISION
attempt 1: {'correctness': 5, 'completeness': 4, 'actionable': 5} -> 4.7 SHIP-READY
attempt 1: {'correctness': 5, 'completeness': 4, 'actionable': 4} -> 4.3 NEEDS REVISION
attempt 2: {'correctness': 5, 'completeness': 4, 'actionable': 4} -> 4.3 NEEDS REVISION

postmortem     3.7  NEEDS REVISION
api note       4.7  SHIP-READY
capacity plan  4.3  NEEDS REVISION

Verdict: NOT READY
```

**What it means:** the API note passed on the first try. The postmortem got worse on its rewrite (4.3 to 3.7), and the
capacity plan did not improve. One weak document type is enough to make the overall verdict NOT READY. That is the point
of a release check: it finds the weak spot before your users do. A rewrite is not always better, which is why the loop
has a cap.

## Common mistakes

- Letting the judge be the only check. Placeholders, cut-off drafts and invented numbers need plain code checks or
  real data.
- A revision loop without a cap. It can run forever, and cost grows with every pass.
- Testing the tool on one document type and calling it ready.
- Setting the threshold so low that every first draft passes. Then the loop never runs and the gate checks nothing.
- Ignoring `finish_reason`. A draft cut off by `max_tokens` can still get a good score.

## Change one thing

1. **Threshold:** lower `THRESHOLD` to `4.0` and run the release check again. How many document types pass on the first
   attempt now?
2. **Writer:** remove the sentence "Do not write a timeline." from the writer's system prompt and run Step 2 again. Does
   the draft invent clock times? Would the judge notice?
3. **Judge:** add to the judge's system prompt "Score correctness 2 or lower if the document contains numbers that are not
   in the task." Run Step 2 again and compare the scores of the second attempt.

## Where this is used in real work

- Document generators for postmortems, design notes and runbooks with a review step before anything is published.
- Quality gates in content pipelines: a threshold, a retry cap and a hand-off to a person.
- Release checks that test an AI feature on every input type before it goes live.

## What you learned

- A pipeline: the writer's output is the judge's input.
- A gate with a threshold, so "good enough" is a number, plus plain code checks the judge cannot be trusted with.
- A revision loop with a cap, so it always ends.
- A release check across document types.

You will see this gate again in Module 6 (a review loop inside a graph), Module 11 (the capstone reviewer) and Module 12
(deployment readiness). Next, Lab 5 gives the model tools and checks the shape of its answers.
