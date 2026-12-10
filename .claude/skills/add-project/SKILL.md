---
name: add-project
description: Add a new self-contained project folder to pyprojects, with a runnable CLI, its own README, offline tests and entries in the root README and tests/conftest.py. Use when the user wants another small project in this repo.
---

# Add a project

1. Create `<folder>/` (snake_case) with one main script. Follow the existing ones:
   - A module docstring that says what it does and shows example commands.
   - `from __future__ import annotations`, an argparse CLI built in `build_parser()` or `main()`,
     and `main(argv: list[str] | None = None)` so tests can call it.
   - Validators that turn bad input into a clean usage error (see `positive_int` in
     `recommend.py`, `valid_month` in `budget.py`).
   - Any file the program writes lives next to the script or behind an env var or `--db`-style
     flag, so tests can redirect it. Add generated files to `.gitignore`.
2. Dependencies: prefer the standard library. A new package goes through the `dependencies` skill.
3. `<folder>/README.md`: what it is, how to run it with `uv run python <folder>/<script>.py`, and
   example output that you actually got from a run.
4. Tests: add the folder to the tuple in `tests/conftest.py` so `import <script>` works, then
   write `tests/test_<script>.py`. Keep them offline: `tmp_path` for files and databases, fakes
   for network calls. If the module reads an env var at import time, set it in `conftest.py`
   before the import, as `SNIP_DB` is.
5. Root `README.md`: add a row to the projects table (number, folder link, what it is, extra
   deps), a `uv run` line under Setup, and update "Five small ... projects" in the intro. Update
   the project list at the top of `CLAUDE.md` too.
6. Run the `verify` skill.
