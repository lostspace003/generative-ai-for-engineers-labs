# Guide 04 - Create the virtual environment and install the requirements

## Purpose

The course uses a fixed set of Python packages, such as `openai`, `langchain`, `langgraph`, `pydantic`, `chromadb` and `tiktoken`. This guide installs them into a private space for the course, so they never clash with other Python projects on your computer. Then it tells VS Code to run the notebooks with that space.

## The idea in plain words

Imagine a toolbox just for this course. Every package the course needs goes into that box, at the exact version the course was tested with. Other projects keep their own boxes. In Python this box is called a **virtual environment**, and the course keeps it in a folder named `.venv`.

The list of packages and versions lives in a file called `requirements.txt`. One command reads the list and installs everything.

A notebook runs its code through a **kernel**, the Python process behind the notebook. You point the kernel at the `.venv` box, and every notebook in the course then uses the right packages.

## Steps

1. **Open the course folder in VS Code.** In VS Code choose File, then Open Folder, and select the `GENAI-ENG Labs` folder. Everything below happens in this folder.
2. **Open a terminal.** In VS Code choose Terminal, then New Terminal. Check that the prompt shows the `GENAI-ENG Labs` folder.
3. **Create the virtual environment.**

   Windows (PowerShell):

   ```powershell
   py -3.11 -m venv .venv
   ```

   macOS (Terminal):

   ```bash
   python3.11 -m venv .venv
   ```

   A new folder named `.venv` appears in `GENAI-ENG Labs`.
4. **Activate it.**

   Windows (PowerShell):

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   Windows (Command Prompt):

   ```bat
   .venv\Scripts\activate.bat
   ```

   macOS (Terminal):

   ```bash
   source .venv/bin/activate
   ```

   The prompt now starts with `(.venv)`. If PowerShell refuses to run the script, see "Common mistakes" below.
5. **Install the requirements.** With the environment active, run:

   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

   This downloads and installs every package the course uses. It can take a while the first time.
6. **Select the `.venv` kernel in VS Code.** Open any course notebook, for example `module-01\demos.ipynb`. Click the kernel picker in the upper right corner of the notebook. Choose Python Environments, then the environment inside `.venv`. You can also open the Command Palette and run **Notebook: Select Notebook Kernel**.
7. **Tell VS Code to use it everywhere.** Open the Command Palette and run **Python: Select Interpreter**, then choose the `.venv` entry. New terminals in this folder will then activate the environment for you.

## What you should see

- A `.venv` folder inside `GENAI-ENG Labs`.
- `(.venv)` at the start of the terminal prompt after activation.
- The install ends with a line that starts with `Successfully installed`, followed by the package names.
- The kernel picker in the notebook shows the `.venv` environment with Python 3.11.

## Common mistakes

- **PowerShell blocks `Activate.ps1`.** Windows may stop scripts from running. The Python documentation gives this fix, which applies only to your user account:

  ```powershell
  Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
  ```

  Close the terminal, open a new one, and activate again. Or use Command Prompt and `activate.bat` instead.
- **Installing before activating.** If you skip step 4, `pip` installs into your main Python, not into `.venv`. Activate first, then install again.
- **The wrong kernel.** If a notebook says a module is not found, the kernel is probably not the `.venv` one. Check the kernel picker. Guide 07 has more detail.
- **The `.venv` does not show in the kernel list.** Run **Python: Select Interpreter**, or reload the VS Code window, so that it finds the new environment.
- **Copying `.venv` to another computer.** A virtual environment is disposable. On a new computer, create it again with these steps.

---

### Checked against (checked 2026-12-10)

- https://docs.python.org/3/library/venv.html - checked 2026-12-10 (activation commands, the PowerShell execution policy command, keep `.venv` out of source control)
- https://docs.python.org/3/tutorial/venv.html - checked 2026-12-10
- https://code.visualstudio.com/docs/python/environments - checked 2026-12-10 (`.venv` discovery, Python: Select Interpreter)
- https://code.visualstudio.com/docs/datascience/jupyter-notebooks - checked 2026-12-10 (kernel picker, Notebook: Select Notebook Kernel)
- https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_execution_policies - opens, checked 2026-12-10
