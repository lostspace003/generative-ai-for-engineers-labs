# Generative AI for Engineers: labs

The hands-on labs for the Generative AI for Engineers video series, Modules 1 to 6. Watch a lesson, then run the same calls yourself in Python.

- **Videos:** [playlist on YouTube](https://www.youtube.com/playlist?list=PLUK2bm8OZsv4)
- **Full course:** [Gennoor Learning Studio](https://www.gennoor.com/studio/genai-eng)

## Start here

1. Select **Code**, then **Download ZIP**, and unpack it. Where a guide says `GENAI-ENG Labs`, it means this folder.
2. Follow the [guides](guides) in order: OpenAI key, Python and VS Code, virtual environment, `.env` file. The Tavily key (guide 02) is needed for Lab 13 only.
3. Open [labs/lab-01](labs/lab-01): read the lab guide, then run `lab.ipynb` from top to bottom. Then go on module by module, in the order of the table below.

## The labs

| Module | Lab | You learn | Files |
|---|---|---|---|
| 1. Talk to a model | [1](labs/lab-01) | One model call, taken apart: messages, tokens, temperature, personas, two-step prompts and chat memory | [Guide](labs/lab-01/Lab%2001%20-%20Guide.md), [notebook](labs/lab-01/lab.ipynb) |
| 2. Prompt engineering patterns | [2](labs/lab-02) | Prompts that give the same shape every time: few-shot examples, step-by-step working, JSON mode and a small router | [Guide](labs/lab-02/Lab%2002%20-%20Guide.md), [notebook](labs/lab-02/lab.ipynb) |
| 2. Prompt engineering patterns | [15](labs/lab-15) | JSON mode in real use cases: meeting notes, an email signature and a request turned into checked fields | [Guide](labs/lab-15/Lab%2015%20-%20Guide.md), [notebook](labs/lab-15/lab.ipynb) |
| 3. Evaluate LLM output | [3](labs/lab-03) | Measure the answer, do not guess: a rubric, a model as judge, time and cost of a call, accuracy, precision and recall | [Guide](labs/lab-03/Lab%2003%20-%20Guide.md), [notebook](labs/lab-03/lab.ipynb) |
| 4. Generate, review, decide | [4](labs/lab-04) | Write, review, then decide: a writer, a judge, a quality gate, one revision and a release check | [Guide](labs/lab-04/Lab%2004%20-%20Guide.md), [notebook](labs/lab-04/lab.ipynb) |
| 5. Tools, structured output and LangChain | [5](labs/lab-05) | Function calling, a Pydantic schema check and a LangChain chain | [Guide](labs/lab-05/Lab%2005%20-%20Guide.md), [notebook](labs/lab-05/lab.ipynb) |
| 5. Tools, structured output and LangChain | [13](labs/lab-13) | A live web search tool: the model asks, your code runs the search with Tavily | [Guide](labs/lab-13/Lab%2013%20-%20Guide.md), [notebook](labs/lab-13/lab.ipynb) |
| 5. Tools, structured output and LangChain | [14](labs/lab-14) | Pydantic for LLM apps: the gatekeeper between the model's text and your code | [Guide](labs/lab-14/Lab%2014%20-%20Guide.md), [notebook](labs/lab-14/lab.ipynb) |
| 6. Orchestrate with LangGraph | [6](labs/lab-06) | Your first graph: state, nodes, edges, a loop and a pause for a person's approval | [Guide](labs/lab-06/Lab%2006%20-%20Guide.md), [notebook](labs/lab-06/lab.ipynb) |
| 6. Orchestrate with LangGraph | [16](labs/lab-16) | Why LangGraph: one incident with chains only, then the same workflow as a graph. Do it after Lab 6 | [Guide](labs/lab-16/Lab%2016%20-%20Guide.md), [notebook](labs/lab-16/lab.ipynb) |

Labs 13, 14 and 15 also have pictures in their folders that sum up the idea on one page.

## Which video goes with which lab

The module video shows every lesson of the lab in order. The topic videos are shorter and cover one subject each. [Modules 1 to 6 in one video](https://youtu.be/ZOqL3Kc7cgE).

| Lab | Module video | Topic videos |
|---|---|---|
| 1 | [Module 1](https://youtu.be/LUjcwFW14TE) | [How LLMs Work: Tokens, Temperature, System Message](https://youtu.be/XnxaaES8p2A)<br>[Your First LLM App in Python: Call, Chain and Memory](https://youtu.be/GB-aF0HVVdk) |
| 2 | [Module 2](https://youtu.be/PlIV3gcxl9Y) | [Prompt Patterns: Few-Shot, Chain of Thought, Persona, JSON](https://youtu.be/i4GZ8PpyeUU) |
| 15 | [Module 2](https://youtu.be/PlIV3gcxl9Y) | In the module video |
| 3 | [Module 3](https://youtu.be/Q93JmJjAE3Q) | [How to Evaluate an LLM: Rubric, Judge, Cost, Accuracy](https://youtu.be/_phEW7gXs1w) |
| 4 | [Module 4](https://youtu.be/51NF9agBJPM) | [Build a Quality Gate for LLM Output in Python](https://youtu.be/itR7mYS6dKk) |
| 5 | [Module 5](https://youtu.be/Ul1XU_tZBms) | [Function Calling and Pydantic: LLM Output You Can Trust](https://youtu.be/KClTH252wqM)<br>[LangChain for Engineers: Prompts, Tools and Chains](https://youtu.be/_xnFUCnwhMo) |
| 13 | [Module 5](https://youtu.be/Ul1XU_tZBms) | In the module video |
| 14 | [Module 5](https://youtu.be/Ul1XU_tZBms) | In the module video |
| 6 | [Module 6](https://youtu.be/Rs5AQjxNdnw) | [LangGraph Step by Step: Branch, Loop, Human Approval](https://youtu.be/jf4h8bO6Crk) |
| 16 | [Module 6](https://youtu.be/Rs5AQjxNdnw) | In the module video |

## Good to know

- Every lab uses `gpt-4o-mini` with small inputs. Most make about eight to fourteen calls and cost well under one cent each.
- Lab 13 also needs a Tavily key and makes five web searches. Live results change every day, so your numbers will differ.
- Your keys go in `.env`, never in a notebook. `.env` is never uploaded: `.gitignore` keeps it out.
- The guides mention LangSmith and later labs. Labs 1 to 6 do not need LangSmith; it and Modules 7 to 12 belong to the full course on the [Gennoor Learning Studio](https://www.gennoor.com/studio/genai-eng).

© Gennoor Tech. Use these files for your own learning. Please do not resell or republish them.
