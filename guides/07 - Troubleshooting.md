# Guide 07 - Troubleshooting

## Purpose

This guide collects the errors learners meet most often in this course, what each one means, and how to fix it. Find the message you see, read the plain explanation, and follow the steps.

## The idea in plain words

Most errors come from one of four places. First, the key: the service does not accept who you are. Second, money or speed: you have no credit left, or you sent too much too fast. Third, the setup: the notebook runs with the wrong Python. Fourth, files on disk: a folder is missing, locked or too deep. Knowing which place an error comes from is half the fix.

---

## 1. Error 401: invalid or incorrect API key

**What you see:** an `AuthenticationError` with status 401, and a message such as "Incorrect API key provided" or "Invalid Authentication".

**What it means:** OpenAI did not accept the key. The OpenAI documentation lists these causes: a typo or an extra space in the key, a key that was deleted or revoked, a key from another organization or project, or an old key that is still cached somewhere.

**Fix:**

1. Open `.env` and check the line `OPENAI_API_KEY=sk-...your-key...`. No quotes, no spaces, nothing after the key.
2. Check that no old `OPENAI_API_KEY` is set in your system environment. `load_dotenv()` does not replace a value that is already set.
3. If in doubt, create a new key in your project (Guide 01), paste it into `.env`, and restart the kernel.

## 2. Error 429: two very different problems

A 429 error can mean two things. Read the message, because the fix is different.

### 2a. No credit left, or a spend limit reached

**What you see:** a 429 error that talks about quota, credit balance or a spend limit. The OpenAI documentation lists codes such as `credit_balance_exhausted`, `organization_spend_limit_exceeded`, `project_spend_limit_exceeded` and `api_key_spend_limit_exceeded`. The broader error type can still be `insufficient_quota`.

**What it means:** this is about money, not speed. Your prepaid credit is used up, or a hard limit you set in Guide 01 was reached.

**Fix:** add credit on the billing page, or raise the spend limit in your project or organization settings. The OpenAI documentation states that retrying billing, spend or quota errors will not restore access. Fix the credit or the limit first, then run the cell again.

### 2b. Rate limit reached

**What you see:** a `RateLimitError` with status 429 and a message such as "Rate limit reached for requests".

**What it means:** you sent too many requests or tokens in a short time. This often happens in a loop, for example when an evaluation scores many answers in a row.

**Fix:**

1. Wait a moment and run the cell again. The response may include a `Retry-After` header that says how many seconds to wait.
2. The `openai` Python package already retries a 429 error twice by default, with a short and growing pause. You can raise that number when you create the client: `OpenAI(max_retries=5)`.
3. In your own loops, pause and retry with a growing wait. This is called **exponential backoff**. Add a little randomness to each wait, called **jitter**, so that retries do not all arrive at the same moment:

   ```python
   import random, time
   import openai

   def call_with_backoff(make_call, tries=5):
       wait = 1.0
       for attempt in range(tries):
           try:
               return make_call()
           except openai.RateLimitError:
               if attempt == tries - 1:
                   raise
               time.sleep(wait + random.random())
               wait *= 2
   ```

4. Send fewer, smaller requests. The OpenAI rate-limit guide notes that failed requests also count toward your per-minute limit, so retrying without a pause makes things worse.

## 3. ModuleNotFoundError

**What you see:** `ModuleNotFoundError: No module named 'openai'`, or the same for `langchain`, `langgraph`, `chromadb`, `dotenv` or another package.

**What it means:** the notebook runs with a Python that does not have the course packages. Almost always, the kernel is not the `.venv` environment from Guide 04.

**Fix:**

1. Look at the kernel picker in the upper right corner of the notebook. It must show the `.venv` environment.
2. If it does not, click it and choose the `.venv` environment under Python Environments.
3. If the kernel is right and the error remains, the install did not finish. Open a terminal, activate `.venv`, and run `pip install -r requirements.txt` again.
4. Never install packages with `pip install` inside a notebook cell when the kernel is wrong. They would go into the wrong Python.

## 4. Kernel not found, or the .venv is missing from the list

**What you see:** VS Code asks you to select a kernel, or the `.venv` environment does not appear in the list.

**Fix:**

1. Check that both the Python and the Jupyter extensions are installed (Guide 03).
2. Open the Command Palette and run **Python: Select Interpreter**. Choose the `.venv` entry. If it is missing, choose the option to enter an interpreter path and point it at `.venv\Scripts\python.exe` on Windows or `.venv/bin/python` on macOS.
3. Reload the VS Code window, then try the kernel picker again.
4. Notebooks need the `ipykernel` package in the environment. It comes with the course requirements. If VS Code offers to install it, accept, as long as the selected environment is `.venv`.
5. If the `.venv` folder was damaged, delete it and create it again with Guide 04.

## 5. Chroma errors

Chroma is the vector database used from Module 9. It stores your data in a folder on disk.

**SQLite version error.** The Chroma documentation states that Chroma needs SQLite newer than version 3.35. Python 3.11 from python.org normally includes a new enough version. If you still see an SQLite error, check that the notebook runs on the course Python 3.11 kernel. The Chroma troubleshooting page also describes a manual fix for Windows.

**Errors from an old or locked folder.** A notebook may save the Chroma data in a folder. The course `.env` names that folder in the setting `CHROMA_PERSIST_DIRECTORY`, which is `./chroma_db` in the template. If no folder is given, Chroma's own default is `.chroma`. Errors can appear when a second notebook or an old kernel still has the same folder open, or when the folder holds data from an older run with a different shape.

**Fix:**

1. Restart the kernel of every notebook that uses Chroma, or close the notebooks you do not need.
2. Delete the Chroma data folder that the notebook names, then run the notebook again from the top. The notebook builds the data again. Delete only that folder, nothing else.

## 6. load_dotenv does not find the .env file

**What you see:** the smoke test prints `Found a .env file: False`, or the key shows `not set`.

**Fix:**

1. The file must be named exactly `.env` and sit in the `GENAI-ENG Labs` folder. `load_dotenv()` searches the notebook's folder and then the folders above it, so a notebook in `module-05` finds it.
2. On Windows, check that the file is not secretly named `.env.txt`. VS Code's file list shows the full name.
3. If you opened a notebook from a different copy of the course folder, the search starts there and will not find your `.env`. Open the notebooks from the `GENAI-ENG Labs` folder you set up.
4. After you edit `.env`, restart the kernel.

## 7. Windows: PowerShell will not run Activate.ps1

**What you see:** a message that running scripts is disabled on this system.

**Fix:** the Python documentation gives this command, which applies only to your own user account:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Open a new terminal and activate again. Or use Command Prompt with `.venv\Scripts\activate.bat`.

## 8. Windows: path too long

**What you see:** an install or file error that mentions a path, a missing file deep inside `.venv`, or a file name that is too long.

**What it means:** Windows traditionally limits a full file path to 260 characters. Some packages install files in deep folders, and a long course folder path adds to it.

**Fix:**

1. The simplest fix is a shorter path. Move the `GENAI-ENG Labs` folder closer to the drive root, for example `C:\genai-labs`, then create the `.venv` again.
2. Or allow long paths. Microsoft's documentation gives this PowerShell command, run in a terminal opened as administrator:

   ```powershell
   New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force
   ```

   Windows administrators can also switch on the policy setting "Enable Win32 long paths". Restart Windows afterwards, then run the install again.

## What you should see after a fix

Run the smoke test from Guide 05 again. When it prints your keys as `set`, shows a short answer, and shows the token counts, your setup is healthy.

---

### Checked against (checked 2026-12-11)

- https://developers.openai.com/api/docs/guides/error-codes - checked 2026-12-11 (401 messages and causes, both kinds of 429, billing codes, `insufficient_quota` as the broader type, retrying billing errors does not help)
- https://developers.openai.com/api/docs/guides/rate-limits - checked 2026-12-11 (RPM, TPM and other limits, Retry-After, backoff with jitter)
- https://developers.openai.com/cookbook/examples/how_to_handle_rate_limits - checked 2026-12-11 (exponential backoff, failed requests count toward the limit)
- https://github.com/openai/openai-python - checked 2026-12-11 (two automatic retries by default, `max_retries`)
- https://code.visualstudio.com/docs/python/environments - checked 2026-12-11
- https://code.visualstudio.com/docs/datascience/jupyter-notebooks - checked 2026-12-11 (kernel picker, ipykernel)
- https://docs.trychroma.com/docs/overview/troubleshooting - checked 2026-12-11 (SQLite newer than 3.35, Windows fix)
- https://docs.trychroma.com/docs/run-chroma/clients - checked 2026-12-11 (persistent data folder)
- https://pypi.org/project/python-dotenv/ - checked 2026-12-11
- https://docs.python.org/3/library/venv.html - checked 2026-12-11 (execution policy command)
- https://learn.microsoft.com/windows/win32/fileio/maximum-file-path-limitation - checked 2026-12-11 (260 characters, LongPathsEnabled, policy setting, reboot)
- The Chroma documentation does not describe folder locks. Section 5 describes them in general terms, from how a folder on disk is shared between running notebooks.
