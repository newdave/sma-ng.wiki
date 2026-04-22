# Mise Tasks

All `mise run` commands available in the project. Run `mise tasks` to list them, or `mise run <task> --help` for details.

Requires [mise](https://mise.jdx.dev/) installed. Run `mise install` once after cloning to set up the Python environment.

---

## Setup

| Command | Description |
| --- | --- |
| `mise run venv` | Create the Python virtual environment |
| `mise run install` | Install base runtime dependencies from `setup/requirements.txt` |
| `mise run install-dev` | Install dev dependencies (lint, test tools) |
| `mise run install-all` | Install all optional dependencies including qBittorrent and Deluge integrations |

---

## Development

| Command | Description |
| --- | --- |
| `mise run lint` | Run the ruff linter and report issues |
| `mise run lint-fix` | Run the ruff linter and auto-fix issues |
| `mise run test` | Run the test suite (daemon tests require `TEST_DB_URL`) |
| `mise run test-cov` | Run tests with coverage report (HTML + terminal summary) |
| `mise run clean` | Remove build artifacts, caches, and compiled bytecode |

---

## Media Tools

| Command | Description |
| --- | --- |
| `mise run daemon` | Start the daemon HTTP server on `0.0.0.0:8585` |
| `mise run convert -- /path/to/file.mkv` | Convert a media file with auto-tagging |
| `mise run preview -- /path/to/file.mkv` | Preview FFmpeg conversion options without converting |
| `mise run codecs` | List all supported video and audio codecs |
| `mise run rename -- /path/to/file-or-dir` | Rename media files using naming templates |

---

## GPU & Configuration

| Command | Description |
| --- | --- |
| `mise run detect-gpu` | Detect the available GPU type (`nvenc`, `qsv`, `vaapi`, `videotoolbox`, or `software`) |
| `mise run config` | Generate `config/` ini files with GPU auto-detection (override with `GPU=nvenc mise run config`) |

---

## Deployment

| Command | Description |
| --- | --- |
| `mise run deploy:check` | Verify `setup/.local.ini` exists and `DEPLOY_HOSTS` is set |
| `mise run deploy:setup` | First-time host prep: SSH key, apt deps, deploy dir, systemd install |
| `mise run deploy:run` | Sync code, install dependencies, and reload systemd on all hosts |
| `mise run deploy:config` | Roll configs to remote hosts: create missing files, merge new keys, stamp credentials |
| `mise run deploy:restart` | Force-restart the `sma-daemon` systemd service (skips graceful drain) |
| `mise run deploy:docker-upgrade` | Rsync the local codebase to Docker hosts, pull the latest image for each `DOCKER_PROFILE`, and recreate only the SMA container |
| `mise run deploy:docker-pg-restart` | Restart bundled PostgreSQL on hosts whose `DOCKER_PROFILE` ends in `-pg` |
| `mise run deploy:docker-pg-recreate` | Stop bundled PostgreSQL, remove its Docker volume, and recreate it on hosts whose `DOCKER_PROFILE` ends in `-pg` |
| `mise run deploy:remote-make` | Run an arbitrary make target on all hosts (`REMOTE_MAKE=test mise run deploy:remote-make`) |
| `mise run systemd-install` | Install the systemd service file (run as root on the target host) |

The Docker-specific deploy tasks require `DOCKER_PROFILE` to be set in `setup/.local.ini` either globally under `[deploy]` or per host section. `deploy:docker-pg-recreate` is intentionally destructive: it removes the bundled `sma-pgdata` volume before recreating PostgreSQL.

---

## Docker

| Command | Description |
| --- | --- |
| `mise run docker:build` | Build the Docker image locally for the native platform (`TAG=sma-ng:local` to override) |
| `mise run docker:push` | Build and push a multi-arch image (`linux/amd64` + `linux/arm64`) — requires `IMAGE=<registry/image:tag>` |
| `mise run docker:run` | Run the locally-built image — requires `SMA_DAEMON_DB_URL` |
| `mise run docker:shell` | Open an interactive shell inside the locally-built image |
| `mise run docker:smoke` | Smoke-test the image: verify Python imports and FFmpeg binary |

### Docker environment variables

| Variable | Description |
| --- | --- |
| `TAG` | Image tag to build/run (default: `sma-ng:local`) |
| `IMAGE` | Full registry image reference required by `docker:push` |
| `FFMPEG_VERSION` | FFmpeg version used at build time (default: `8.1`) |
| `PLATFORM` | Build platform for `docker:build` (default: native arch) |
| `SMA_DAEMON_DB_URL` | PostgreSQL connection string required by `docker:run` |
