# Data Science Boilerplate

Welcome to **Data Science Boilerplate**, a reusable starting point for Python data
science projects.

## How To Use

Create a new repository from this template, then customize the project metadata and
documentation for your own use case.

Before starting development:

- Replace the TODO markers with your repository name, author information, package
  structure, and project-specific settings.
- Review `pyproject.toml` to adjust dependencies, development tools, and Ruff rules.
- Update this `README.md` with the purpose, setup, and usage instructions for your
  project.

## Installation

This project targets Python 3.11 and above.

Install dependencies in a local uv environment:

```bash
make install
```

Install the Git hooks:

```bash
make install_precommit
```

Show available commands:

```bash
make help
```

By default, `make install` creates a `.venv` environment, installs dependencies from
`pyproject.toml`, and registers an IPython kernel named `boilerplate-datascience`.

## Common Commands

Run formatting, linting, notebook cleanup, security checks, and tests through
pre-commit:

```bash
make format
```

Run tests directly:

```bash
make run_tests
```

Serve the documentation locally:

```bash
make serve_docs_locally
```

Build and deploy the documentation to GitHub Pages:

```bash
make deploy_docs
```

## Repository Structure

This template provides a practical project layout:

- `.github`: GitHub Actions workflows and pull request template.
- `bin`: Executable scripts used by Make targets or project operations.
- `config`: Static and dynamic configuration files.
- `docs`: MkDocs documentation pages.
- `lib`: Python modules for reusable project code.
- `notebooks`: Jupyter notebooks for exploration and prototyping.
- `secrets`: Local secret files ignored by Git.
- `tests`: Unit and integration tests.

## Development Workflow

The repository uses `pyproject.toml` for package metadata, dependencies, and tool
configuration. Development dependencies are defined in the `dev` dependency group.

Pre-commit hooks help keep the codebase consistent:

- [Ruff](https://docs.astral.sh/ruff/) formats code, sorts imports, and checks
  Python quality rules.
- [Bandit](https://bandit.readthedocs.io/) checks Python code for common security
  issues.
- [nbstripout](https://github.com/kynan/nbstripout) removes notebook outputs before
  commits.
- [pytest](https://docs.pytest.org/) runs the test suite on push.
- [pre-commit-hooks](https://github.com/pre-commit/pre-commit-hooks) handles basic
  file hygiene checks.

The CI workflow in `.github/workflows/ci.yaml` runs the same checks on supported
Python versions before changes are merged.

## Documentation

Documentation is built with [MkDocs](https://www.mkdocs.org/) and
[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/). Add pages under
`docs/` and update the `nav` section in `mkdocs.yaml` as the project grows.

To publish with GitHub Pages, enable Pages in the repository settings and use the
deployment workflow on the `main` branch.
