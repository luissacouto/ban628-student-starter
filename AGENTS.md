# BAN628 student environment setup

When the student asks for setup, run the steps below from this repository's root. The same project commands work in Windows PowerShell and the macOS terminal.

1. Run `uv --version`. If uv is missing, use a supported method from [Astral's installation guide](https://docs.astral.sh/uv/getting-started/installation/). On Windows with WinGet, use `winget install --id astral-sh.uv --exact`. On macOS with Homebrew, use `brew install uv`. Use the official standalone installer if the package manager is unavailable. Follow the student's normal approval prompts and installation permissions. If the shell cannot find uv after installation, open a fresh shell or use the installed executable's full path. Follow up with the student if campus device restrictions prevent installation.
2. Run `uv sync --locked`. This creates or updates `.venv` using the course's locked dependencies and Python 3.13. Leave the lockfile and dependency declarations as supplied.
3. Run this notebook check. It uses the project kernel and writes the executed copy inside the ignored environment directory.

   ```text
   uv run --locked jupyter nbconvert --to notebook --execute --ExecutePreprocessor.kernel_name=python3 --ExecutePreprocessor.timeout=120 --output-dir=.venv --output=setup-check-executed.ipynb setup-check.ipynb
   ```

4. Report whether the notebook ran successfully. Give the student the command `uv run --locked jupyter lab` and the notebook name `setup-check.ipynb`. If the student asks you to start JupyterLab, keep the server bound to localhost and keep its access token private. If setup is blocked, report the exact step and any action needed from the student.

Keep all course installs in the local environment, apart from the user-level uv tool and any Python runtime it manages. Preserve existing student work. During coursework, help the student inspect generated code and test its results. The student owns the analytical choices, interpretation and recommendations.
