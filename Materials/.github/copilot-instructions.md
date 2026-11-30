# Copilot instructions for this repository

This workspace is a machine-learning teaching repository built around Jupyter notebooks and local datasets. Keep work focused on the repo’s educational goals and prefer notebook-first workflows unless the task clearly requires a script or package.

## Tooling guidance

Use the available MCP tool servers when they help answer questions or inspect files:

- filesystem: for reading and managing files in this workspace
- docs-langchain: for LangChain documentation and usage guidance
- reference-langchain: for API/reference lookup and examples

## Working style

- Start by checking the existing notebook and dataset structure before making changes.
- Prefer small, targeted reads and focused edits over broad repo-wide rewrites.
- Keep ML examples aligned with the teaching notebooks in the project.
- When working with notebooks, preserve the educational structure and explain key steps clearly.

## Project context

- Main teaching notebooks live under `lecture-notebooks/`
- Student work sits under `my-work/`
- Data files are in `data/datasets/`
- The project uses a Python environment with dependencies from `requirements.txt`

## Preferred workflow

1. Inspect the relevant notebook or dataset.
2. Use the filesystem tool to read only the exact files needed.
3. If documentation or API behavior is needed, consult the LangChain docs/reference tools.
4. Make the minimal change needed and validate it with the relevant command or notebook check.
