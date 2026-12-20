# Lab 13 - Live web search tool

## Goal

A language model only knows what it read during training. It cannot know today's weather, today's news or the current status of
a service. In this lab you give it a tool: a Python function, `get_weather`, that your code runs with Tavily, a web search
service built for AI apps.

The idea in plain words: you describe the tool to the model. When a question needs it, the model does not run anything. It
answers with a request: "please run this function with these arguments". Your code runs it and sends the result back, and the
model writes the final answer from that real data. This is called function calling, or tool calling.

The picture `Lab 13 - Function calling flow.png` in the lab folder shows the whole round trip, step by step.

## Before you start

- Two keys in the `.env` file at the top of the lab folder:
  - `OPENAI_API_KEY`. Guide: `guides\01 - Get your OpenAI account and API key.md`.
  - `TAVILY_API_KEY`. Guide: `guides\02 - Get a Tavily API key.md`.
  Then check them with `guides\05 - Create the .env file and run the smoke test.md`.
- The course packages installed in your virtual environment: `guides\03 - Install Python 3.11, VS Code and the Jupyter extension.md`
  and `guides\04 - Create the virtual environment and install the requirements.md`.
- Files: `labs\lab-13\lab.ipynb` and `Lab 13 - Function calling flow.png`.
- The lab makes five Tavily searches in total. Live results change every day, so your temperatures and sources will differ from
  the ones below.

## Steps

### Setup

**What you do:** run the cell that loads both keys and creates two clients, `client` for OpenAI and `tavily` for web search.

**What you should see:**

```
Connected. Model: gpt-4o-mini
```

Neither key is printed. Keep it that way.

### Step 1 - The real Python function

**What you do:** run `get_weather("Mumbai")` on its own, before the model is involved.

**What you should see:** a small dictionary with the city, a summary that Tavily writes from its sources, and up to three links.
From the real run:

```
{
  "city": "Mumbai",
  "summary": "The current temperature in Mumbai today, 10 December 2026, is reported differently by the sources. According to
              one source, the temperature is 32°C with a feels-like temperature of 33°C, ... The sources do not provide a
              definitive answer.",
  "sources": [
    "https://www.aqi.in/weather/us/india/maharashtra/mumbai",
    "https://www.thehawk.in/weather/mumbai",
    "https://www.weather2travel.com/india/mumbai/forecast"
  ]
}
```

**What it means:** the function works and returns live data. If this cell fails, the problem is the Tavily key, not function
calling.

### Step 2 - Describe the tool as JSON Schema

**What you do:** run the cell that defines `tools` (the name, the description and the `city` parameter) and
`available_functions` (the map from the tool name to the real Python function).

**What you should see:** nothing printed.

**What it means:** the description is like an entry on a menu. The model reads it to decide when to use the tool and what to pass.

### Step 3 - The model decides, and returns `tool_calls`

**What you do:** ask "What's the weather in Mumbai right now?" with the `tools` list.

**What you should see:**

```
finish_reason: tool_calls
content: None
function : get_weather
arguments: {"city":"Mumbai"}
id       : call_w6405mCEgn4x89YQupitZWa7
```

**What it means:** there is no answer text yet. The model chose the tool and filled in the argument from the question. Your id
will be different; your reply must carry the same id.

### Step 4 - Your code runs it, then sends the result back

**What you do:** append the model's message, run the function, add a `role: "tool"` message with the matching `tool_call_id`,
and call the model again.

**What you should see:** the tool result again, then:

```
finish_reason: stop
Answer: The current weather in Mumbai varies slightly depending on the source:

1. One source reports a temperature of **32°C** with a feels-like temperature of **33°C**, ...
2. Another source states the current temperature is **22°C** with clear skies, ...
3. A third source reports a maximum temperature of **31°C** with clear skies.

So, there's some discrepancy among the sources regarding the current temperature in Mumbai.
```

**What it means:** the finish reason changed from `tool_calls` to `stop`. The model wrote the answer, but every fact in it came
from your code's search. It even reports that the sources disagree, because the tool result said so.

### Step 5 - One reusable `ask()` function

**What you do:** run `ask()` on three questions. It keeps calling the model and running the tools it asks for, until the model
answers without a tool call.

**What you should see:**

```
Q: What's the weather in Mumbai right now?
  -> model asked for get_weather({'city': 'Mumbai'})
A: The current weather in Mumbai shows some discrepancies among different sources: ...

Q: Is it warmer in Delhi or London today?
  -> model asked for get_weather({'city': 'Delhi'})
  -> model asked for get_weather({'city': 'London'})
A: Today, the weather in Delhi is significantly warmer than in London. ...

Q: What is the capital of France?
A: The capital of France is Paris.
```

**What it means:** one city, one tool call. Two cities, two tool calls in the same turn (parallel tool calls), then a
comparison. No weather in the question, no tool call at all. The loop does not change; it runs whatever the model asks for.

## Common mistakes

- Expecting the model to run the function. It never does; your code runs it and sends the result back.
- Forgetting to append the model's `tool_calls` message before the `role: "tool"` messages. The API then rejects the request.
- A `tool_call_id` that does not match the call. Each result must answer the call with the same id.
- A vague tool `description`. The model uses it to decide when the tool applies.
- Printing or committing the Tavily key. Keep both keys only in `.env`.

## Change one thing

Each change needs at most one or two more searches.

1. **Weaken the description.** Change it to just `"Weather tool."` and run `ask("Should I take an umbrella in London today?")`.
   Does the model still call the tool?
2. **Add a second tool.** Write `get_news(topic)` with `tavily.search(query=f"latest news about {topic}", max_results=3,
   include_answer=True)`, add its schema to `tools` and its name to `available_functions`, then ask about a recent event.
3. **Show the sources.** Change the system message to ask the model to list the source links under its answer.

## Where this is used in real work

- Assistants that look up live facts: service status pages, release notes, prices, weather, news.
- On-call tools where the model asks your code to query monitoring, a ticket system or a runbook search.
- Any agent: tools are how a model reaches data and systems it was never trained on, while your code keeps control and keys.

## What you learned

- Function calling lets a model use live data: you describe a tool, the model asks for it, your code runs it.
- The model never runs anything and never sees your keys. It returns `tool_calls`; you send back `role: "tool"` messages with
  the matching id.
- One loop handles zero, one or several tool calls.

Next, Lab 14 makes sure that what comes back from a model is data your code can trust, with Pydantic.
