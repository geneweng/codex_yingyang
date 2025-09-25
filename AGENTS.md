# Repository Guidelines

## Project Structure & Module Organization
This repository currently ships with no runtime code; adopt the structure below as you add components to keep contributions predictable:
- `src/` — orchestration logic, shared abstractions, lightweight services.
- `agents/` — agent definitions; place each persona in `agents/<agent_name>/`.
- `configs/` — declarative YAML/JSON describing default toolchains; exclude secrets.
- `tests/` — mirror `src/` and `agents/` to keep unit, integration, and regression suites obvious.
- `assets/` — prompt templates, evaluation transcripts, and other non-code artifacts.

Keep modules small, export only the public API in `__all__`, and document complex flows with module docstrings.

## Build, Test, and Development Commands
Set up a clean Python environment before hacking:
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt  # add dependencies here as the project evolves
```
Run fast feedback loops locally:
- `pytest` runs the suite; prefer `pytest -m "not slow"` for quick checks.
- `ruff check .` enforces formatting and lint rules.
- `make typecheck` (add via `Makefile`) should delegate to `mypy src agents`.

## Coding Style & Naming Conventions
Target Python 3.11+. Use 4-space indentation, PEP 8 spacing, and trailing commas in multiline literals. Name modules and functions in `snake_case`, classes in `PascalCase`, and constants in `SCREAMING_SNAKE_CASE`. Keep agent prompt files named `prompt_<agent>.md`. Run `ruff format` prior to commits.

## Testing Guidelines
Co-locate tests with mirrors of the production package (`tests/agents/test_<agent>.py`). Use `pytest` fixtures for shared context and mark network calls with `@pytest.mark.slow`. New features require unit coverage and, when agent coordination changes, an integration scenario under `tests/integration/`. Add regression tests when fixing bugs; document skipped tests with actionable TODOs.

## Commit & Pull Request Guidelines
History is empty, so start with Conventional Commits (`feat:`, `fix:`, `docs:`) and imperative 50-character subject lines. PRs must include:
- Linked issue or context paragraph.
- Summary of agent behavior changes plus before/after transcript when applicable.
- Checklist of manual verification steps and test commands executed.

## Security & Configuration Tips
Never commit API tokens—use `.env.example` to describe required variables. Store secrets in your session manager and load them via environment files ignored by git. Review dependencies quarterly and pin versions in `requirements.txt` to avoid supply-chain drift.
