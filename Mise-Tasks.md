# Mise Tasks

All `mise run` commands available in the project. Run `mise tasks` to list them, or `mise run <task> --help` for details.

## Installing mise

Install [mise](https://mise.jdx.dev/) with the one-liner below.
See the [mise installation docs](https://mise.jdx.dev/getting-started.html) for Homebrew, package manager, and Windows alternatives.

```bash
curl https://mise.run | sh
```

After installing, run `mise install` once in the repo root to activate the pinned Python version.

---

## Setup

| Command                   | Description                                                                     |
| ------------------------- | ------------------------------------------------------------------------------- |
| `mise run setup:venv`     | Create the Python virtual environment                                           |
| `mise run setup:deps`     | Install base runtime dependencies from `setup/requirements.txt`                 |
| `mise run setup:deps:dev` | Install dev dependencies (lint, test tools)                                     |
| `mise run setup:deps:all` | Install all optional dependencies including qBittorrent and Deluge integrations |

---

## Development

| Command                  | Description                                              |
| ------------------------ | -------------------------------------------------------- |
| `mise run test:lint`     | Run the ruff linter and report issues                    |
| `mise run dev:lint`      | Run the ruff linter and auto-fix issues                  |
| `mise run dev:format`    | Format Python code with ruff                             |
| `mise run dev:precommit` | Run pre-commit checks against all files                  |
| `mise run test:openapi`  | Validate `docs/openapi.yaml`                             |
| `mise run test`          | Run the test suite (daemon tests require `TEST_DB_URL`)  |
| `mise run test:cov`      | Run tests with coverage report (HTML + terminal summary) |
| `mise run test:daemon`   | Run focused daemon/API worker tests                      |
| `mise run test:deploy`   | Run focused deploy/config task tests                     |
| `mise run dev:check`     | Run the local CI-equivalent check set                    |
| `mise run setup:clean`   | Remove build artifacts, caches, and compiled bytecode    |

---

## Media Tools

| Command                                         | Description                                          |
| ----------------------------------------------- | ---------------------------------------------------- |
| `mise run daemon:start`                         | Start the daemon HTTP server on `0.0.0.0:8585`       |
| `mise run media:convert -- /path/to/file.mkv`   | Convert a media file with auto-tagging               |
| `mise run media:preview -- /path/to/file.mkv`   | Preview FFmpeg conversion options without converting |
| `mise run media:codecs`                         | List all supported video and audio codecs            |
| `mise run media:rename -- /path/to/file-or-dir` | Rename media files using naming templates            |

---

## GPU & Configuration

| Command                           | Description                                                                                                                                                                       |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `mise run config:gpu`             | Detect the available GPU type (`nvenc`, `qsv`, `vaapi`, `videotoolbox`, or `software`)                                                                                            |
| `mise run config:generate`        | Generate `config/` ini files with GPU auto-detection (override with `GPU=nvenc mise run config:generate`)                                                                         |
| `mise run config:audit`           | Audit local `sma-ng.yml` against the sample and the daemon's resolved settings                                                                                                    |
| `mise run config:generate-sample` | Regenerate `setup/sma-ng.yml.sample` from the pydantic schema; pass `--check` for CI drift detection (the `config-sample-consistency` job).                                       |
| `mise run daemon:smoke`           | Run daemon smoke-test config validation and exit                                                                                                                                  |

---

## Deployment

| Command                      | Description                                                                                                                    |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `mise run deploy:check`      | Verify `setup/.local.yml` exists and `DEPLOY_HOSTS` is set                                                                     |
| `mise run deploy:setup`      | First-time host prep: SSH key, apt deps, deploy dir, systemd install                                                           |
| `mise run deploy:mise`       | Sync the local `.mise/` deploy control plane to all hosts                                                                      |
| `mise run deploy:sync`       | Sync code, install dependencies, and reload systemd on all hosts                                                               |
| `mise run config:roll`       | Roll configs to remote hosts: create missing files, merge new keys, stamp credentials                                          |
| `mise run deploy:restart`    | Gracefully shut down `sma-daemon` on all hosts, then restart via systemctl                                                     |
| `mise run config:audit`      | Audit local configs                                                                                                            |
| `mise run deploy:docker`     | Rsync the local codebase to Docker hosts, pull the latest image for each `DOCKER_PROFILE`, and recreate only the SMA container |
| `mise run pg:restart`        | Restart bundled PostgreSQL on hosts whose `DOCKER_PROFILE` ends in `-pg`                                                       |
| `mise run pg:recreate`       | Stop bundled PostgreSQL, remove its Docker volume, and recreate it on hosts whose `DOCKER_PROFILE` ends in `-pg`               |
| `mise run deploy:exec`       | Run an arbitrary mise task on all hosts (`REMOTE_TASK=test mise run deploy:exec`)                                              |
| `mise run deploy:login`      | Log in to `ghcr.io` on all `DEPLOY_HOSTS` using a GitHub token                                                                 |
| `mise run systemd:install`   | Install and enable the `sma-daemon` systemd service                                                                            |
| `mise run systemd:restart`   | Restart the local `sma-daemon` systemd service immediately                                                                     |
| `mise run systemd:uninstall` | Disable and remove the local `sma-daemon` systemd service                                                                      |

Additional Docker lifecycle helper: `mise run deploy:dockerstop` (alias: `deploy:docker:stop`) stops
services for selected hosts using each host's configured `DOCKER_PROFILE`. Use `HOST=<host>`
for one node or `HOSTS="<host1> <host2>"` for multiple nodes.

All remote-facing deploy/config tasks depend on `deploy:mise`, so the remote `.mise/`
control plane is refreshed before those wrappers run. The Docker-specific deploy tasks
require `DOCKER_PROFILE` to be set in `setup/.local.yml` either globally under `deploy:`
or per host under `hosts:`. `pg:recreate` is intentionally destructive: it removes the bundled
`sma-pgdata` volume before recreating PostgreSQL.

---

## Docker

| Command                 | Description                                                                                               |
| ----------------------- | --------------------------------------------------------------------------------------------------------- |
| `mise run build:docker` | Build the Docker image locally for the native platform (`TAG=sma-ng:local` to override)                   |
| `mise run build:push`   | Build and push a multi-arch image (`linux/amd64` + `linux/arm64`) — requires `IMAGE=<registry/image:tag>` |
| `mise run docker:run`   | Run the locally-built image — requires `SMA_DAEMON_DB_URL`                                                |
| `mise run build:shell`  | Open an interactive shell inside the locally-built image                                                  |
| `mise run build:smoke`  | Smoke-test the image: verify Python imports and FFmpeg binary                                             |

### Docker environment variables

| Variable            | Description                                              |
| ------------------- | -------------------------------------------------------- |
| `TAG`               | Image tag to build/run (default: `sma-ng:local`)         |
| `IMAGE`             | Full registry image reference required by `docker:push`  |
| `FFMPEG_VERSION`    | FFmpeg version used at build time (default: `8.1`)       |
| `PLATFORM`          | Build platform for `build:docker` (default: native arch) |
| `SMA_DAEMON_DB_URL` | PostgreSQL connection string required by `docker:run`    |

---

## Examples

### Generate config and override GPU type

```bash
GPU=nvenc mise run config:generate
```

Forces the generated config to use the NVIDIA encoder even when auto-detection picks a different GPU.
Useful on machines with multiple GPUs or when running in a VM with a passed-through GPU.

### Preview conversion options before converting

```bash
mise run media:preview -- /mnt/media/movies/test-file.mkv
```

Prints the full FFmpeg command, stream map, and encoder arguments without touching the file.
Use this to verify encoder selection, stream copying, and audio downmix decisions before running a real conversion.

### Run tests with coverage and open the report

```bash
mise run test:cov && open htmlcov/index.html
```

Generates an HTML coverage report in `htmlcov/`. On Linux, replace `open` with `xdg-open`.

### Build and smoke-test the Docker image locally

```bash
mise run build:docker && mise run build:smoke
```

Builds a local `sma-ng:local` image and immediately verifies Python imports and FFmpeg availability inside it.
No containers are left running afterwards.

### Push a multi-architecture image to a registry

```bash
IMAGE=ghcr.io/myorg/sma-ng:2.0.0 mise run docker:push
```

Builds for both `linux/amd64` and `linux/arm64` via `docker buildx` and pushes both manifests.
Requires `docker buildx` and registry credentials pre-configured.

### Run the test suite on all remote hosts

```bash
REMOTE_TASK=test mise run deploy:exec
```

SSHes into every host in `DEPLOY_HOSTS` and runs `mise run test` in `DEPLOY_DIR`.
Useful for confirming a code deployment is healthy before switching live traffic.

### Open a shell inside the Docker image for debugging

```bash
mise run build:shell
```

Starts the locally-built image with `/config` and `/logs` bind-mounted and drops you into `/bin/sh`.
You can run `python manual.py -cl` or inspect config files without starting the full daemon.

### List all tasks directly from the repo

```bash
mise tasks
```

Prints every available task with its description and source file. Handy after pulling new commits.
