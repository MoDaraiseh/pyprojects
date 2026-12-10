---
name: verify
description: Run pyprojects' checks exactly as CI does (uv sync --frozen, ruff lint and format, pytest with warnings as errors). Use before every commit and after changing any project, test or dependency.
---

# Verify

CI (`.github/workflows/tests.yml`) runs on Ubuntu and Windows with Python 3.12 and 3.14. From the
repository root:

1. Install exactly what the lockfile pins:
   ```bash
   uv sync --frozen
   ```
   If this fails because `uv.lock` is out of date, the lockfile needs updating first (see the
   `dependencies` skill); CI would fail the same way.
2. Lint and format:
   ```bash
   uv run --frozen ruff check . && uv run --frozen ruff format --check .
   ```
   On a format failure, run `uv run ruff format .` and review the diff.
3. Tests, offline, warnings as errors:
   ```bash
   uv run --frozen pytest -rs -W error
   ```
   `-rs` lists skipped tests; there should be none. A new `DeprecationWarning` fails the run, so
   fix its cause rather than filtering it.
4. To cover the other CI Python, run the tests on it too, for example
   `uv run --frozen --python 3.14 pytest -rs -W error`.

## What this does not cover

- Windows-only behaviour (paths, file locking, encodings). Read your change with Windows in mind;
  CI checks it after the push.
- The scraper against the real site. Only if the user asks:
  `uv run python web_scraper/scrape_books.py --max-pages 1`.

## After pushing

```bash
gh run list -R MoDaraiseh/pyprojects --workflow tests.yml --limit 1
gh run watch -R MoDaraiseh/pyprojects <run-id> --exit-status
```
