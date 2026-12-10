# hermes-creatorplaybooks

Python plugin for Hermes Agent adding five read-only tools and a skill to query CreatorPlaybooks mentors and plans.

## What It Does

- **Mentor Discovery (`creatorplaybooks_mentors`, `creatorplaybooks_mentor`):** Lists or searches mentors via `GET /api/creators` and retrieves full mentor profiles (`GET /api/creator?id=<id>&expand=all`) by ID (`karpathy`), `@handle`, or display name, validating IDs against `/api/creators` first to catch typos.
- **Sourced Playbooks (`creatorplaybooks_playbook`):** Fetches mentor playbooks (`GET /api/playbook?creator=<id>`) including actions, cadence, dated examples, and `sourceUrl` citations.
- **Content Hooks & Angles (`creatorplaybooks_ideas`):** Pulls 1–20 post hooks and angles in a mentor's style via `GET /api/ideas?creator=<id>&count=<n>`.
- **Dated Goal Plans (`creatorplaybooks_goal_plan`):** Generates 7, 14, 30, 60, or 90-day (any 1–365 day) dated execution plans with optional `.ics` calendar export.
- **Guided Agent Skill (`skills/creatorplaybooks/SKILL.md`):** Exposes `skill_view("creatorplaybooks:creatorplaybooks")` to guide Hermes Agent through mentor selection, source citation, and plan generation with zero API keys or external dependencies.

## Tech Stack & Structure

- **Language & Runtime:** Python standard library (zero external PyPI dependencies), targeting Hermes Agent `>=0.21.5`
- **Testing & CI:** `pytest` (`tests/pytest.ini`, `tests/test_tools.py`) and GitHub Actions (`.github/workflows/ci.yml`)

| Path | Purpose |
| :--- | :--- |
| `__init__.py` | Plugin package initialization and Hermes registration |
| `plugin.yaml` | Hermes plugin manifest and metadata |
| `tools.py` | Five read-only CreatorPlaybooks tool implementations |
| `schemas.py` | Input/output schemas for tool definitions |
| `skills/creatorplaybooks/SKILL.md` | Agent workflow skill instructions |
| `tests/pytest.ini` & `tests/test_tools.py` | Pytest configuration and unit tests for plugin tools |

## Quickstart

Install directly with Hermes Agent (`>=0.21.5`):

```bash
hermes plugins install https://github.com/1nc0gn30/hermes-creatorplaybooks
hermes plugins enable creatorplaybooks
hermes plugins list | grep creatorplaybooks
```

Alternatively, clone into `~/.hermes/plugins/creatorplaybooks/` and run `hermes plugins enable creatorplaybooks`.

### Running Tests

```bash
git clone https://github.com/1nc0gn30/hermes-creatorplaybooks.git
cd hermes-creatorplaybooks
pytest -c tests/pytest.ini
```

---

Engineered by Neal Frazier Tech ([@1nc0gn30](https://github.com/1nc0gn30)) • [NullAI Platform](https://nullai.tech)
