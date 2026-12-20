# Lab 3 - Measure the answer, do not guess

## Goal

"It looks fine" is not a test. Before an on-call tool goes live, you want numbers: how good the answer is, how long it
takes, what it costs and how often it is right. In this lab you write a rubric, let a second model call score answers
against it, time and price one call, and score a classifier with accuracy, precision and recall.

This lab is the short, hands-on version of Module 3.

## Before you start

- **Keys:** an OpenAI API key in the `.env` file in the lab folder (`OPENAI_API_KEY`). The model is `gpt-4o-mini`.
  The lab makes about nine small calls and costs well under one cent.
- **Setup:** if your computer is not set up yet, follow the setup guides 03 (Install Python, VS Code and the Jupyter
  extension), 04 (Create the virtual environment and install the requirements) and 05 (Create the `.env` file and run the
  smoke test).
- **Files:** `labs\lab-03\lab.ipynb`. No data files are needed.
- Run the cells from top to bottom. The `%pip install` cell at the top is optional and stays commented out.

## Steps

### Step 0 - Setup

**What you do:** run the setup cell. It loads your key and defines the `chat()` helper from Lab 1.

**What you should see:** nothing. A setup cell that prints nothing has worked.

### Step 1 - A rubric: agreed criteria, each scored 1 to 5

**What you do:** run the cell that defines `RUBRIC` and prints it.

**What you should see:**

```
correctness   Is it technically right? 1 = clear errors, 5 = fully correct.
completeness  Does it cover the task? 1 = misses most, 5 = nothing missing.
actionable    Could an engineer act on it now? 1 = full rewrite, 5 = use as-is.
```

**What it means:** each criterion has a meaning for 1 and for 5. Two reviewers, or a person and a model, now score
against the same written rules.

### Step 2 - An LLM judge: a second call scores the first one

**What you do:** run the `judge()` cell. It scores a strong answer and a vague answer to "How do we stop checkout timing
out when the fraud service is slow?". The judge runs at temperature 0 and returns JSON.

**What you should see:**

```
strong {'correctness': 4, 'completeness': 3, 'actionable': 4}
vague {'correctness': 2, 'completeness': 1, 'actionable': 1}
```

**What it means:** the judge separates the two answers by a wide margin, so it is useful. It is also strict: the strong
answer gets a 3 for completeness. If the judge gave both answers similar scores, you would fix the rubric or the judge
prompt before trusting it.

### Step 3 - Time and cost: the stopwatch and the bill

**What you do:** run the cell that times one short call and prices it on two models.

**What you should see:**

```
1336 ms, 14 tokens in, 34 out
  on gpt-4o-mini  this call costs $0.000023
  on gpt-4o       this call costs $0.000375
```

**What it means:** the same call costs about sixteen times more on the larger model. One call is a tiny amount; a
million calls a month is not. The prices in the cell are examples, so check the current OpenAI price list before you rely
on them. Your time in milliseconds will differ from run to run.

### Step 4 - Accuracy, precision and recall against an answer key

**What you do:** run the cell that classifies six log lines with known labels and compares the model's answers with the key.

**What you should see:**

```
accuracy: 1.0
INFO     precision 1.00  recall 1.00
WARNING  precision 1.00  recall 1.00
ERROR    precision 1.00  recall 1.00
```

**What it means:** every line was right, so every score is 1.00. That says the six lines are too easy, not that the model
is perfect. Precision asks: of everything the model called ERROR, how much really was ERROR? Recall asks: of the real
ERROR lines, how many did it catch? They only become interesting when the test set has hard lines; the second exercise
below adds some.

## Common mistakes

- Scoring without written criteria. "Looks good" changes from reviewer to reviewer and from day to day.
- Trusting a judge you have never tested. Check that it tells a strong answer from a weak one first.
- Running the judge at a high temperature. Its scores then move from run to run.
- Reporting accuracy alone. It hides which class the model misses and which it over-calls.
- Testing on a handful of easy examples and calling the model perfect.

## Change one thing

1. **Rubric:** add a fourth criterion, for example
   `"safety": "Could following it cause harm? 1 = unsafe, 5 = safe."`, and run Steps 1 and 2 again. Does the vague answer
   score low on it too?
2. **Harder data:** add two tricky lines to `DATA` in Step 4, for example
   `("Login took 4 s, above the 2 s target.", "WARNING")` and `("Payment retried and then succeeded.", "INFO")`. Which class
   loses precision or recall first?
3. **Cost:** change the question in Step 3 to ask for a three-paragraph answer. How do the output tokens and the cost change?

## Where this is used in real work

- Review rubrics for generated documents, shared by people and automated judges.
- Automated regression tests that score a prompt change before it ships.
- Model choice: comparing cost and latency per call across models.
- Monitoring a classifier in production with precision and recall per class.

## What you learned

- A rubric turns "looks fine" into scores with a meaning.
- A judge applies the rubric automatically, and can tell a strong answer from a vague one.
- Cost per call makes model choice a number.
- Precision and recall show which mistakes the model makes, not just how many.

Next, Lab 4 puts a writer and this judge together, with a gate that decides when a document is ready.
