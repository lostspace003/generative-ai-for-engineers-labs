# Generative AI for Engineers: labs

The hands-on lab for the Generative AI for Engineers video series. Watch a lesson, then run the same calls yourself in Python.

- **Videos:** [playlist on YouTube](https://www.youtube.com/playlist?list=PLUK2bm8OZsv4)
- **Full course:** [Gennoor Learning Studio](https://www.gennoor.com/studio/genai-eng)

## Start here

1. Select **Code**, then **Download ZIP**, and unpack it. Where a guide says `GENAI-ENG Labs`, it means this folder.
2. Follow the [guides](guides) in order: OpenAI key, Python and VS Code, virtual environment, `.env` file.
3. Open [labs/lab-01](labs/lab-01): read the lab guide, then run `lab.ipynb` from top to bottom.

## The lab

| Lab | You learn | Files |
|---|---|---|
| [1](labs/lab-01) | One model call, taken apart: messages, tokens, temperature, personas, two-step prompts and chat memory | [Guide](labs/lab-01/Lab%2001%20-%20Guide.md), [notebook](labs/lab-01/lab.ipynb) |

## Good to know

- The lab makes about twelve small calls to `gpt-4o-mini` and costs well under one cent.
- Your key goes in `.env`, never in a notebook. `.env` is never uploaded: `.gitignore` keeps it out.
- The guides mention a Tavily key, LangSmith and later labs. Lab 1 needs none of them; they belong to the full course.

© Gennoor Tech. Use these files for your own learning. Please do not resell or republish them.
