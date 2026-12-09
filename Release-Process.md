# Release Process

## Version Source Of Truth

- package version lives in `pyproject.toml`, mirrored in `homesrvctl/__init__.py` (`__version__`) and `uv.lock`
- tags must use the form `vX.Y.Z`
- the tag must exactly match `project.version` and `homesrvctl.__version__`

## Tagged Release Flow

For a new tag such as `vX.Y.Z`, GitHub Actions will:

1. run `.github/workflows/ci.yml`
2. verify the tag matches `project.version`
3. build `sdist` and `wheel`
4. publish to TestPyPI through trusted publishing
5. publish to PyPI through trusted publishing
6. create a GitHub Release and attach the built artifacts

## Release Artifacts

Each release publishes:

- source distribution (`sdist`)
- wheel

## Local Release Verification

Before tagging, run:

```bash
uv sync --frozen --extra dev
uv run ruff check homesrvctl tests
uv run python -m compileall -q homesrvctl tests
uv run pytest -q
uv build
```

## Public Channels

- PyPI is the primary install channel
- GitHub Releases remain an additional artifact channel

## Current Release Prep

- The repository currently declares package version `0.6.0`.
- For future releases, bump `pyproject.toml`, `homesrvctl/__init__.py`, `uv.lock` (`uv lock`), and `CHANGELOG.md`, verify locally, commit/push, then push the matching `vX.Y.Z` tag.
