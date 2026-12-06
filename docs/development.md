# Development

Run the tests and the type check:

```bash
uv run pytest
uv run mypy src
```

Run every lint and format check with `uvx pre-commit run --all-files`, or install the hooks once with `uvx pre-commit install` so they run on each commit.
The coding, prose, and commit conventions are documented in [dev-standards](https://github.com/Lempki/dev-standards).
Tests, linting, formatting, strict type checking, and a Docker build run in CI on every push to `main` and on every pull request.

## Shared files

Every service keeps these files identical to [api-template](https://github.com/Lempki/api-template), whose `.template-manifest.toml` lists them:

* `auth.py`, the bearer token dependency that protects endpoints.
* `service.py`, the shared settings, the secret validation, and the version lookup.
* `logging_config.py`, JSON logging for every logger, including uvicorn's.
* `request_id.py`, the request IDs from `X-Request-ID` that every log line of a request names.
* `tests/test_shared.py`, the tests of those files.
* The setup and run scripts and their tests, `.dockerignore`, `.pre-commit-config.yaml`, Dependabot's settings, the release workflow, the smoke test, the Idea issue form, and the guides in `docs/`.

A service's own code lives in `main.py`, `config.py`, `models.py`, and the modules it adds, and its own tests in `tests/test_api.py` and the test files it adds.

## Staying in sync with the template

A service made from api-template keeps no Git link to it.
With the service, the template, and [dev-standards](https://github.com/Lempki/dev-standards) cloned side by side, run this from the service's folder to see which shared files have drifted:

```bash
uvx --from ../dev-standards dev-standards template-check --template ../api-template --diff
```

Add `--apply` to copy the template's version over every drifted file, then review the result with `git diff` before committing.
Change a shared file in api-template first, then carry it to each service this way.

Every Monday, `.github/workflows/template-sync.yml` runs the same check on GitHub and opens a pull request from the branch `template-sync` when core files differ.
It needs **Settings → Actions → General → Allow GitHub Actions to create and approve pull requests** turned on in the repository.
GitHub does not let that pull request change workflow files, so its description lists any that still need a local `--apply`.
`.github/workflows/cleanup.yml` deletes old versions of the image from the GitHub Container Registry once a month, and keeps the 10 newest releases.
