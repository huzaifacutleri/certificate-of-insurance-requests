# Tech Stack

## Summary

| Area | Choice | Notes |
|---|---|---|
| Language | Python 3.11+ | Type hints everywhere |
| Data models | pydantic >= 2.5 | Used wherever data crosses a boundary, including LLM output |
| PDF rendering | reportlab >= 4.0 | `render.py` |
| Storage | SQLite (MVP), Postgres planned | `storage.py` behind `Repository` |
| HTTP API | FastAPI + uvicorn (optional extra) | Thin wrapper in `api.py` |
| LLM extraction | Anthropic SDK (optional extra) | Lazy import in `extraction/llm.py` |
| Default extractor | Rule-based, offline | No network needed |
| Tests | pytest, pypdf, httpx | Offline, under a second |
| Lint / format | ruff, line length 100 | Rules `E F I B UP` |
| Packaging | setuptools, `src/` layout | `pip install -e ".[dev,api,llm]"` |

## Layering rules

- **Core modules do not import FastAPI or the Anthropic SDK.** Those live only in `api.py` and
  `extraction/llm.py`, and the SDK import is lazy so the core runs without it.
- **`validation.py` is pure:** no I/O, no clock. `today` is passed in as a parameter.
- **All data access goes through `Repository`,** and every query is scoped by `agency_id`.

## Optional extras

```
pip install -e ".[dev]"   # pytest, ruff, pypdf, httpx
pip install -e ".[api]"   # fastapi, uvicorn
pip install -e ".[llm]"   # anthropic
```

## Configuration

Environment variables: `COI_DB`, `COI_AGENCY_ID`, `COI_AGENCY_NAME`, `COI_EXTRACTOR`
(`rules` or `llm`), `COI_LLM_MODEL`, `COI_API_KEY`. The API refuses requests when `COI_API_KEY`
is unset.

## Planned additions

Chosen to stay solo-founder friendly (see [roadmap.md](roadmap.md)):

- **Review UI:** server-rendered with FastAPI + Jinja + HTMX, avoiding a separate SPA.
- **Database:** Postgres for deployment, with backups.
- **Inbound email:** Postmark / SES / Mailgun inbound webhook posting to `POST /requests`.
- **Auth:** per-user login with roles (CSR, principal), replacing the shared API key.
- **Billing:** Stripe.
- **Deploy:** one small VM or PaaS with HTTPS.

## Conventions

- Docstring every module and public function; comment *why*, not what.
- Add a test with every behavior change.
- Mutation-check important rules by temporarily breaking them and confirming a test fails.
- Commands: `pytest`, `ruff check . && ruff format .`, `python -m coi demo`.

## Related documents

- [mission.md](mission.md)
- [roadmap.md](roadmap.md)
- [../ARCHITECTURE.md](../ARCHITECTURE.md)
