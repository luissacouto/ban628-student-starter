# BAN628 student starter

Open this folder in Codex after cloning the course starter repository. In Codex, send this message:

> Read AGENTS.md and set up BAN628 on this computer. Run the setup notebook and tell me how to open JupyterLab.

The setup uses Python 3.13 and a local virtual environment. Your first run downloads Python and course packages if needed. Codex may ask you to approve those downloads or the installation of the uv package manager.

When setup passes, run the following from the starter folder or ask Codex to run it:

```text
uv run --locked jupyter lab
```

Open `setup-check.ipynb` in JupyterLab. Select the Python kernel offered by the course environment, then choose **Kernel → Restart Kernel and Run All Cells**. The notebook should print `BAN628 setup OK` and display a plot.
