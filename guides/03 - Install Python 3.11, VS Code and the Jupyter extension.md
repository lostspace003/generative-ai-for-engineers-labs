# Guide 03 - Install Python 3.11, VS Code and the Jupyter extension

## Purpose

The course notebooks run on your own computer. You need three things: Python itself, an editor called Visual Studio Code (VS Code), and two VS Code extensions that let it run Python notebooks. This guide installs all three on Windows or macOS.

## The idea in plain words

Python is the engine that runs the code. VS Code is the workshop where you open and edit the notebooks. The **Python extension** teaches VS Code about Python. The **Jupyter extension** lets VS Code open notebook files, the `.ipynb` files, and run them one cell at a time.

The course was built and tested on Python 3.11. Newer versions may work, but 3.11 is the version the course files were run on.

## Steps on Windows

1. **Download Python 3.11.** Open python.org, go to Downloads, then Windows. The last Python 3.11 release with a Windows installer is 3.11.9. Download its Windows installer (64-bit).
2. **Run the installer and tick the PATH box.** On the first screen, tick the box that adds Python to PATH. In recent installers it reads "Add python.exe to PATH". This lets you type `python` and `pip` in any terminal. Then choose Install Now.
3. **Long folder paths.** Windows has a limit on how long a file path can be. Some packages install files in deep folders. If an install later fails with a path error, Guide 07 shows how to allow long paths.
4. **Check the install.** Open a new PowerShell window and run:

   ```powershell
   py -3.11 --version
   python --version
   ```

   Both should print `Python 3.11.9`. If `python` prints a different version, `py -3.11` still reaches 3.11, and Guide 04 uses it.
5. **Install VS Code.** Download it from code.visualstudio.com and run the installer with the default options.
6. **Install the two extensions.** Open VS Code. Open the Extensions view from the left bar. Search for **Python** (publisher Microsoft) and install it. Then search for **Jupyter** (publisher Microsoft) and install it.

## Steps on macOS

1. **Download Python 3.11.** Open python.org, go to Downloads, then macOS. The last Python 3.11 release with a macOS installer is 3.11.9. Download the macOS installer and run it. The system Python that comes with macOS is not suitable for this course.
2. **Check the install.** Open Terminal and run:

   ```bash
   python3.11 --version
   ```

   It should print `Python 3.11.9`.
3. **Install VS Code.** Download it from code.visualstudio.com, open the download, and move Visual Studio Code into your Applications folder.
4. **Install the two extensions.** Open VS Code, open the Extensions view, then install **Python** and **Jupyter**, both published by Microsoft.

## What you should see

- The version check prints `Python 3.11.9`.
- In VS Code, the Extensions view lists Python and Jupyter as installed.
- When you open any `.ipynb` file in VS Code, it opens as a notebook with cells, and a kernel picker appears in the upper right corner.

## Common mistakes

- **The PATH box was not ticked.** On Windows, `python` is then not found. Run the installer again, choose Modify, and turn on the option that adds Python to PATH. You can also use `py -3.11` instead of `python`.
- **The Microsoft Store opens when you type `python`.** That is a Windows shortcut, not real Python. Use `py -3.11`, or open "Manage App Execution Aliases" from the Start menu and switch off the python aliases.
- **Several Python versions installed.** That is fine. Guide 04 creates the course environment from 3.11 explicitly.
- **Only one of the two extensions installed.** You need both Python and Jupyter.

---

### Checked against (checked 2026-12-10)

- https://www.python.org/downloads/windows/ - checked 2026-12-10 (3.11.9 is the last 3.11 entry with a Windows installer)
- https://www.python.org/downloads/macos/ - checked 2026-12-10 (3.11.9 is the last 3.11 entry with a macOS installer)
- https://docs.python.org/3.11/using/windows.html - checked 2026-12-10
- https://docs.python.org/3.11/using/mac.html - checked 2026-12-10
- https://code.visualstudio.com/docs/python/python-tutorial - checked 2026-12-10
- https://code.visualstudio.com/docs/datascience/jupyter-notebooks - checked 2026-12-10
- The exact wording of the installer screens was not on the pages fetched; apart from the PATH box, the installer is described in general terms.
