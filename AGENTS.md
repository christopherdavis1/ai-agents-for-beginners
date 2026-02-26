# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is Microsoft's **AI Agents for Beginners** educational course — a Python repository with 24 Jupyter notebooks (lessons 01–11) and one Chainlit web app (lesson 11 MCP demo). There is no build step, CI test suite, or linter configured. The primary way to interact with the code is via Jupyter notebooks.

### Environment

- **Python 3.12+** with a virtual environment at `.venv`.
- Dependencies are installed via `pip install -r requirements.txt` (activate venv first).
- A Jupyter kernel named `python3` is registered from the venv. Notebooks can be run with `jupyter execute <path>` or programmatically with `nbclient`.
- `.env` file (copied from `.env.example`) holds API keys. At minimum, `GITHUB_TOKEN` is needed for GitHub Models samples; Azure credentials are needed for Azure-specific samples.

### Running notebooks

- Most notebooks require an LLM API key to execute fully (cells that instantiate an OpenAI/Azure client and invoke the agent).
- Import/setup cells (first ~5 cells) can be run without API keys to verify the environment.
- ChromaDB samples (lesson 05) use an in-process embedded vector store — no external database is needed.

### Linting / Testing

- No linter (ruff, flake8, pylint) or test framework (pytest) is configured in this repo.
- Validation is done by running notebook cells and checking outputs.

### Lesson 11 Chainlit App

- Located at `11-mcp/code_samples/github-mcp/app.py`.
- Requires Azure Search + Azure OpenAI credentials.
- Start with `chainlit run app.py` from that directory (with venv activated).
- Also requires Node.js/npx for the MCP GitHub server.

### Key gotchas

- The `requirements.txt` pins `autogen-ext==0.4.5` and `autogen-core~=0.4.5` — these must match. Upgrading one without the other causes import errors.
- ChromaDB's first run downloads the ONNX embedding model (~80 MB) to `~/.cache/chroma/onnx_models/`. This is cached after the first run.
- Some telemetry warnings from ChromaDB (`capture() takes 1 positional argument`) are harmless and can be ignored.
- The `RequestsDependencyWarning` about urllib3/chardet versions is benign and does not affect functionality.
