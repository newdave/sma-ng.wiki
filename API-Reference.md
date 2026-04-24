# API Reference

The daemon exposes an HTTP API on `http://127.0.0.1:8585` by default.

The full machine-readable spec is available as [openapi.yaml](https://github.com/newdave/sma-ng/blob/main/docs/openapi.yaml) and is also served live at `http://localhost:8585/docs` when the daemon is running.

---

## Authentication

When an API key is configured, all endpoints except `/health`, `/status`, `/`, `/dashboard`, and `/docs` require it.

Send the key in either header:

```text
X-API-Key: YOUR_SECRET_KEY
Authorization: Bearer YOUR_SECRET_KEY
```

Configure via `--api-key`, `SMA_DAEMON_API_KEY`, or `api_key` in `Daemon:` section in `autoProcess.yaml`.

---

## Monitoring

### `GET /health`

Returns node status, uptime, worker count, and job statistics. No authentication required.

**Response:**

```json
{
  "status": "ok",
  "node": "hostname-uuid",
  "started_at": "2026-04-20T10:00:00Z",
  "uptime_seconds": 3600,
  "workers": 2,
  "jobs": {"pending": 1, "running": 1, "completed": 50, "failed": 0, "total": 52},
  "active": {"config/autoProcess.tv.ini": [...]},
  "waiting": {"config/autoProcess.tv.ini": 1}
}
```

### `GET /status`

Returns cluster-wide node and job status. No authentication required.

---

## Conversion

### `POST /webhook/generic`

Submit a file for conversion.

**Request — plain text:**

```http
POST /webhook/generic
Content-Type: text/plain

/path/to/movie.mkv
```

**Request — JSON:**

```json
{"path": "/path/to/movie.mkv"}
```

**Request — JSON with extra args:**

```json
{"path": "/path/to/movie.mkv", "args": ["-tmdb", "603"]}
```

**Request — JSON with config override:**

```json
{"path": "/path/to/movie.mkv", "config": "/custom/autoProcess.yaml"}
```

**Response `202`:**

```json
{"status": "queued", "job_id": 42, "path": "/path/to/movie.mkv", "config": "config/autoProcess.yaml"}
```

### `POST /webhook/sonarr`

Accept a native Sonarr webhook payload (`Download` or `Test` eventType). Extracts `episodeFile.path`, `series.tvdbId`, and episode numbers.

**Request:**

```json
{
  "eventType": "Download",
  "episodeFile": {"path": "/mnt/media/TV/Show/Season 1/S01E01.mkv"},
  "series": {"tvdbId": 73871},
  "episodes": [{"seasonNumber": 1, "episodeNumber": 1}]
}
```

### `POST /webhook/radarr`

Accept a native Radarr webhook payload (`Download` or `Test` eventType). Extracts `movieFile.path` and `movie.tmdbId`.

**Request:**

```json
{
  "eventType": "Download",
  "movieFile": {"path": "/mnt/media/Movies/The Matrix (1999).mkv"},
  "movie": {"tmdbId": 603}
}
```

---

## Jobs

### `GET /jobs`

List jobs with optional filters.

**Query parameters:**

| Parameter | Description |
| --- | --- |
| `status` | Filter by status: `pending`, `running`, `completed`, `failed`, `cancelled` |
| `config` | Filter by config file path |
| `limit` | Max results (default: 100) |
| `offset` | Pagination offset (default: 0) |

**Response:**

```json
{"jobs": [...], "count": 10, "limit": 100, "offset": 0}
```

### `GET /jobs/{id}`

Get details for a specific job. Includes `progress` (current timecode) when running.

### `POST /jobs/{id}/cancel`

Cancel a running or pending job. Terminates the FFmpeg subprocess if active.

### `POST /jobs/{id}/requeue`

Requeue a specific failed job.

### `POST /jobs/{id}/priority`

Set the scheduling priority of a pending job. Higher values run sooner (FIFO within same priority).

**Request:**

```json
{"priority": 10}
```

### `POST /jobs/requeue`

Requeue all failed jobs. Optional `?config=<path>` to limit to a specific config.

### `GET /stats`

Returns job counts by status.

```json
{"pending": 3, "running": 1, "completed": 150, "failed": 2, "total": 156}
```

### `POST /cleanup`

Delete old completed and failed jobs. Optional `?days=30` (default: 30).

---

## Configuration

### `GET /configs`

Show the current path-to-config mappings, active/pending job counts per config, and log file paths.

---

## Logs

### `GET /logs`

List all log files with name, path, size, and last-modified time.

### `GET /logs/{name}`

Get log content for a config (e.g. `name=autoProcess.tv`).

**Query parameters:**

| Parameter | Description |
| --- | --- |
| `lines` | Max lines to return from tail of file (default: 200) |
| `level` | Minimum log level: `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` |
| `job_id` | Filter to a specific job |
| `offset` | Return content starting from this byte offset |

**Response:**

```json
{"entries": [{"timestamp": "...", "level": "INFO", "message": "...", "job_id": 42}], "file_size": 102400}
```

### `GET /logs/{name}/tail`

Poll for new log entries after a byte offset. Use `file_size` from each response as the next `offset`.

---

## Management

### `POST /reload`

Reload `Daemon:` section in `autoProcess.yaml` configuration without restarting workers or active conversions.

### `POST /restart`

Gracefully restart the daemon (waits for active conversions to finish).

### `POST /shutdown`

Gracefully shut down the daemon (waits for active conversions to finish).

---

## Scanning

### `GET /scan?path=<p>&path=<p>`

Filter a list of paths to those not yet recorded as scanned.

### `POST /scan/filter`

Bulk version of the above. Body: `{"paths": ["/path/1", "/path/2"]}`.

### `POST /scan/record`

Record paths as scanned. Body: `{"paths": ["/path/1", "/path/2"]}`.

---

## Files

### `GET /browse?path=<dir>`

Browse directories and media files under a configured scan path. Returns top-level roots if no `path` is given.

---

## HTTP Status Codes

| Code | Meaning |
| --- | --- |
| `200` | OK |
| `202` | Accepted (async operation started) |
| `400` | Bad request (missing or invalid parameters) |
| `401` | Unauthorized (API key required but missing) |
| `403` | Forbidden (path outside configured roots) |
| `404` | Not found |
| `409` | Conflict (e.g. job not in expected state) |
