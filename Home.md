# SMA-NG Documentation

Automated media conversion, tagging, and integration pipeline. Converts media files to MP4/MKV using FFmpeg with hardware acceleration, tags them with TMDB metadata, and integrates with media managers and download clients.

---

## Documentation

- [Getting Started](Getting-Started) — Installation, quick start, CLI usage
- [Docker Compose Quick Start](Docker-Compose-Quick-Start) — Fastest daemon setup path with bundled profile examples
- [Configuration Reference](Configuration) — `autoProcess.ini` settings for every section
- [Daemon Mode](Daemon-Mode) — HTTP webhook server, API endpoints, dashboard, concurrency, persistence, clustering
- [Integrations](Integrations) — Sonarr, Radarr, Plex, NZBGet, SABnzbd, qBittorrent, Deluge, uTorrent
- [Hardware Acceleration](Hardware-Acceleration) — QSV, VAAPI, NVENC, VideoToolbox, auto-detection
- [Deployment](Deployment) — mise tasks, remote deploy, systemd service, Docker
- [Troubleshooting](Troubleshooting) — Logs, common issues, environment variables

---

## Architecture

```mermaid
graph TD
    subgraph Entry["Entry Points"]
        CLI["manual.py\nCLI tool"]
        D["daemon.py\nHTTP server"]
        T["triggers/*.sh\nbash scripts"]
    end

    subgraph DaemonPkg["resources/daemon/"]
        S["server.py\nDaemonServer"]
        H["handler.py\nWebhookHandler"]
        W["worker.py\nWorkerPool"]
        DB["db.py\nPostgreSQL"]
        TH["threads.py\nHeartbeat · Scanner"]
    end

    subgraph Resources["resources/"]
        RS["readsettings.py"]
        MD["metadata.py"]
        PP["postprocess.py"]
    end

    subgraph Conv["converter/"]
        FF["ffmpeg.py"]
        AC["avcodecs.py"]
        FMT["formats.py"]
    end

    MP["mediaprocessor.py\nMediaProcessor"]
    PX["autoprocess/plex.py"]

    CLI --> MP
    T --> MP
    D --> S --> H --> W --> MP
    W --> DB
    S --> TH
    MP --> RS
    MP --> FF
    MP --> MD
    MP --> PP
    MP --> PX
    FF --> AC
    FF --> FMT
```

### Daemon Package (`resources/daemon/`)

The daemon is structured as a package under `resources/daemon/`:

| Module         | Contents                                                     |
| -------------- | ------------------------------------------------------------ |
| `constants.py` | `SCRIPT_DIR`, `DEFAULT_*`, `STATUS_*` constants              |
| `db.py`        | `PostgreSQLJobDatabase` — PostgreSQL-backed job queue        |
| `config.py`    | `ConfigLockManager`, `ConfigLogManager`, `PathConfigManager` |
| `handler.py`   | `WebhookHandler` + HTML helpers                              |
| `threads.py`   | `_StoppableThread`, `HeartbeatThread`, `ScannerThread`       |
| `worker.py`    | `ConversionWorker`, `WorkerPool`                             |
| `server.py`    | `DaemonServer`, `_validate_hwaccel`                          |

`daemon.py` (project root) is a thin entry point that imports from this package.

### Processing Pipeline

```mermaid
flowchart TD
    A([Input File]) --> B{FFprobe\nvalidation}
    B -- invalid --> Z([Skip / Error])
    B -- valid --> C[Stream analysis\ngenerateOptions]
    C --> D{Hardware accel\navailable?}
    D -- yes --> E[FFmpeg encode\nHW accelerated]
    D -- no --> F[FFmpeg encode\nsoftware]
    E & F --> G{TMDB metadata\nconfigured?}
    G -- yes --> H[writeTags\nmutagen MP4]
    G -- skip --> I[qtfaststart\nmoov atom relocation]
    H --> I
    I --> J["replicate\noutput_dir → copy-to / move-to"]
    J --> K[Post-process scripts]
    K --> L[Plex / Sonarr / Radarr notify]
    L --> M([Done])
```

### Module Reference

| Module                        | Key Class / Function  | Description                                                      |
| ----------------------------- | --------------------- | ---------------------------------------------------------------- |
| `resources/mediaprocessor.py` | `MediaProcessor`      | Core pipeline: validate, convert, tag, replicate                 |
| `resources/readsettings.py`   | `ReadSettings`        | Parses `autoProcess.ini` into typed attributes                   |
| `resources/metadata.py`       | `Metadata`            | TMDB API client + mutagen MP4 tagger                             |
| `resources/postprocess.py`    | `PostProcessor`       | Runs scripts from `post_process/` with env vars                  |
| `resources/log.py`            | `getLogger`           | Logging setup (stdout/stderr only)                               |
| `resources/lang.py`           | —                     | ISO 639 language code conversion                                 |
| `resources/custom.py`         | —                     | Optional hook points loaded from `config/custom.py`              |
| `resources/mediamanager.py`   | —                     | Sonarr/Radarr API helpers for trigger scripts                    |
| `converter/avcodecs.py`       | codec classes         | Video/audio/subtitle codec definitions + FFmpeg encoder mappings |
| `converter/ffmpeg.py`         | `FFMpeg`, `MediaInfo` | FFmpeg/FFprobe wrapper                                           |
| `converter/formats.py`        | —                     | Container format → FFmpeg muxer mappings                         |
| `autoprocess/plex.py`         | —                     | Plex library refresh via PlexAPI                                 |
