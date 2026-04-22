# Docker Compose Quick Start

This is the fastest way to get the SMA-NG daemon running with Docker Compose.

The repository ships a compose file at `docker/docker-compose.yml` with six profiles:

- `software`
- `software-pg`
- `intel`
- `intel-pg`
- `nvidia`
- `nvidia-pg`

The `-pg` profiles include a bundled PostgreSQL container. The non-`-pg` profiles are for external PostgreSQL or single-node/no-cluster setups where you will supply `SMA_DAEMON_DB_URL` yourself.

With the current compose layout, use the two env files for different jobs:

- `/opt/sma/config/daemon.env` → container/runtime settings (`SMA_DAEMON_*`, `POSTGRES_*`, `LIBVA_DRIVER_NAME`, `NVIDIA_*`)
- `docker/.env` → Compose interpolation (`SMA_IMAGE_TAG`, `SMA_PORT`, `PGSQL_BIND_IP`, `PGSQL_PORT`, `RENDER_GID`, `VIDEO_GID`)

For clustered Docker deployments, the daemon service hostname is derived from
the Docker host hostname as `sma-ng-${HOSTNAME}`. Set `HOSTNAME` in
`docker/.env` (or export it before invoking Compose) so each Docker host
advertises a stable, distinct cluster node ID.

Bundled PostgreSQL is published on the Docker host by default, so other machines on your network can reach it via the Docker host IP and `PGSQL_PORT` (subject to host firewall rules).

## Quick Setup

```bash
sudo mkdir -p /opt/sma/config /opt/sma/logs /transcodes
sudo chown -R "$USER":"$USER" /opt/sma /transcodes

cp setup/autoProcess.ini.sample /opt/sma/config/autoProcess.ini
cp setup/daemon.json.sample /opt/sma/config/daemon.json
cp setup/daemon.env.sample /opt/sma/config/daemon.env 2>/dev/null || true
```

Create `docker/.env`:

```bash
cat > docker/.env <<'EOF'
SMA_IMAGE_TAG=latest
SMA_PORT=8585
HOSTNAME=media-node-a
PGSQL_BIND_IP=0.0.0.0
PGSQL_PORT=5432
# RENDER_GID=109
# VIDEO_GID=44
EOF
```

For bundled PostgreSQL profiles, set matching `POSTGRES_*` values plus the daemon DB URL in `/opt/sma/config/daemon.env`:

```bash
POSTGRES_USER=sma
POSTGRES_DB=sma
POSTGRES_PASSWORD=change-me-now
SMA_DAEMON_DB_URL=postgresql://sma:change-me-now@sma-pgsql:5432/sma
SMA_DAEMON_API_KEY=change-me-too
```

## Start a Profile

```bash
docker compose --env-file docker/.env -f docker/docker-compose.yml --profile software-pg up -d
```

Swap `software-pg` for `software`, `intel`, `intel-pg`, `nvidia`, or `nvidia-pg` as needed.

## Verify

```bash
docker compose --env-file docker/.env -f docker/docker-compose.yml ps
curl http://localhost:8585/health
```

Dashboard:

```text
http://localhost:8585/dashboard
```

## Common Customizations

### Change the published daemon port

```bash
SMA_PORT=8686
```

### Change or restrict the published PostgreSQL address

```bash
PGSQL_BIND_IP=127.0.0.1
PGSQL_PORT=5433
```

Use `127.0.0.1` if you want PostgreSQL reachable only from the Docker host. Leave the default `0.0.0.0` binding if you want it reachable via the Docker host IP on your network.

If you run more than one SMA daemon container on the same host, override the
service `hostname` values so each daemon still gets a unique cluster node ID.

### Use an external PostgreSQL instance

```bash
SMA_DAEMON_DB_URL=postgresql://sma:password@db-host:5432/sma
```

## Related Pages

- [Getting Started](Getting-Started)
- [Deployment](Deployment)
- [Hardware Acceleration](Hardware-Acceleration)
