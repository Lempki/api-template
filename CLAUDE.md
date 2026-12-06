# api-template

A FastAPI template for small HTTP services that bots and other clients call.
API services are created from it.
The shared conventions live in [dev-standards](https://github.com/Lempki/dev-standards), and its README is the rulebook for code, prose, commits, and engineering guidelines.
Read it before changing code. When the repositories are cloned side by side, the local copy is `../dev-standards/README.md`.

## Commands

* `uv sync` installs the package and its locked dependencies into `.venv`.
* `uv run uvicorn api_template.main:app --reload` starts the API on port 8000. It reads its settings from `.env`.
* `uv run pytest` runs the tests.
* `uvx pre-commit run --all-files` runs every lint and format hook.

## Layout

* `src/api_template/main.py` defines the app, the lifespan, and the routes.
* `src/api_template/config.py` adds this service's settings to `ServiceSettings`.
* `src/api_template/service.py` holds `ServiceSettings`, which validates the shared secret, and `service_version()`, which reads the version from pyproject.toml.
* `src/api_template/logging_config.py` turns every log record, including uvicorn's, into one JSON line.
* `src/api_template/request_id.py` holds the middleware that gives each request an ID, from the caller's X-Request-ID header or a new one. The JSON lines name it, and the response returns it.
* `src/api_template/auth.py` holds the bearer token dependency that protects every route except `/health`.
* `src/api_template/models.py` holds the request and response models.
* `tests/test_shared.py` tests the shared modules and is a core file. `tests/test_api.py` tests this service's own routes.
* `scripts/bootstrap.py` holds the steps of the setup scripts, and `scripts/run.py` the actions of the run scripts. `tests/test_bootstrap.py` and `tests/test_run.py` test them, and all four are core files.
* `docs/` holds the guides that the README links to. They are core files, so they describe only what every service shares, and a service's README adds its own endpoints, settings, and tools.

## Template rules

* `.template-manifest.toml` lists the core files that every derived API keeps identical to this template.
* `setup.bat` and `setup.sh` only install uv and then run `scripts/bootstrap.py`, which does every other step. Keep it on the standard library, because it runs before the dependencies exist. It is identical in api-template and discord-bot-template, so change it in both.
* `run.bat` and `run.sh` run `scripts/run.py`, which reuses the helpers in `scripts/bootstrap.py`. The same rules apply to it.
* Change a core file here first. Derived APIs then pick it up with `dev-standards template-check --template ../api-template --apply`.
* Service-specific behavior belongs in files outside the manifest, such as `main.py`, `config.py`, and `models.py`.
* Keep the version only in pyproject.toml, and keep `SERVICE` in main.py equal to the project name there.
* `uv run mypy src` must pass in strict mode, because CI runs it.
