# Agent Guidelines for TECH2-H26

- This file contains project-specific instructions for AI agents working in this repository.

## Python Environment

- The Python code in this repository is intended to be run with the `TECH2` conda environment, which is already present on the system.
- Conda manages this environment: do not install any additional packages into it, and do not use `pip` to install packages.
- The targeted Python version is `3.14`.

## Code Style & Formatting

- **Quote style**: Use single quotes (`'...'`) for strings.
- **Docstrings**: Use NumPy style docstrings.
- **Formatting & Linting**: Always use `ruff` from the `TECH2` conda environment (`conda run -n TECH2 ruff ...`) for code formatting and linting to ensure consistent formatting across systems and prevent version mismatches.

## Code & Plans

- **Plans**: Use well-structured markdown (headings) and brief bullet points, not prose.
- **Tests**: No useless unit tests. Test real logic only.
- **Error handling**: No unnecessary error checking or parameter validation in internal code. Validate only at system boundaries (user input, files, network).
- **Structure**: Write modular code: small functions with one job, not one long script.
- **Comments**: Add line comments explaining complex operations. Do not comment the obvious.
