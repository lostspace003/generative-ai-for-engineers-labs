# Guide 05 - Create the .env file and run the smoke test

## Purpose

Your keys have to reach the code without ever being written into the code. This guide puts them in one private file, then runs a short test that proves everything works: the keys load, the OpenAI client starts, and one small call to gpt-4o-mini comes back.

## The idea in plain words

The course folder has a file named `.env.example`. It is a template. It lists the names of the settings the course needs, with placeholder values. You copy it to a file named `.env` and put your real keys in the copy.

Each notebook starts with a call to `load_dotenv()`. This small function reads `.env` and makes each setting available to the code as an **environment variable**. The OpenAI client then finds `OPENAI_API_KEY` on its own.

You only need one `.env` file, in the `GENAI-ENG Labs` folder. The python-dotenv documentation says `load_dotenv()` looks for `.env` in the current folder and then higher up the folder tree. A notebook in `module-05` therefore finds the `.env` one level up, in `GENAI-ENG Labs`.

A **smoke test** is a tiny first check. If it passes, the bigger pieces are likely to work too.

## Steps

1. **Copy the template.** In the `GENAI-ENG Labs` folder, copy `.env.example` and name the copy `.env`.

   Windows (PowerShell):

   ```powershell
   Copy-Item .env.example .env
   ```

   macOS (Terminal):

   ```bash
   cp .env.example .env
   ```

2. **Paste your keys.** Open `.env` in VS Code. Fill in the values after the equals signs, with no quotes and no spaces:

   ```text
   OPENAI_API_KEY=sk-...your-key...
   TAVILY_API_KEY=tvly-...your-key...
   ```

   Leave the LangSmith lines as they are. Tracing stays off unless you follow Guide 06. The Tavily key is needed only for Lab 13.
3. **Save the file.** Keep it only on your own computer.
4. **Open a notebook with the `.venv` kernel.** Create a new notebook in any module folder, or open an existing one, and make sure the kernel picker shows the `.venv` environment from Guide 04.
5. **Run the smoke test.** Paste this into a code cell and run it:

   ```python
   import os
   from dotenv import load_dotenv
   from openai import OpenAI

   # Looks for .env in this folder, then in the parent folders.
   found = load_dotenv()
   print("Found a .env file:", found)

   # Show whether each key is set. The key itself is never printed.
   for name in ["OPENAI_API_KEY", "TAVILY_API_KEY", "LANGCHAIN_API_KEY"]:
       print(f"{name}: {'set' if os.getenv(name) else 'not set'}")

   client = OpenAI()  # reads OPENAI_API_KEY from the environment
   response = client.chat.completions.create(
       model="gpt-4o-mini",
       messages=[{"role": "user", "content": "Say hello to a new engineer in one short sentence."}],
       max_tokens=20,
   )

   print("Answer:", response.choices[0].message.content)
   print("Tokens in:", response.usage.prompt_tokens,
         "| tokens out:", response.usage.completion_tokens,
         "| total:", response.usage.total_tokens)
   ```

## What you should see

This is the output of a real run. Your answer will differ slightly, because the model writes a fresh answer each time.

```text
Found a .env file: True
OPENAI_API_KEY: set
TAVILY_API_KEY: set
LANGCHAIN_API_KEY: set
Answer: Welcome aboard! Excited to have you on the team!
Tokens in: 18 | tokens out: 12 | total: 30
```

What it means:

- `Found a .env file: True` shows that `load_dotenv()` found your file.
- `set` next to `OPENAI_API_KEY` shows the key was loaded. The key itself never appears on screen.
- `LANGCHAIN_API_KEY` shows `set` only if you added a LangSmith key from Guide 06. `not set` is normal, because LangSmith is optional.
- The answer and the token counts show that a real call reached gpt-4o-mini and came back. **Usage** is the count of tokens you were billed for. `max_tokens` capped the reply at 20 tokens, so the test costs a tiny fraction of a cent.

The OpenAI API reference now names `max_completion_tokens` as the newer form of `max_tokens`. Both work with gpt-4o-mini.

## Keep the .env file private

- Never share `.env`, never send it in a chat, and never show it in a screenshot or a screen recording.
- Never commit it to Git. If you put the course folder in a repository, add `.env` and `.venv/` to `.gitignore` first.
- Never paste a key into a notebook cell. Notebooks are often shared, and their outputs keep what was printed.

## Common mistakes

- **`Found a .env file: False`.** The file is missing, or it is named `.env.txt` or `env`. On Windows, File Explorer may hide the real file extension. Check the name in VS Code's file list. The file must be called exactly `.env`.
- **`OPENAI_API_KEY: not set` although the file exists.** Check the spelling of the name, and that there is no space before or after the equals sign.
- **An old key keeps coming back.** `load_dotenv()` does not override variables that are already set in your system. If you set `OPENAI_API_KEY` system-wide earlier, that value wins. Remove the old system variable, or restart VS Code after you fix it.
- **Error 401 or 429.** See Guide 07.
- **Editing `.env` while a notebook is open.** The notebook already loaded the old values. Restart the kernel, then run the cells again.

---

### Checked against (checked 2026-12-10)

- https://pypi.org/project/python-dotenv/ - checked 2026-12-10 (search in the current folder and higher up the tree; no override of existing variables by default)
- https://developers.openai.com/api/docs/quickstart - checked 2026-12-10 (the client reads OPENAI_API_KEY from the environment)
- https://developers.openai.com/api/reference/resources/chat - checked 2026-12-10 (chat completions create, max_tokens and max_completion_tokens, usage)
- https://help.openai.com/articles/5112595 (API key safety) - checked 2026-12-10
- The sample output comes from a real run of the smoke test on 2026-12-10. The exact answer and token counts vary from run to run.
