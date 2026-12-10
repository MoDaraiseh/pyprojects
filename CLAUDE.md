# CLAUDE.md — pyprojects

Never add Co-Authored-By trailers, 'Generated with Claude Code' lines, or session links to commits, PR descriptions or tags.

Five small, self-contained Python projects in one repo, sharing one `pyproject.toml` and `uv.lock`:
a file organizer and duplicate finder (`automation/`), a books.toscrape.com scraper
(`web_scraper/`), a SQLite budget CLI (`budget_tracker/`), a numpy movie recommender on a synthetic
dataset (`recommender/`) and a Flask URL shortener (`url_shortener/`). Each folder runs on its own
and has its own README.

## Rules that always apply

- Tests run offline and never touch real files or databases: temporary folders, `tmp_path`, fake
  HTTP sessions, `SNIP_DB` pointed at a temp file (`tests/conftest.py`).
- The scraper only targets books.toscrape.com, a practice site, and keeps its User-Agent, delay and
  retry rules. No live requests in tests.
- File tools stay safe: `organize.py` offers `--dry-run` previews (show it in examples), never
  overwrites a file, and duplicate deletion keeps the first copy.
- No real personal data: the recommender's dataset is synthetic (`build_dataset.py`, fixed seed);
  example budget entries are made up.
- No invented figures in the READMEs; test counts and outputs come from real runs.
- Commit in small, focused steps, authored as the repository owner. Push only when asked.

## Commands (repo root, uv)

```bash
uv sync                                              # .venv with Python >= 3.12 and the locked deps
uv run ruff check . && uv run ruff format --check .  # lint + format (ruff defaults)
uv run pytest -rs -W error                           # offline tests, as CI runs them
uv run python automation/organize.py sort <folder> --dry-run
uv run python budget_tracker/budget.py report
uv run python recommender/recommend.py recommend Ava
uv run python web_scraper/scrape_books.py --max-pages 3   # live, polite
uv run flask --app url_shortener/app run --debug
```

## Skills (`.claude/skills/`)

- `verify`: ruff and pytest exactly as CI runs them; before every commit.
- `add-project`: add a sixth project folder, wired into tests, README and CI.
- `dependencies`: add, bump or remove a dependency through uv and the lockfile.
- `web-scraper`: change the scraper's parsing or HTTP behaviour against offline fake pages.

## Layout

- `automation/organize.py`: `sort` (category folders, `--by-date`, `--recursive`) and `dupes`
  (SHA-256, `--delete`); stdlib only.
- `web_scraper/scrape_books.py`: requests + BeautifulSoup; writes `books.csv` / `books.json`
  next to the script (git-ignored).
- `budget_tracker/budget.py`: `add`, `list`, `report`, `budget set|check`, `delete`; SQLite at
  `budget.db` or `BUDGET_DB` / `--db`; stdlib only.
- `recommender/recommend.py` (`users`, `recommend`, `similar`) and `build_dataset.py` (writes
  `recommender/data/`, git-ignored, on first run).
- `url_shortener/app.py` + `templates/`: Flask app, JSON API `POST /api/shorten`, SQLite at
  `snip.db` or `SNIP_DB`.
- `tests/`: one `test_<module>.py` per project; `conftest.py` puts each folder on `sys.path` so
  tests import the module by name (`import budget`, `import app`).

## Conventions

- Python >= 3.12; CI (`.github/workflows/tests.yml`) runs Ubuntu and Windows with 3.12 and 3.14,
  `uv sync --frozen`, ruff, then `pytest -rs -W error` (warnings fail the run).
- Each project stays a single runnable script with an argparse CLI and a module docstring showing
  example commands; argparse validators (`positive_int`, `valid_month`, ...) turn bad input into a
  clean usage error, and tests cover them.
- Code must behave the same on Windows: use `pathlib`, explicit `encoding="utf-8"`, no
  POSIX-only calls.
- Actions are pinned to full commit SHAs; Dependabot groups minor and patch updates monthly.
