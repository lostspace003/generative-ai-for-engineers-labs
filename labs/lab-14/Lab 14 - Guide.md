# Lab 14 - Pydantic for LLM apps

## Goal

A model returns text. Your code needs reliable data: a week number that really is a number, a status that is one of three
allowed values. Pydantic is the bridge between the two. You describe the shape of your data once, as a Python class, and
Pydantic checks every value that comes in. Think of it as a gatekeeper between the model and your code: good data becomes a
typed object, bad data stops with a clear error.

The picture `Lab 14 - Pydantic gatekeeper flow.png` shows this flow, and `Lab 14 - Pydantic cheat sheet.png` sums up six
patterns you will use again and again.

## Before you start

- Steps 1 to 8 need no key. Steps 9 and 10 need `OPENAI_API_KEY` in the `.env` file at the top of the lab folder. Guides:
  `guides\01 - Get your OpenAI account and API key.md` and `guides\05 - Create the .env file and run the smoke test.md`.
- The course packages installed in your virtual environment: `guides\03 - Install Python 3.11, VS Code and the Jupyter extension.md`
  and `guides\04 - Create the virtual environment and install the requirements.md`.
- Files: `labs\lab-14\lab.ipynb` and the two pictures next to it.
- The examples use a small project tracker: a client, an engagement with a phase and a week number, risks and sales leads.

## Steps

### Step 1 - Your first model

**What you do:** define `Engagement` with three typed fields and create one.

**What you should see:**

```
client='Acme Healthcare' week=3 total_weeks=8
Acme Healthcare 3 8
{'client': 'Acme Healthcare', 'week': 3, 'total_weeks': 8}
{"client":"Acme Healthcare","week":3,"total_weeks":8}
```

**What it means:** one class gives you a real Python object, a dictionary and JSON, all from the same definition.

### Step 2 - Bad data raises a ValidationError

**What you do:** create an `Engagement` with `week="three"` and `total_weeks=None`.

**What you should see:**

```
2 errors
- week: Input should be a valid integer, unable to parse string as an integer  (got 'three')
- total_weeks: Input should be a valid integer  (got None)
```

**What it means:** Pydantic reports every problem at once, each with the field, the value it got and what it wanted.

### Step 3 - Parse JSON text straight from a model

**What you do:** call `Engagement.model_validate_json(raw)` on a JSON string.

**What you should see:**

```
Engagement -> 4 (a real int, so maths works)
```

**What it means:** one call parses and validates. This is the method you will use most with model output.

### Step 4 - Conversion: what Pydantic fixes, and what it refuses

**What you should see:**

```
client='Acme' week=3 total_weeks=8
Refused: Input should be a valid string
Strict mode: Input should be a valid integer
```

**What it means:** by default Pydantic converts safe cases, such as the text `"3"` into the number 3. It refuses unsafe
guesses, such as the number 2 for a text field. With `strict=True` it refuses every conversion.

### Step 5 - Rules on fields: Literal, Optional, Field()

**What you should see:**

```
client='Acme' week=3 sentiment='positive' risks=[] next_meeting=None
- client: String should have at least 2 characters
- week: Input should be less than or equal to 52
- sentiment: Input should be 'positive', 'neutral' or 'negative'
```

**What it means:** `Literal` allows only exact values, `Optional` allows a missing value, and `Field()` adds limits and a
description.

### Step 6 - Nested models and lists

**What you should see:**

```
Path: risks.1.severity -> Input should be 'low', 'medium' or 'high'
```

**What it means:** Pydantic checks every level and tells you the exact path: the second risk has a severity that is not allowed.

### Step 7 - Custom validators: clean up or reject

**What you should see:**

```
client='Acme' phase='Phase 2' week=3 total_weeks=8
Rejected: Value error, week 9 is after total_weeks 8
```

**What it means:** a field validator repaired `2` into `"Phase 2"`. A model validator compared two fields and refused a week
after the end of the engagement. You decide, field by field, what to repair and what to refuse.

### Step 8 - One model, three jobs: it is also a JSON Schema

**What you do:** print `Update.model_json_schema()`.

**What you should see:** a JSON Schema with the types, the limits (`minimum`, `maximum`, `minLength`), the allowed values
(`enum`) and your descriptions, ending with:

```
  "required": [
    "client",
    "week",
    "sentiment"
  ],
  "title": "Update",
  "type": "object"
}
```

**What it means:** this is the same format used to describe tools in function calling (Lab 13). Write the shape once, then use
it to tell the model what to return, to check what comes back, and to use the result in code.

### Step 9 - With the model: Structured Outputs

**What you do:** pass the class itself as `response_format` to `client.chat.completions.parse()`, with the note "Quick update on
Acme Healthcare: we're in phase 2, week 3 of 8. Client is happy with progress."

**What you should see:**

```
EngagementUpdate client='Acme Healthcare' phase='Phase 2' week=3 total_weeks=8
{
  "client": "Acme Healthcare",
  "phase": "Phase 2",
  "week": 3,
  "total_weeks": 8
}
```

**What it means:** the API enforces the schema, and `.parsed` is already a validated `EngagementUpdate`. No text to parse, no
retry needed.

### Step 10 - With JSON mode: validate, and retry with the error

**What you do:** run `extract()` twice on "Met Globex today. They have about $250k to spend and want a proposal next week." The
second run starts from a deliberately broken first answer, so you can watch the retry.

**What you should see:**

```
Attempt 1 passed.
company='Globex' budget_usd=250000 stage='proposal'

Attempt 1 failed:
2 validation errors for Lead
budget_usd
  Input should be a valid integer, unable to parse string as an integer [type=int_parsing, input_value='about 250k', input_type=str]
    ...
stage
  Input should be 'new', 'qualified', 'proposal', 'won' or 'lost' [type=literal_error, input_value='proposal requested', input_type=str]
    ...

Attempt 2 passed.
company='Globex' budget_usd=250000 stage='proposal'
```

**What it means:** Pydantic's error message is precise enough for the model to fix its own answer. The loop sends the bad
answer and the errors back, and the second attempt is valid. Cap the number of tries, and send what still fails to a person.

## Common mistakes

- Using `json.loads()` and trusting the result. Valid JSON is not the same as the right fields and types.
- Catching `ValidationError` and silently dropping the record. Log it, retry with the error, or send it to a person.
- Turning on `strict=True` for model output without thinking. Models often send `"3"` for a number; lax mode fixes that safely.
- Writing the schema twice, once in the prompt and once in code. Use `model_json_schema()` and keep one class.
- Retrying without a cap. A model that cannot fix its answer would loop forever.

## Change one thing

1. In Step 5, change `week=60` to `week=52` and run it again. Which errors are left?
2. In Step 7, add a `@field_validator` that strips spaces from `client` and makes it title case.
3. In Step 9, add a field `risks: List[str]` to `EngagementUpdate`, add "worried about data quality" to the note, and run the
   Structured Outputs call again.

## Where this is used in real work

- Any app that stores model output: trackers, CRMs, ticket systems, databases.
- Tool and function calling: the same class describes the tool's parameters and checks them.
- Data extraction pipelines, where bad records must stop with a clear reason instead of flowing on silently.

## What you learned

- A Pydantic class describes the shape of your data once.
- It checks every value, converts safe cases, refuses unsafe ones and reports the exact path of each error.
- The same class is a JSON Schema: it tells the model what to return, checks the answer and gives you a typed object.
- With Structured Outputs the API enforces the schema; with JSON mode you validate and retry with the error.

Next, Lab 15 uses JSON mode and Pydantic together on three real tasks.
