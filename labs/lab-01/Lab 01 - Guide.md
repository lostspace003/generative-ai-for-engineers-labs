# Lab 1 - One call, taken apart

## Goal

You are building small AI tools for an on-call team. Every one of those tools starts with the same thing: one call to a
language model. In this lab you take that call apart. You send a question, read the reply, count the tokens, turn the two
main dials, try three personas and split a job into two calls. At the end you give the model a memory.

This lab is the short, hands-on version of Module 1.

## Before you start

- **Keys:** an OpenAI API key in the `.env` file in the lab folder (`OPENAI_API_KEY`). The model is `gpt-4o-mini`.
  The whole lab makes about twelve small calls and costs well under one cent.
- **Setup:** if you have not set up your computer yet, follow the setup guides first: 03 Install Python, VS Code and the
  Jupyter extension; 04 Create the virtual environment and install the requirements; 05 Create the `.env` file and run the
  smoke test.
- **Files:** `labs\lab-01\lab.ipynb`. No data files are needed.
- Open the notebook in VS Code, pick the course virtual environment as the kernel, and run the cells from top to bottom.
  The first code cell (the `%pip install` line) is optional and stays commented out.

## Steps

### Step 0 - Setup

**What you do:** run the setup cell. It loads your key from `.env`, creates the `client`, reads the model name and defines
a small helper called `chat()`. The helper sends one system message and one user message and returns the reply text.

**What you should see:** nothing. A setup cell that prints nothing has worked.

**What it means:** every later step can now call the model in one line.

### Step 1 - One call: who the model is, and what you ask

**What you do:** run the cell that sends the system message "You are a senior SRE. Answer in two sentences." and the
question "What is a p99 latency?".

**What you should see:**

```
P99 latency refers to the response time threshold below which 99% of the requests in a system are completed, indicating that 99% of users experience a response time at or below this value. It is a critical performance metric for assessing the reliability and user experience of applications, especially in distributed systems.

finish_reason: stop | tokens used: 91
```

**What it means:** the system message shaped the answer (two sentences, an SRE's view). `finish_reason: stop` means the
model finished on its own. The token count covers the question and the answer together, and that is what you pay for.

### Step 2 - Tokens: what the model counts, and what you pay for

**What you do:** run the cell that counts tokens with `tiktoken`, using `o200k_base`, the tokenizer that GPT-4o models use.

**What you should see:**

```
prose: 7 characters -> 2 tokens
code : 7 characters -> 5 tokens

A 84,000-character log is 22,000 tokens: 17.2% of a 128,000-token window
```

**What it means:** the model reads text in small pieces called tokens. Seven characters of English are two tokens; seven
characters of code are five. Code, logs and config are more expensive than prose of the same length. A log of
84,000 characters already fills about a sixth of the context window, so count tokens before you send a large file.

### Step 3 - The dials: temperature and max_tokens

**What you do:** run the cell that asks "In one sentence, what is a canary deploy?" three times at `temperature=0`, then
once more with `max_tokens=5`.

**What you should see:**

```
temperature 0, three runs (should match):
  A canary deploy is a software release strategy where a new version is gradually rolled out to a small subset of users before a full deployment, allowing for monitoring and minimizing risk.
  A canary deploy is a software release strategy where a new version is gradually rolled out to a small subset of users before a full deployment, allowing for monitoring and minimizing risk.
  A canary deploy is a software release strategy where a new version is gradually rolled out to a small subset of users before a full deployment, allowing for monitoring and minimizing risk.

max_tokens=5: 'A canary deploy is' | finish_reason: length
```

**What it means:** at temperature 0 the three answers match. In another run one of them may still differ by a few words,
so temperature 0 is nearly repeatable, not exactly. With `max_tokens=5` the reply stops after five tokens and the finish
reason becomes `length`. A cut-off answer looks complete if you do not check the finish reason.

### Step 4 - Personas: same question, different first move

**What you do:** run the cell that asks one latency question ("Checkout p99 latency jumped 40% after today's deploy. What
do you check first?") to three personas.

**What you should see:**

```
Backend Engineer: Check the deployment logs for any recent changes to the code or configuration that could impact performance.
Database Engineer: Check the application logs for any errors or anomalies that occurred during or after the deployment.
Site Reliability Engineer: Check the deployment logs for any errors or changes in configuration that could impact performance.
```

**What it means:** one line in the system message changes where the model starts looking. Here the answers are close,
because the question says "after today's deploy" and every persona follows that clue. A richer persona (in Module 1 you
see longer ones) gives answers that differ more.

### Step 5 - Split a big job: summarize, then extract actions

**What you do:** run the cell that summarizes a short postmortem, then asks a second call for three action items from that
summary.

**What you should see:**

```
SUMMARY:
 Build 4471 introduced a synchronous call to the fraud-scoring service without a timeout, leading to queued checkout requests and 504 errors when the service slowed down. Rolling back the change resolved the issue and improved performance, reducing the p99 response time from 620 ms back to 180 ms.

ACTIONS:
 1. Implement a timeout for the synchronous call to the fraud-scoring service to prevent queued requests.
2. Conduct a performance review of the fraud-scoring service to identify potential bottlenecks.
3. Monitor response times closely after any future changes to ensure performance remains optimal.
```

**What it means:** the output of call one is the input of call two. The second call never sees the postmortem, only the
summary. If the summary missed the missing timeout, the first action item would be missing too. Small steps like this are
easy to check one at a time.

### Step 6 - Change one thing: an agent that remembers

**What you do:** run the cell with the `history` list and the `ask()` function. It asks about 504 errors, then asks "What
was the error code I mentioned?".

**What you should see:** a list of troubleshooting steps for 504 errors, and then:

```
You mentioned the error code 504.
```

**What it means:** the model has no memory between calls. Your code keeps every message in `history` and sends the whole
list each time. That list is the memory.

## Common mistakes

- Reading the reply without checking `finish_reason`. A reply cut off by `max_tokens` looks like a finished one.
- Sending a whole log file without counting its tokens first. The call fails, or costs far more than expected.
- Expecting temperature 0 to give exactly the same sentence every time. It is nearly repeatable, not exactly.
- Putting the API key in the notebook. Keep it in the `.env` file, which you never share.
- Forgetting to append the assistant's reply to `history`. The next turn then cannot refer to it.

## Change one thing

1. **Memory:** in the last cell, delete the line marked `this line is the memory` and run the cell again. The model still
   sees your two questions, but not its own earlier answer. Ask "Which of your steps should I try first?" and watch it fail.
2. **Budget:** in Step 3, try `max_tokens=20` and then `max_tokens=60`. At which value does the finish reason change from
   `length` to `stop`?
3. **Personas:** in Step 4, give each persona one more sentence, for example "You always check the connection pool
   first." for the database engineer. How much more do the three answers differ now?

## Where this is used in real work

- Short technical answers in an internal portal: one call with a system message.
- Pre-flight checks that count tokens and refuse or split inputs that would not fit.
- Repeatable classifiers at temperature 0, and brainstorming helpers at a higher temperature.
- Postmortem tools that summarize an incident and then draft the follow-up tickets.
- Chat assistants for on-call engineers, which keep the conversation in a message list.

## What you learned

- A call is a list of messages in, and one reply out.
- Tokens decide the cost and whether a document fits.
- Temperature 0 gives nearly repeatable answers; `max_tokens` cuts replies short, and the finish reason then says `length`.
- A system message changes the focus; splitting a job makes each step simpler and checkable.
- Memory is just the message list you send back.

Next, Lab 2 makes the answers come back in the same shape every time.
