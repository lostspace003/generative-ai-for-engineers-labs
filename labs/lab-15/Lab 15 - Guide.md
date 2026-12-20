# Lab 15 - JSON mode in real use cases

## Goal

Notes, emails and requests arrive as messy human text. The next system, a tracker, a CRM or a team queue, needs clean fields.
In this lab a model turns the text into JSON, and Pydantic checks it before anything is stored or routed. There are three real
use cases, and each one runs on its own.

The pattern is the same every time: connect, define the schema as a Pydantic class, take messy input, call the model in JSON
mode (`response_format={"type": "json_object"}`), then parse and validate. JSON mode promises valid syntax. It does not promise
your schema. That is the whole lesson of this lab.

## Before you start

- Your OpenAI API key in the `.env` file at the top of the lab folder (`OPENAI_API_KEY`). Guides:
  `guides\01 - Get your OpenAI account and API key.md` and `guides\05 - Create the .env file and run the smoke test.md`.
- The course packages installed in your virtual environment: `guides\03 - Install Python 3.11, VS Code and the Jupyter extension.md`
  and `guides\04 - Create the virtual environment and install the requirements.md`.
- Files: `labs\lab-15\lab.ipynb` and four pictures: one per use case (the code and an example output), and
  `Lab 15 - Token tracking, streaming versus non-streaming.png` for later reference.
- Lab 14 (Pydantic) explains the validation used here.

## Steps

### Use case 1a - A vague prompt: key names only

**What you do:** extract an engagement update from meeting notes ("Met Acme Healthcare today. Phase 2 kicked off; we're in week
3 of 8. ...") with a prompt that lists the keys but not their types.

**What you should see:**

```
Schema problem: 1 validation error for EngagementUpdate
phase
  Input should be a valid string [type=string_type, input_value=2, input_type=int]
```

**What it means:** the model guessed that "Phase 2" means the number `2`, but the schema says `phase` is text. The model does not
make this mistake every time; if your run passes, cell 1b still shows the error.

### Use case 1b - Why it happened: syntax right, schema wrong

**What you do:** replay the wrong answer, with no API call.

**What you should see:**

```
1) Is it valid JSON?  -> dict parsed fine: SYNTAX OK
2) Does it match the schema? -> NO: SCHEMA WRONG
1 validation error for EngagementUpdate
phase
  Input should be a valid string [type=string_type, input_value=2, input_type=int]
```

**What it means:** JSON mode kept its promise: the syntax is valid. Only validation notices the wrong type. Without it, `2` would
go straight into the tracker.

### Use case 1c - The fix: state the type of every field

**What you do:** run the same code with a prompt that gives every key its type, for example `phase (string, e.g. 'Phase 2')`.

**What you should see:**

```
{
  "client": "Acme Healthcare",
  "phase": "Phase 2",
  "week": 3,
  "total_weeks": 8,
  "sentiment": "positive",
  "risks": [
    "data quality concerns"
  ],
  "next_meeting": "Friday"
}
```

**What it means:** a precise prompt prevents most schema errors; validation catches the rest. You need both.

### Use case 2 - CRM population: an email signature to a contact record

**What you do:** extract a contact from "Thanks, Priya Sharma | VP Operations, Northwind Logistics | priya.s@northwind.com |
+44 20 7946 0123".

**What you should see:**

```
{
  "name": "Priya Sharma",
  "title": "VP Operations",
  "company": "Northwind Logistics",
  "email": "priya.s@northwind.com",
  "phone": "+44 20 7946 0123"
}
```

**What it means:** every field landed in its own place and passed validation, so it is safe to insert into the CRM.

### Use case 3 - Brief routing: an incoming request to the right team's queue

**What you do:** classify "We need a cost-reduction analysis of our warehouse network before the board meeting on the 20th.
Urgent." The schema allows only a few exact values (`Literal`), and the prompt says to copy the deadline exactly as written.

**What you should see:**

```
{
  "practice": "operations",
  "urgency": "high",
  "deadline": "20th",
  "summary": "A cost-reduction analysis of the warehouse network is needed before the upcoming board meeting."
}

Routed to: ops-team-queue
```

**What it means:** the router used `brief.practice`, a value Pydantic had already checked. The deadline is copied, not invented:
without that instruction, a model can turn "the 20th" into a full date with a made-up month and year. If the model had returned
a practice that does not exist, the request would go to a person instead of a wrong queue.

## Common mistakes

- Thinking JSON mode returns your schema. It only promises valid JSON syntax.
- Listing key names without types in the prompt. The model then guesses, as in use case 1a.
- Forgetting the word "JSON" in the prompt. JSON mode requires it, and the API rejects the call without it.
- Routing on an open text field. Use a `Literal` so only allowed values get through.
- Letting the model fill in values the text does not give, such as a full date. Ask it to copy, or to return null.

## Change one thing

1. In use case 2, remove the phone number from `signature` and run it again. Does `phone` come back as `null`, and does
   validation still pass?
2. In use case 3, change `request` to a request about a new mobile app and check which queue it goes to.
3. In use case 3, add `"finance"` to the `Literal` and to `QUEUES`, but not to the prompt. What does the model choose for a
   budgeting request, and why?

## Where this is used in real work

- Turning meeting notes, emails and chat messages into tracker records.
- Filling a CRM from email signatures and contact forms.
- Routing incoming requests and tickets to the right team, with a person as the fallback.
- Any place where a model's answer feeds another system.

## What you learned

- JSON mode promises valid JSON syntax, not your schema.
- State every type in the prompt: it prevents most schema errors.
- Validate with Pydantic before storing or routing: it catches the rest.
- `Literal` fields make routing safe: only allowed values get through.

Use the same pattern whenever a model's answer feeds another system. Next, Lab 16 shows why LangGraph exists: one
workflow built first with LangChain, then with LangGraph.
