# Configuration

All configuration is read from environment variables or from a `.env` file in the project's folder.
`.env.template` lists every setting with a comment, and the setup script copies it to `.env`.
These settings are shared by every service, and a service's README lists its own.

| Variable | Required | Default | Description |
|---|---|---|---|
| `API_SECRET` | Yes | None | Shared bearer token of at least 16 characters. Every client must send this value in the `Authorization` header. Generate one with `python -c "import secrets; print(secrets.token_urlsafe(32))"`. |
| `LOG_LEVEL` | No | `INFO` | Log verbosity. Accepts `DEBUG`, `INFO`, `WARNING`, `ERROR`, or `CRITICAL`. |
| `UPDATE_WEBHOOK_URL` | No | Not set | A Discord webhook that the nightly update posts to when it installs a new release or fails. The run script reads it, not the service. It works like a password. |
| `DISPLAY_NAME` | No | The service's name | The name that update notices in Discord call the project by, such as `OSRS Market Bot`. |

The service refuses to start when `API_SECRET` is shorter than 16 characters or is a placeholder such as `changeme`.
The error names the variable but never repeats its value.

Logs are structured JSON.
Every line is one JSON object, including uvicorn's access log, so log collectors can parse it without guessing.

## Calling protected endpoints

All endpoints except `/health` and FastAPI's interactive docs at `/docs`, `/redoc`, and `/openapi.json` require a bearer token in the `Authorization` header.
A request without the header or with a wrong token gets `401 Unauthorized` with a `WWW-Authenticate: Bearer` header.
Tokens are compared in constant time.

```http
POST /some/endpoint HTTP/1.1
Authorization: Bearer your-secret-here
Content-Type: application/json
```

A Python client can use `httpx.AsyncClient` with the token set as a default header:

```python
import httpx

client = httpx.AsyncClient(
    base_url="http://localhost:8000",
    headers={"Authorization": "Bearer your-secret-here"},
)
```

A request may send an `X-Request-ID` header, and the service makes one up when it gets none. Every log line of the request names the ID, and the response sends it back, so a bot's log lines and the service's lines about one command can be found together.
