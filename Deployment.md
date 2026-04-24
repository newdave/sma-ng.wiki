# Deployment

SMA-NG uses [mise](https://mise.jdx.dev/) as a task runner for local development and remote deployments.

## Local Development Tasks

```bash
mise run setup:deps          # Create venv and install dependencies
mise run setup:deps:dev      # Install dev + test dependencies
mise run test             # Run test suite
mise run test:daemon      # Run focused daemon/API worker tests
mise run test:deploy      # Run focused deploy/config task tests
mise run dev:check            # Run local CI-equivalent checks
mise run test:lint             # Run ruff linter
mise run dev:lint         # Auto-fix lint issues
mise run dev:format           # Format Python code
mise run test:openapi          # Validate docs/openapi.yaml
mise run config:gpu       # Detect available GPU acceleration
mise run config:generate           # Generate config with auto-detected GPU
mise run config:audit     # Audit local config files
mise run daemon:smoke     # Validate daemon config and exit
mise run daemon:start           # Start daemon on 0.0.0.0:8585
mise run media:convert -- /path/to/file.mkv   # Convert a file
mise run media:preview -- /path/to/file.mkv   # Preview options only
mise run media:codecs           # List supported codecs
```

### Docker Tasks

```bash
mise run build:docker     # Build image locally
SMA_DAEMON_DB_URL=postgresql://user:pass@host/db mise run docker:run
mise run build:shell      # Open shell in locally-built image
mise run build:smoke       # Smoke-test imports and ffmpeg
```

---

## Remote Deployment

### Prerequisites

```bash
make install-mise
```

### Configuration

Copy the sample and fill in your details:

```bash
cp setup/.local.ini.sample setup/.local.ini
```

`setup/.local.ini` is gitignored. It controls deploy targets, credentials, and per-host overrides.

### Deployment Workflow

```bash
# 1. First-time: SSH key, apt deps, deploy dir, systemd install
mise run deploy:setup

# 2. Sync code, install deps, reload systemd
mise run deploy:sync

# 3. Push configs (create missing, merge new keys, stamp credentials)
mise run config:roll

# 4. Restart daemon on all hosts
mise run deploy:restart

# Optional: sync code to Docker hosts, pull the latest image, and recreate
# only the SMA service for each configured profile
mise run deploy:docker

# Optional: stop Docker services on one host
HOST=user@server1.example.com mise run deploy:dockerstop

# Optional: stop Docker services on multiple hosts
HOSTS="user@server1.example.com user@server2.example.com" mise run deploy:dockerstop

# Optional: restart or recreate bundled PostgreSQL on hosts using *-pg profiles
mise run pg:restart
mise run pg:recreate
```

### What `config:roll` Does

For each remote host:

1. Detects GPU type remotely and sets `gpu =` in the generated config
2. Creates missing config files from samples (`autoProcess.ini`, `daemon.json`, `daemon.env`)
3. Merges new keys from updated samples into existing configs (non-destructive — existing values preserved)
4. Stamps service credentials from `setup/.local.ini` into all `*.ini` files
5. Sets `ffmpeg`/`ffprobe` paths from `FFMPEG_DIR` in every `.ini`
6. Stamps daemon credentials (`api_key`, `db_url`, `ffmpeg_dir`) into `daemon.json` and `daemon.env`
7. Deploys post-process scripts with correct interpreter shebang and credentials

### Deploy Tasks Reference

| Task             | Description                                                                                                                               |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `deploy:check`   | Verify `setup/.local.ini` exists and `DEPLOY_HOSTS` is set                                                                                |
| `deploy:setup`   | First-time host prep: SSH key, apt deps, deploy dir, systemd install                                                                      |
| `deploy:sync`    | Sync code + install deps + reload systemd on all hosts                                                                                    |
| `config:roll`    | Roll configs: create missing, merge new keys, stamp credentials                                                                           |
| `deploy:restart` | Gracefully shut down `sma-daemon` on all hosts, then restart via systemctl                                                                |
| `config:audit`   | Audit local configs                                                                                                                       |
| `deploy:docker`  | Rsync the local codebase to each Docker host, pull the latest image for that host's `DOCKER_PROFILE`, and recreate only the SMA container |
| `pg:restart`     | Restart bundled PostgreSQL on hosts whose `DOCKER_PROFILE` ends in `-pg`                                                                  |
| `pg:recreate`    | Stop bundled PostgreSQL, remove its Docker volume, and recreate it on hosts whose `DOCKER_PROFILE` ends in `-pg`                          |
| `deploy:exec`    | Run an arbitrary mise task on all hosts (`REMOTE_TASK=test mise run deploy:exec`)                                                         |

Additional Docker lifecycle helper: `deploy:dockerstop` (alias: `deploy:docker:stop`) stops
services for selected hosts using each host's configured `DOCKER_PROFILE`.

The Docker-specific deploy tasks require `DOCKER_PROFILE` to be set per host (or in `[deploy]`) in `setup/.local.ini`. The PostgreSQL lifecycle tasks skip hosts that are not using one of the bundled `*-pg` profiles.

Use `pg:recreate` only when you intentionally want a fresh bundled PostgreSQL data directory on the remote host; it removes the compose-managed `sma-pgdata` volume before bringing the service back.

---

## Docker

A Docker image is published to GHCR on every release.

```bash
# Pull and run
docker run --rm -p 8585:8585 \
  -v /your/config:/config \
  -v /your/logs:/logs \
  ghcr.io/newdave/sma-ng:latest

# Build locally
make docker-build

# Run locally-built image
SMA_DAEMON_DB_URL=postgresql://user:pass@host/db make docker-run
```

**Tags:** `latest`, `1`, `1.2`, `1.2.3` (semver), `main` (rolling build from main branch).

For hardware acceleration diagnostics in containers, the runtime image includes `vainfo` and VAAPI userspace drivers.
For Intel/QSV setups, use either the Intel profile (`docker compose --profile intel up`) or the bundled-PostgreSQL Intel profile (`docker compose --profile intel-pg up`) so `/dev/dri` is mapped into the container. This is important on SR-IOV guests where the Intel VF may appear as `card1` while still using `renderD128`.
The bundled PostgreSQL compose service publishes `5432` on the Docker host by default using `PGSQL_BIND_IP`/`PGSQL_PORT` from `docker/.env` (defaults: `0.0.0.0` and `5432`). That makes the database reachable via the Docker host IP unless you intentionally restrict it to `127.0.0.1` or a more specific interface.

**Environment variables for Docker:**

| Variable                | Default   | Description                             |
| ----------------------- | --------- | --------------------------------------- |
| `SMA_DAEMON_HOST`       | `0.0.0.0` | Bind host                               |
| `SMA_DAEMON_PORT`       | `8585`    | Port                                    |
| `SMA_DAEMON_WORKERS`    | `2`       | Worker count                            |
| `SMA_DAEMON_API_KEY`    |           | API key                                 |
| `SMA_DAEMON_DB_URL`     |           | PostgreSQL connection URL (required)    |
| `SMA_DAEMON_FFMPEG_DIR` |           | Directory containing `ffmpeg`/`ffprobe` |
| `SMA_CONFIG`            |           | Override `autoProcess.ini` path         |

See also:

- [Docker Compose Quick Start](Docker-Compose-Quick-Start)
- [Getting Started](Getting-Started)
- [Mise Tasks](Mise-Tasks)

---

## CI / Release

| Workflow      | Trigger                       | Description                                                                                    |
| ------------- | ----------------------------- | ---------------------------------------------------------------------------------------------- |
| `ci.yml`      | PR / push to main             | Runs test suite                                                                                |
| `docker.yml`  | PR / push to main or `v*` tag | PR: build-only + smoke test; main/tag: build + push to GHCR                                    |
| `release.yml` | Push to main                  | release-please manages release PR + version bump; on release: wheel/sdist + Docker semver tags |

Releases are driven by [release-please](https://github.com/googleapis/release-please). **Do not manually create `v*` tags** — this causes duplicate releases.

This repository pins release-please to the `always-bump-patch` versioning strategy, so releases default to point releases and patch numbers are not capped. Versions such as `1.2.12323` are valid.

Conventional commit types still control changelog grouping and breaking-change signaling, but by default they do not change the release from a point release:

- `fix:` → patch bump
- `feat:` → patch bump
- `feat!:` or `BREAKING CHANGE:` → patch bump unless a one-off override is used
