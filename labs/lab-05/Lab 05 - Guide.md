# Lab 5 - Tools, schemas and chains

## Goal

So far the model has answered only from what it learned in training. An on-call tool needs more: live numbers from your
monitoring, answers in a shape your code can trust, and prompts you can reuse. In this lab you add three upgrades to a
plain call: function calling, a Pydantic schema check and a LangChain chain.

This lab is the short, hands-on version of Module 5.

## Before you start

- **Keys:** an OpenAI API key in the `.env` file in the lab folder (`OPENAI_API_KEY`). The model is `gpt-4o-mini`.
  The lab makes about eight small calls and costs well under one cent.
- **Setup:** if your computer is not set up yet, follow the setup guides 03 (Install Python, VS Code and the Jupyter
  extension), 04 (Create the virtual environment and install the requirements) and 05 (Create the `.env` file and run the
  smoke test). This lab also uses `pydantic`, `langchain-openai` and `langchain-core`; they are in `requirements.txt`.
- **Files:** `labs\lab-05\lab.ipynb`. No data files are needed.
- Run the cells from top to bottom. The `%pip install` cell at the top is optional and stays commented out.

## Steps

### Step 0 - Setup and the problem: without tools, the model guesses

**What you do:** run the setup cell (it prints nothing), then ask "What is checkout-service's p99 latency right now?".

**What you should see:**

```
I don't have real-time data access to provide current metrics like the p99 latency of a specific service. You would need to check your monitoring tools or dashboards for that information.
```

**What it means:** the model has no access to your systems. Here it says so honestly; with another prompt it might make a
number up. Either way it cannot help with a live question.

### Step 1 - Function calling: the model asks, your code runs

**What you do:** run the cell that describes the tool `get_service_metrics` to the model, runs the tool when the model asks
for it, and sends the result back.

**What you should see:**

```
finish_reason: tool_calls | tool: get_service_metrics | args: {"service":"checkout-service"}

Answer: The current p99 latency for the checkout-service is 812 milliseconds.
```

**What it means:** the model did not run anything. It replied with a request: this tool, with this argument, which it took
from the question. Your code ran the tool (here it returns fixed numbers; in real work it would query your monitoring)
and sent the result back as a `tool` message. The final answer uses the real number, 812 ms. Your code stayed in control
the whole time and could have refused the call.

### Step 2 - Pydantic: check the shape at the door

**What you do:** run the cell that defines the `Incident` schema, validates the model's JSON with it, and then tries a
deliberately bad record.

**What you should see:**

```
Valid: service='checkout-service' severity='SEV2' customer_impact=0.8 rollback_recommended=True

Rejected bad data: 2 problems, for example: String should match pattern '^SEV[1-4]$'
```

**What it means:** the bad record (severity `SEV9`, impact `40`) is stopped with a clear message, before it reaches the
rest of your system. Now look closely at the valid record: the incident text said 40% of requests were failing, but the
model wrote `customer_impact=0.8`. Pydantic accepted it, because 0.8 is between 0 and 1. Pydantic checks the shape and
the ranges, not whether the value is true. That is a job for the evaluation ideas from Lab 3.

### Step 3 - A LangChain chain: prompt | model | parser

**What you do:** run the cell that builds one chain from a prompt template, the model and a text parser, then runs it for
two engineering layers.

**What you should see:**

```
[database] First, check the database query execution plan to identify any changes in performance. Then, review server resource utilization (CPU, memory, and disk I/O) to see if there are any bottlenecks.
[network] First, check the network connectivity and latency between the client and server to identify any potential issues. Then, examine the server logs for errors or resource constraints that may be causing the timeout.
```

**What it means:** the chain was written once. `invoke()` filled in `{layer}` and `{question}`, called the model and
returned plain text. Only the input changed between the two answers.

### Step 4 - Change one thing: two steps, each a chain

**What you do:** run the cell that summarizes an incident report with one chain and turns the summary into action items
with a second chain.

**What you should see:**

```
SUMMARY: After a deployment that increased the database connection cap but not the pool size, the checkout process experienced 503 errors due to the connection pool running out under heavy load. The team rolled back the deployment, which restored normal error rates.

ACTIONS:
1. Increase the database connection pool size to match the new connection cap before redeploying the changes.
2. Conduct load testing to ensure the checkout process can handle peak traffic without exceeding the connection pool limits.
3. Implement monitoring and alerting for database connection usage to proactively identify and address potential issues in the future.
```

**What it means:** this is the two-step split from Lab 1, now as two small reusable chains. The output of the first is
the input of the second.

## Common mistakes

- Expecting the model to run the tool. It only asks; your code must run it and send the result back with the right
  `tool_call_id`.
- Forgetting to append the model's tool request message before the tool result. The API then rejects the second call.
- Treating a valid Pydantic object as a correct one. The shape can be right while the value is wrong, as with 0.8 here.
- Putting the variable parts of a prompt into the template string by hand. Use `{placeholders}` and `invoke()` instead.

## Change one thing

1. **Chains:** join the two steps into one chain with `summarize | (lambda s: {"summary": s}) | actions` and call it once
   with `{"text": report}`. You should get the same kind of action items.
2. **Tools:** add `"error_rate_pct"` to the question ("What is checkout-service's error rate right now?") and run Step 1
   again. Does the model call the same tool and answer with 4.1%?
3. **Schema:** add a field `affected_endpoints: list[str]` to `Incident` and to the system message. What does the model
   put there when the text names no endpoints?

## Where this is used in real work

- Assistants that look up live metrics, tickets or deployments before they answer.
- Intake services that validate model output with a schema before writing it to a database.
- Prompt libraries built as chains, shared and reused across tools.

## What you learned

- Function calling: the model chooses the tool and the arguments; your code runs it, so the answer uses real data.
- Pydantic: bad fields are rejected before they reach your system. It checks the shape, not whether the answer is right.
- Chains: one prompt, written once, reused on any input.

Next, Lab 6 builds your first graph: state, nodes, edges, a loop and a pause.
