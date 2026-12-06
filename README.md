# api-template

A clean and minimal Python REST API template built with [FastAPI](https://fastapi.tiangolo.com/) and [Uvicorn](https://uvicorn.dev/).
It is the starting point for small API services: standalone HTTP backends that bots and other clients call over the network instead of bundling heavy dependencies locally.

## Quickstart

1. Download the newest release, or clone the repository, and run `setup.bat` on Windows or `./setup.sh` elsewhere. It installs what is missing and fills `API_SECRET` in `.env`.
2. Run `run.bat` or `./run.sh`, which starts the service in Docker and waits until it is healthy.
3. Open `http://localhost:8000/docs` for the interactive API documentation.

## What it does

* FastAPI with automatic OpenAPI documentation at `/docs`.
* Bearer token authentication shared across all protected endpoints. A missing or wrong token gets `401 Unauthorized`, and tokens are compared in constant time.
* A `GET /health` endpoint for uptime monitoring, which the Docker image also uses as its health check.
* Configuration via environment variables using `pydantic-settings`. No values are hardcoded, and the service refuses to start with a placeholder or short secret.
* Structured JSON logging with a configurable log level, and request IDs that tie a client's log lines to the service's.
* One version, set in `pyproject.toml`, which the health endpoint and the OpenAPI docs read from the installed package.
* `pyproject.toml` with the `hatchling` build backend, managed with [uv](https://docs.astral.sh/uv/) and locked in `uv.lock`.
* Setup and run scripts that start the service in Docker, update it every night, and put the previous version back when an update fails.
* A test suite with `pytest` covering health, auth rejection, a template endpoint, and the setup and run scripts.

## Endpoints

| Endpoint | What it does |
|---|---|
| `GET /health` | Answers with the service's name and version. It needs no token. |
| `POST /template/echo` | Echoes the text it receives. It is the example to replace with the service's own endpoints. |

## Documentation

* [Running the service](docs/running.md): setup, the run script, updates, and Docker.
* [Configuration](docs/configuration.md): the shared settings, logging, and how clients call protected endpoints.
* [Development](docs/development.md): tests, the shared files, and staying in sync with the template.

## Project structure

```
api-template/
├── src/api_template/
│   ├── main.py             # FastAPI application, lifespan, and route definitions.
│   ├── config.py           # This service's settings on top of ServiceSettings.
│   ├── service.py          # Shared settings, secret validation, and the version lookup.
│   ├── logging_config.py   # JSON logging for every logger, including uvicorn's.
│   ├── request_id.py       # Request IDs from X-Request-ID, which every log line of a request names.
│   ├── auth.py             # Bearer token dependency used to protect endpoints.
│   └── models.py           # Pydantic request and response models.
├── tests/
│   ├── test_api.py         # Tests for this service's own routes.
│   ├── test_bootstrap.py   # Tests for the setup scripts' steps. Core file.
│   ├── test_run.py         # Tests for the run scripts' actions. Core file.
│   └── test_shared.py      # Tests for the shared auth, settings, logging, and version code.
├── docs/                   # The guides that the README links to. Core files.
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml          # Project metadata and dependencies.
├── uv.lock                 # Locked dependency versions.
├── ruff.toml               # Lint and format settings on top of the shared baseline.
├── .template-manifest.toml # Core files that derived APIs keep identical to this template.
├── setup.bat               # Windows setup script.
├── setup.sh                # macOS and Linux setup script.
├── scripts/bootstrap.py    # The steps that both setup scripts run.
├── scripts/run.py          # The actions that both run scripts take.
├── run.bat                 # Windows run script.
├── run.sh                  # macOS and Linux run script.
└── .env.template           # Template for environment variables.
```

## Creating a new API from this template

Use the GitHub template button to create a new repository based on this project. Then follow these steps to customize it:

1. **Rename the package.** In `pyproject.toml`, change the project `name` and the `packages` path under `[tool.hatch.build.targets.wheel]`. Rename the `src/api_template/` directory to match, such as `src/my_service/`. The source files import each other relatively, so only `tests/test_api.py` and the `CMD` line in `Dockerfile` name the package. Also set the new name as `package` under `[tool.dev-standards.template]` in `pyproject.toml` and as `known-first-party` in `ruff.toml`. Set `SERVICE` in `main.py` to the new project name, because the version is read from the installed project of that name. Then run `uv sync` so `uv.lock` records the new name.

2. **Add your dependencies.** Edit the `dependencies` list in `pyproject.toml`.

3. **Add configuration variables.** Extend the `Settings` class in `config.py` and document new variables in `.env.template`.

4. **Add startup and shutdown logic.** Use the `lifespan` context manager in `main.py` to load models, open connections, or perform any one-time initialization.

5. **Add endpoints.** Define new routes in `main.py`. Use `dependencies=[Depends(require_auth)]` to protect them. Add request and response models to `models.py`.

6. **Remove the template endpoint.** Delete the `/template/echo` route and the `TemplateRequest`/`TemplateResponse` models once you have your own routes in place.

7. **Update `docker-compose.yml`.** Set `name:` to the new project name and `image:` to the image that the new repository publishes, such as `ghcr.io/<owner>/<repository>:latest`, so its containers and nightly update stay apart from other APIs. Change the host side of `8000:8000` to the port assigned to your service, such as `8001:8000`. The container itself keeps listening on port 8000.

8. **Write tests.** Add test functions to `tests/test_api.py`. Leave `tests/test_shared.py` unchanged, because it is a core file.

9. **Rewrite this README** for the service: what it does, its endpoints, the host port it uses, and the settings and tools that it adds. Keep the links to `docs/`, whose pages stay identical to the template's.

## License

This project is licensed under the [MIT License](LICENSE).
You may use, change, and share it, as long as every copy keeps the copyright notice and the license text.
