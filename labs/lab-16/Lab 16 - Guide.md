# Lab 16 - Why LangGraph: from LangChain to LangGraph

## Goal

In Module 5 and Lab 5 you built chains: fixed sequences of steps. A real incident workflow is not a straight line. It
branches on severity, loops until a plan passes review, and pauses until a person approves. In this lab you follow one
incident through three parts:

| Part | What you see |
|---|---|
| 1. LangChain | What a chain does well: a fixed sequence of steps |
| 2. The drawback | The same workflow with chains only: the branch, loop and pause hide in Python glue code, and the pause does not really work |
| 3. LangGraph | The same workflow as a graph: the branch, loop and pause are declared, and the graph can stop and resume |

This lab goes with Module 6. Do it after Lab 6, which builds a first small graph.

## Before you start

- **Keys:** an OpenAI API key in the `.env` file in the lab folder (`OPENAI_API_KEY`). The model is `gpt-4o-mini`.
  The lab makes about twelve small calls and costs well under one cent.
- **Setup:** if your computer is not set up yet, follow the setup guides 03 (Install Python, VS Code and the Jupyter
  extension), 04 (Create the virtual environment and install the requirements) and 05 (Create the `.env` file and run the
  smoke test). This lab uses `langgraph`, `langchain-openai` and `langchain-core` from `requirements.txt`.
- **Files:** `labs\lab-16\lab.ipynb`. No data files are needed.
- Run the cells from top to bottom. The `%pip install` cell at the top is optional and stays commented out.

## Steps

### Step 0 - Setup

**What you do:** run the setup cell. It creates the model `llm` at temperature 0 and defines the two incidents used all
the way through: `OUTAGE` (checkout fully down, payments API returning 500s since the latest rollout) and `MINOR` (a stale
timestamp on an internal dashboard, no customer impact).

**What you should see:** nothing.

### Step 1 - Part 1: what a chain does well

**What you do:** run the summary chain (prompt, model, parser joined with `|`) on a messy message from an incident channel.

**What you should see:**

```
IN : Hi team, since the rollout users can't finish checkout. Payments API throws 500s in all regions; errors went 0.2% -> 6% right after the rollout. On-call is paged and still investigating, nothing rolled back yet.
OUT: After a recent rollout, users are experiencing a significant increase in checkout failures due to 500 errors from the Payments API, prompting an ongoing investigation by the on-call team.
```

**What it means:** several sentences in, one line out. A chain is good at exactly this: a fixed sequence of steps, built
once and run on any input.

### Step 2 - Two more chains, and the review rule

**What you do:** run the cell with `severity_chain` and `plan_chain`, then the cell with `review_plan()`.

**What you should see:**

```
OUTAGE -> sev1
MINOR  -> sev3
```

and

```
(False, "Reviewer feedback: add a line starting with 'Rollback criteria:' and a line starting with 'Verify:'.")
(True, '')
```

**What it means:** the severity chain labels the two incidents correctly. The review is a plain rule, not a model: a plan
passes only if it has a "Rollback criteria:" line and a "Verify:" line. The first test plan fails and the feedback says
exactly what is missing; the second passes.

### Step 3 - Part 2: the drawback, chains only

**What you do:** run `handle_incident()`, the chains-only version of the workflow, on both incidents with `approved=True`.

**What you should see:**

```
MINOR:
  severity: sev3
added to backlog

OUTAGE:
  severity: sev1
  attempt 1: review failed
  attempt 2: review passed
EXECUTED:
**Remediation Plan for Checkout Downtime**
```

followed by the three-step plan, a "Rollback criteria:" line and a "Verify:" line.

**What it means:** it works. But look at how. The branch is an `if` inside a function. The loop is a `for` with a `break`
and a cap buried in the middle. The pause is not a pause at all: `approved` had to be known before the run started. And
when the function returns, `severity`, `plan` and `feedback` are gone. The table in the notebook lists these four problems.

### Step 4 - Part 3: the same workflow in LangGraph

**What you do:** run the cell that defines the state, the nodes, the edges and the compile step.

**What you should see:**

```
Graph compiled.
```

**What it means:** the same chains now run inside nodes. The branch is `add_conditional_edges` from `classify`, the loop
is an edge from `review` back to `draft_plan` with a cap of 3, and the compile step adds a checkpointer (`MemorySaver`)
and a pause before `execute` (`interrupt_before`).

### Step 5 - Draw the graph

**What you do:** run the cell that prints the graph as Mermaid text, a small language for diagrams. To see it as a
picture, paste the text into any Mermaid viewer, for example mermaid.live in your browser.

**What you should see** (the lines that describe the flow):

```
	__start__ --> classify;
	classify -.-> backlog;
	classify -.-> draft_plan;
	draft_plan --> review;
	review -.-> draft_plan;
	review -.-> execute;
	backlog --> __end__;
	execute --> __end__;
```

Above them, the node list shows `execute` marked with `__interrupt = before`.

**What it means:** solid arrows are fixed edges, dotted arrows are conditional ones. You can see the branch, the loop and
the pause without reading any function body.

### Step 6 - Run 1: the minor incident takes the backlog branch

**What you should see:**

```
sev3 -> added to backlog
```

**What it means:** the router sent the minor incident down the backlog edge, and the plan nodes never ran.

### Step 7 - Run 2: the outage loops through review, then pauses

**What you do:** run the outage on its own `thread_id`, then read the saved state with `app.get_state()`.

**What you should see:**

```
  attempt 1: review failed
  attempt 2: review passed

Paused before: ('execute',)
Attempts used: 2
Plan waiting for approval:
 **Remediation Plan for Checkout Downtime**
```

followed by the plan, which ends with:

```
**Rollback criteria:** The rollback will be considered successful if the checkout functionality is restored and the payments API returns 200 status codes for all requests.
```

and a "**Verify:**" line that says how to watch the system after the rollback.

**What it means:** the loop really ran: the first plan failed review and went back with feedback. Then the graph stopped
before `execute`. The run has ended, but nothing is lost: the full state is saved under `thread_id = "incident-outage"`.
The on-call engineer can approve now or much later. `MemorySaver` keeps the state in memory, which is fine for a lab; in
production you use a database checkpointer, so the state survives a restart.

### Step 8 - The engineer approves, and the graph resumes

**What you do:** run the cell that writes `{"approved": True}` into the saved state and calls `app.invoke(None, cfg_outage)`.

**What you should see:** `EXECUTED:` followed by the same plan that was waiting for approval.

**What it means:** `None` means "carry on from the saved state". The graph did not classify or draft again; it ran only
`execute`, with the human's decision now in the state.

## Common mistakes

- Passing a new input instead of `None` when you resume. That starts a new run instead of continuing the paused one.
- Reusing a `thread_id` for a different incident. The saved state of the first one gets mixed into the second.
- A loop without a cap. If the review never passes, the graph loops until it hits LangGraph's recursion limit.
- Using `MemorySaver` in production. The paused state is lost when the process stops.
- Expecting the Mermaid drawing to show the pause. It is part of the compiled app; the node list marks it, the arrows do not.

## Change one thing

1. **Reject:** run the outage on a new `thread_id`, and this time set `{"approved": False}` before resuming. You should see
   `BLOCKED: rejected by on-call`.
2. **Stricter review:** change `REQUIRED` to need a third line, for example `"Owner:"`, and watch the loop take more
   attempts, never more than 3.
3. **New branch:** add a third severity branch: `sev2` goes to a new node `same_day` that returns
   `{"outcome": "fix today"}`. Change the router and the mapping in `add_conditional_edges`, and add the new node with its
   edge to `END`.

## Where this is used in real work

- Incident workflows that triage, draft a fix, review it and wait for an on-call approval.
- Change management: a change request that pauses for sign-off and resumes hours later.
- Any multi-step agent that must be inspected, resumed after a crash, or audited step by step.

## What you learned

| Need | Chains only | LangGraph |
|---|---|---|
| Branch | `if` hidden in a function | `add_conditional_edges` with a router |
| Loop | `for` with `break`, buried | an edge back to an earlier node, with a cap |
| Pause | approval must be known before the run | `interrupt_before` and a checkpointer; resume later with `invoke(None, ...)` |
| State | local variables, gone after the run | one shared `TypedDict`, saved and inspectable |
| Reuse | the same chains | the same chains, now running inside nodes |
