# Research-Challenger

Researcher, challenger, and editor agents review supplied local evidence. Citation validation rejects unknown source IDs. Citation existence does not prove factual support. Bundled sources are fictional; this version does not browse the web.

Requires Python 3.10+. No third-party dependencies.

```bash
python research_challenger.py
python -m unittest discover -s tests -v
```

Default mode uses scripted demo responses, not live AI. Reports and decision traces are saved under `work/`.

For live AI, set `OPENAI_API_KEY` in your environment, optionally `OPENAI_MODEL` (default `gpt-4.1-mini`), then run:

```bash
python research_challenger.py --live
```

Live mode sends supplied code/evidence to OpenAI and incurs API usage. Live API calls have not been verified with credentials. Errors stop the run; there is no silent demo fallback. Never commit credentials. Use `--out` to choose the report directory.

Custom evidence: pass `--question "Your question" --sources path.json`. Sources are JSON arrays with unique `id`, `title`, and `text` strings.

Tests and CI cover the bundled workflow and invalid inputs. Earlier user-specific test steps were unavailable and remain pending.

---

## Architecture & Repository Map

```mermaid
flowchart TD
    root["Research-Challenger"]
    root --> n0[".github/ (1 files): GitHub Actions workflows"]
    root --> n1["examples/ (1 files): Example inputs"]
    root --> n2["tests/ (1 files): Automated tests"]
    root --> n3["engine.py: Python source module"]
    root --> n4["research_challenger.py: Python source module"]
    root --> ci[".github Workflows (CI)"]
```

## Project Overview

| Attribute | Details |
| --- | --- |
| **Repository** | `Research-Challenger` |
| **Status** | Active repository |
| **Files (tracked scope)** | 8 |
| **Primary Languages** | Python (3) |
| **Tests** | Included |
| **CI / Workflows** | GitHub Actions |
| **License** | Present (`LICENSE`) |

## Repository Structure

| Path | Type | Files | Purpose |
| --- | --- | ---: | --- |
| `.github/` | Directory | 1 | GitHub Actions workflows and templates |
| `examples/` | Directory | 1 | Example inputs and usage demos |
| `tests/` | Directory | 1 | Automated test suite |
| `.gitignore` | File | 1 | Git ignore rules |
| `engine.py` | File | 1 | Python source module |
| `LICENSE` | File | 1 | License terms |
| `README.md` | File | 1 | Project documentation |
| `research_challenger.py` | File | 1 | Python source module |

## Quick Reference Commands

| Task | Command |
| --- | --- |
| **Run tests** | `pytest` or `python3 -m unittest discover -s tests` |
