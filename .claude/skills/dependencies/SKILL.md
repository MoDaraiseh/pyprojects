---
name: dependencies
description: Add, upgrade or remove a dependency in pyprojects through uv so pyproject.toml and uv.lock stay in step and CI's --frozen install keeps working. Use for any change to what the projects import from PyPI, and when reviewing a Dependabot PR.
---

# Change dependencies

All five projects share one `pyproject.toml` and one `uv.lock`. CI installs with
`uv sync --frozen`, which fails if the lockfile doesn't match `pyproject.toml`.

1. Make the change with uv, not by hand:
   ```bash
   uv add "<package>>=<version>"           # runtime dependency
   uv add --dev "<package>>=<version>"     # test or lint tool (dependency-groups.dev)
   uv remove <package>
   uv lock --upgrade-package <package>     # newer version within the existing bounds
   ```
   Each one updates `uv.lock`; commit both files together.
2. Keep the lower bounds that the code needs; ruff stays pinned to `>=0.17,<0.18` so formatting
   doesn't change under CI. Moving ruff to a new minor version is its own commit, with any
   reformatting it brings.
3. `requires-python` is `>=3.12`, and CI tests 3.12 and 3.14: check the package supports both.
4. Update the "Extra deps" column in the root README and the "Without uv" `pip install` line.
5. Run the `verify` skill, including the tests on the other Python
   (`uv run --frozen --python 3.14 pytest -rs -W error`).

## Dependabot

`.github/dependabot.yml` opens one grouped PR a month per ecosystem (`uv`, `github-actions`) for
minor and patch updates. To review one, check out its branch, run `verify`, and read the changelog
of anything that changed a major version. Workflow actions stay pinned to full commit SHAs with
the version in a comment.
