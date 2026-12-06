# Running the service

A service runs in Docker.
A downloaded release runs the image that GitHub publishes for every release, and a Git clone builds the image from its own files.
A bot's `compose.stack.yml` can also start the service together with the bot, and then the bot's run script runs both.

## Prerequisites

* [Docker](https://docs.docker.com/get-started/get-docker/) and Docker Compose.

Running without Docker requires Python 3.14 and [uv](https://docs.astral.sh/uv/). On Windows, install uv with `winget install --id astral-sh.uv`.
A service's README names any other tool that it needs outside Docker.

## Setup

The setup script prepares the project in a single run, and it is safe to run again at any time.

On Windows, double-click `setup.bat` or run it from a terminal:

```
setup.bat
```

On macOS or Linux, run the following commands:

```
chmod +x setup.sh
./setup.sh
```

The script asks before it installs anything, and it does the following:

1. It installs [uv](https://docs.astral.sh/uv/) when uv is missing. uv also provides Python 3.14 when the machine lacks it.
2. It offers to install Docker, and in a Git clone also the tools that the Docker image includes for running outside Docker. It uses winget on Windows, Homebrew on macOS, and the system package manager on Linux. On Windows it also turns on WSL, which Docker Desktop needs, and says when Windows needs a restart or virtualization is turned off in the firmware. It shows the computer's RAM and offers to cap the memory of Docker Desktop's virtual machine, at a suggested or your own size.
3. In a Git clone, it runs `uv sync`, which installs the package and its locked dependencies into `.venv`.
4. It copies `.env.template` to `.env` on the first run and fills `API_SECRET` with a random value.

A step that fails says what went wrong, why it matters, and what to do next, and the summary at the end lists it again.
The steps live in `scripts/bootstrap.py`, which needs only the Python standard library.

To set up by hand instead, run `uv sync`, copy `.env.template` to `.env`, set `API_SECRET` and any other values, and start the service with uvicorn, as the service's README shows.

## Running

After setup has run once, the run script starts the service.
Double-click `run.bat` on Windows, or run `./run.sh` on macOS and Linux.
It starts the service in Docker in the background, waits until its health check passes, and shows its status.
The container then starts again whenever Docker starts.

The script also takes an action, such as `run.bat stop` on Windows or `./run.sh stop` elsewhere:

| Action | What it does |
|---|---|
| `start` | Starts everything in Docker and waits until it is ready. It is the default. |
| `stop` | Stops the containers. They stay stopped until the next start. |
| `status` | Shows whether each container runs and is healthy, and its version. In a downloaded release, it also shows whether updates are automatic. |
| `logs` | Follows the logs. Press Ctrl+C to stop following. |
| `update` | Installs the newest release. In a Git clone, it pulls the latest code, rebuilds on fresh base images, and restarts, then deletes the build cache that no build used for a week. |
| `schedule` | Installs new releases automatically every night at 04:00. It works only in a downloaded release. |
| `unschedule` | Stops installing new releases automatically. |
| `local` | Runs the project in the terminal without Docker. Press Ctrl+C to stop it. |
| `help` | Lists every action. |

When a service crashes right after it starts, the script shows the end of its log and stops it, so it does not restart over and over.

## Updates

In a downloaded release, the `update` action downloads the newest image and takes the run, setup, and compose files, the scripts, the README, the `docs` folder, and `.env.template` from it.
`.env` and the other settings stay as they are.
When the new release fails to start, it puts the previous image and files back, and later updates skip that release.

The `schedule` action runs this update every night at 04:00, and each run writes what it did into `update.log`.
With `UPDATE_WEBHOOK_URL` in `.env` set to a Discord webhook, an update that installs a new release or fails also posts a short message to that webhook's channel, naming the new versions or the problem. A night without a new release posts nothing.
To get a webhook, open a channel's settings in Discord, choose Integrations, then Webhooks, then New Webhook, and copy its URL.

## Docker without the run script

You can also start the container with Docker Compose yourself.

1. Copy `.env.template` to `.env` and set `API_SECRET`.
2. Build and start the container:

   ```
   docker compose up --build
   ```

The container listens on port `8000`, and `docker-compose.yml` publishes it on the host port that the service's README names.
The image has a health check that calls `/health`, so `docker ps` shows whether the container is healthy.

Docker keeps at most two log files of 5 MB and overwrites the oldest.
The container may use at most 1 GB of memory.
That is several times its normal use, so only a leak reaches it, and the container then restarts on its own.
