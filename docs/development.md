# Development

[Documentation](index.md)


```bash
uv sync --locked
uv run pytest
uv run mypy
uv run pyright
uv run ruff check .
uv run ruff format --check .
uv build
```

Tests use HTTPX MockTransport, not a live shop. `tests/typing_contract.py` checks
typed constructors, values, nested field traversal, repositories, query results,
and invalid inputs with both mypy and Pyright. Live integration compatibility
with your particular Shopware version and installed plugins remains to be tested.


## Dependency updates

[Dependabot configuration](../.github/dependabot.yml) checks both uv projects and
GitHub Actions every Monday at 09:00 Europe/Berlin. It groups minor and patch
updates within each ecosystem and opens separate PRs for major updates. The
scaffolder's local `shopware-admin` dependency is maintained manually with the
coordinated package releases.

Dependabot PRs run the same tests, type checks, lint, and formatting checks for
both packages as other PRs. Review compatibility and merge after the checks pass.
No additional secrets or privileged workflow are needed for these checks.

See [dependency updates and releases](releasing.md#dependency-updates-and-releases)
for when an update needs publishing, and [releasing packages](releasing.md) for
the release workflow.
