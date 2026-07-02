# pbi-workbench-hub

A local hub repository for organizing PBIP folders and building shareable Power BI Workbench components, styles, and workflows.

## Purpose

This repository is intended to be a local clone-ready hub where you can immediately start working with public PBI Workbench components and workflows.

It is designed to complement the main `PBI Workbench` repo, an agentic library for clipboard-driven Power BI editing. This repo should consume that package as a dependency and provide a place to assemble, extend, and share reusable workbench patterns.

## What this repo is for

- Organizing PBIP content in a single local workspace
- Experimenting with component, style, and workflow patterns
- Building on top of the public PBI Workbench Python package / agentic library
- Quickly creating and sharing components to the public hub

## Dependency

This repo requires the PBI Workbench Python package as a dependency.

If the package is published on PyPI, install it like a normal Python package:

```bash
pip install pbi-workbench
```

If the package is not yet published, install a local checkout in editable mode so it behaves like a real package:

```bash
pip install -e vendor/pbi-workbench
```

Or, if you already have a local clone outside this repo:

```bash
pip install -e c:\Projects\pbi-workbench
```

That makes the package importable through the normal package namespace instead of requiring raw `sys.path` insertion.

Example:

```python
from pbi_workbench import some_agentic_helper
```

The root `requirements.txt` file documents the intended dependency, and the local editable install is the development fallback.

## Local working files

Local PBIP work files should be stored inside a single subfolder `pbip-projects/` and kept out of source control.

## Contents

- `.gitignore` — repository ignore rules for local development files and environment-specific artifacts
- `.venv/` — Python virtual environment
- `hub/` — pbi-workbench hub artifacts
- `hub/**/private/` — private hub subfolders, ignored locally
- `pbip-projects/` — private workspace for the user (git ignored)
- `LICENSE` — project license

## Getting Started

1. Clone the repository.
2. Install the PBI Workbench Python package dependency from the public repo or package index.
3. Store local PBIP files under `pbip/` and work with them there.
4. Activate the Python virtual environment if needed:
   - Windows: `\.venv\Scripts\activate`
   - macOS/Linux: `source .venv/bin/activate`

## Notes

- Add project-specific documentation here as the repository structure and purpose become clearer.
