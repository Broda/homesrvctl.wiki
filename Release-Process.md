# Release Process

## Version Source Of Truth

- package version lives in `pyproject.toml`
- tags must use the form `vX.Y.Z`
- the tag must exactly match `project.version`

## Tagged Release Flow

For a new tag such as `vX.Y.Z`, GitHub Actions will:

1. run the shared Python checks workflow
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
uv sync --extra dev
uv run python -m compileall homesrvctl tests
uv run pytest -q
uv build
```

## Public Channels

- PyPI is the primary install channel
- GitHub Releases remain an additional artifact channel

## Current Release Prep

- The repository currently declares package version `0.5.0`.
- The next release version is not fixed in this page. Choose the next `X.Y.Z`, update `pyproject.toml` and `CHANGELOG.md`, verify locally, then push the matching `vX.Y.Z` tag.
