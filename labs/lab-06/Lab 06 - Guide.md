# Lab 06 - Your first graph: state, nodes, edges, a loop and a pause

## Goal

An incident workflow is rarely a straight line. A cosmetic bug goes to the backlog, an outage pages someone. A remediation
plan is checked and sent back until it is good enough. And nothing risky runs until a person says yes.

In this lab you build that behaviour with LangGraph, one idea at a time. A shared record of the work travels through small
Python functions. That record is called the **state**, and the functions are called **nodes**. The connections that say which
node runs next are called **edges**. By the end you have a graph that branches, loops and pauses for a human decision.

## Before you start

- You need the course setup: Python, VS Code with the Jupyter extension, the virtual environment and your `.env` file with an
  OpenAI key. Follow `guides\03`, `04` and `05` if you have not done this yet.
- Open `labs\lab-06\lab.ipynb` and select the `.venv` kernel.
- The lab uses `gpt-4o-mini` and makes about a dozen small calls.

## Steps

### Setup: load the key and define `ask()`

**What you do:** run the setup cell. It loads your key, creates the model at temperature 0, and defines `ask()`. That is one
model call with a system message (the job) and a user message (the input).

**What you should see:**

```
Ready
```

**What it means:** your key, your kernel and the packages all work.

### Part 1: state, nodes and edges

**What you do:** run the Part 1 cell. It defines the `Incident` state, two incident texts (a checkout outage and a cosmetic
dashboard issue) and two nodes. `classify` writes the severity and `summarize` writes a one-line summary. Two edges put them in
a line: start, classify, summarize, end.

**What you should see:**

```
severity: sev1
summary : Checkout is currently down for all users due to an HTTP 500 error on the payment page following the latest release, with an error rate of 38% and rising, preventing order completion.
```

**What it means:** each node returned only the field it changed. LangGraph merged both updates into the state, so the final
result holds everything. Small nodes like these are easy to test on their own.

### Part 2: a branch

**What you do:** run the Part 2 cell. A plain Python function, `route_by_severity`, reads the state and returns the name of the
next node. `add_conditional_edges` wires it in after `classify`.

**What you should see:**

```
sev1: on-call engineer paged
sev3: added to the team backlog, no page sent
```

**What it means:** the model only labels the incident. Your code decides the path. The routing rule is visible, testable and
easy to change.

### Part 3: a loop

**What you do:** run the Part 3 cell. `write_plan` asks for a short remediation plan. `check_plan` is plain Python: it looks for
two required lines, `Rollback criteria:` and `Verify:`. If either is missing, an edge leads back to `write_plan` with
feedback. `MAX_ATTEMPTS = 3` caps the loop.

**What you should see:** the first plan is written without being told about the two lines, so it is sent back. The second
plan uses the feedback and passes.

```
attempt 1: missing ['Rollback criteria:', 'Verify:']
attempt 2: missing nothing

attempts: 2
**Remediation Plan:**

1. Immediately roll back the latest release to restore checkout functionality.
2. Monitor the error rate and ensure it returns to below 5% before proceeding.
3. Conduct a root cause analysis to identify the issue with the payment page.
4. Implement necessary fixes and perform thorough testing before redeployment.

**Rollback criteria:** Successful restoration of checkout functionality with no HTTP 500 errors.  
**Verify:** Confirm that users can complete orders without encountering errors post-rollback.
```

**What it means:** the plan improved because the check passed back precise feedback, not because of luck. A loop in a graph is
an edge to an earlier node plus a stop condition.

### Part 4: a pause, then resume

**What you do:** run the pause cell. The graph is compiled with two settings. A **checkpointer** (`InMemorySaver`) saves the
state after every step. `interrupt_before=["execute"]` stops the run just before the node that would execute the plan. The
`thread_id` names the saved run.

**What you should see:** the plan loop runs again, then the run stops before `execute`.

```
attempt 1: missing ['Rollback criteria:', 'Verify:']
attempt 2: missing nothing

paused before: ('execute',)
outcome so far: (nothing executed yet)
```

**What you do next:** run the resume cell. `update_state` writes the engineer's approval into the saved state, and
`invoke(None, cfg)` continues the same run.

**What you should see:**

```
outcome: plan executed: rollback started
next   : () (empty = the run is finished)
```

**What it means:** the pause is real. The first run ended, the state stayed saved under its `thread_id`, and the graph picked up
exactly where it stopped. It did not write the plan again.

## Common mistakes

- **Returning the whole state from a node.** It works, but it hides which node changed what. Return only the changed fields.
- **A loop without a cap.** If the check can never pass, the graph runs until LangGraph's recursion limit stops it with an error.
- **Resuming with `invoke({...}, cfg)`.** That starts a new run on the same thread. Resume with `invoke(None, cfg)`.
- **Forgetting the checkpointer.** Without it, nothing is saved, and there is nothing to resume.
- **Reusing a `thread_id` by accident.** A thread id is the name of one run. Use a new one for each new incident.

## Change one thing

1. In Part 3, add `"Owner:"` to `REQUIRED` and run Part 3 again. How many attempts does it take now? It is never more than three.
2. Set `MAX_ATTEMPTS = 1` and run Part 3. The loop stops after one plan, even if the plan fails. The line
   `if state["feedback"] and state["attempts"] < MAX_ATTEMPTS` makes that happen.
3. In Part 4, resume with `{"approved": False}` instead. Run the pause cell, then the resume cell. The outcome now says the plan
   was not executed.

## Where this is used in real work

- Incident tooling that triages reports and pages only for real outages (the branch).
- Document or plan generators with a quality gate that sends drafts back with feedback (the loop).
- Any agent that can change production, send money or email customers: it stops for approval first (the pause). In production
  the checkpointer stores state in a database, so a run can wait for its approval for as long as needed.

## What you learned

- **State** is one shared record. **Nodes** return only their changes. **Edges** set the order.
- A **conditional edge** routes with a plain Python function.
- A **loop** is an edge back to an earlier node, with feedback and a cap.
- A **pause** needs a checkpointer and an interrupt. You resume the same `thread_id` with the human decision.

Lab 16 builds the same kind of workflow first with LangChain chains only, so you can see what a graph adds. Next, Lab 7 uses
graphs to make several agents work together.
