# Lab 2 - Prompts that give the same shape every time

## Goal

An on-call tool cannot use an answer that comes back in a different style every time. Your code needs one word, a correct
number or a form it can read. In this lab you see the problem with a plain question, then fix it with four prompt
techniques: examples (few-shot), step-by-step working (chain-of-thought), JSON mode and a small router.

This lab is the short, hands-on version of Module 2.

## Before you start

- **Keys:** an OpenAI API key in the `.env` file in the lab folder (`OPENAI_API_KEY`). The model is `gpt-4o-mini`.
  The lab makes about eight small calls and costs well under one cent.
- **Setup:** if your computer is not set up yet, follow the setup guides 03 (Install Python, VS Code and the Jupyter
  extension), 04 (Create the virtual environment and install the requirements) and 05 (Create the `.env` file and run the
  smoke test).
- **Files:** `labs\lab-02\lab.ipynb`. No data files are needed.
- Run the cells from top to bottom. The `%pip install` cell at the top is optional and stays commented out.

## Steps

### Step 0 - Setup and the problem: an answer in any style

**What you do:** run the setup cell (it prints nothing), then the cell that asks a general assistant to classify the log
line "Disk usage on cache-03 reached 91% of capacity." as INFO, WARNING or ERROR.

**What you should see:**

```
The log line "Disk usage on cache-03 reached 91% of capacity." should be classified as a WARNING. This indicates a potential issue that may need attention, but it does not signify an error that has occurred.
```

**What it means:** the label is right, but it is buried in two sentences. Code that checks `answer == "WARNING"` fails.
Nothing in the prompt said what shape the answer must have. A prompt with no examples like this is called zero-shot.

### Step 1 - Few-shot: three examples, one word back

**What you do:** run the `few_shot()` cell. It sends three example log lines with their one-word labels as earlier turns of
the conversation, then the real line.

**What you should see:**

```
WARNING
```

**What it means:** the model copies the pattern it sees. Three short examples fixed the format, so code can now compare
the answer with `==`.

### Step 2 - Chain-of-thought: ask for the working, then the answer

**What you do:** run the capacity cell. It asks the same question twice: once "Reply with a number only", once "Work it out
step by step, then give the final number". The right answer is 4,500 / (380 x 0.7) = 16.9, so 17 instances, plus 2 spare = 19.

**What you should see:** first

```
Number only : 17
```

then a worked answer whose last steps are:

```
3. **Add spare instances**:
   We need to add 2 spare instances for redundancy:
   \[
   \text{Total instances needed} = 17 + 2 = 19
   \]

Thus, the final number of instances required is:
\[
\boxed{19}
\]
```

**What it means:** the number-only answer forgot the 2 spare instances. In five test runs it said 17 every time. When the
model writes the working first, it reaches 19, and you can see each part of the sum, so you can check it.

### Step 3 - JSON mode: a form your code can read

**What you do:** run the cell that turns an incident note into JSON with the keys service, severity, endpoints, cause and
status.

**What you should see:**

```
{
  "service": "checkout-service",
  "severity": "SEV2",
  "endpoints": [
    "/api/v1/orders",
    "/api/v1/cart"
  ],
  "cause": "Likely connection-pool exhaustion after the latest deploy",
  "status": "now recovering"
}

Code can now read it: checkout-service is SEV2
```

**What it means:** `json.loads()` turns the text into a Python dictionary, so `record["service"]` just works. JSON mode
promises valid JSON. It does not promise the right keys or sensible values; Module 5 adds a schema check for that.

### Step 4 - Change one thing: a router

**What you do:** run the router cell. It gives each incident exactly one team from a fixed list.

**What you should see:**

```
AUTH         | Login requests fail with 401 after the token service restart.
DATABASE     | Connection pool to orders-db exhausted during the daily traffic peak.
NETWORK      | Cross-region traffic dropping packets; retries spiking.
```

**What it means:** a router is a few-shot prompt with a closed list of answers. Code can now send each incident to the
right team.

## Common mistakes

- Asking for one word without showing it. The model answers in its own style unless the prompt pins the format.
- Asking for a number only on a multi-step sum. The model skips steps; ask for the working first.
- Trusting JSON mode to give the right keys. Name the keys in the system message, and check them in code.
- Letting a router answer outside its list. Uppercase and compare the answer with the list before you use it.

## Change one thing

1. **Router:** add a fourth incident that sits between two teams, for example "Queries slowed right after a config
   change." If it goes to the wrong team, add one more example line to the system message and run again.
2. **Few-shot:** remove the WARNING example from `few_shot()` and run it on the disk line again. Does the label change?
3. **JSON:** add a key `customer_impact` to the system message. What does the model put there when the note does not
   say? (This is why Module 2 tells the model to use `null` when a value is not given.)

## Where this is used in real work

- Log and alert classifiers that must return one label, every time.
- Capacity and cost estimates, where the working must be visible for review.
- Ticket and incident intake that turns plain written messages into fields for a tracker.
- Routing incidents and requests to the right team or queue.

## What you learned

- Few-shot examples pin the format: one word instead of a paragraph.
- Chain-of-thought makes sums right and checkable.
- JSON mode gives output a program can use.
- A router is a few-shot prompt with a fixed list of labels.

Next, Lab 3 puts a number on how good an answer is.
