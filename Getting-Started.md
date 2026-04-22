# Getting Started

This guide is the fastest path from a fresh checkout to a working conversion or daemon setup.

For full option reference, see:

- [Configuration](Configuration)
- [Daemon Mode](Daemon-Mode)
- [Docker Compose Quick Start](Docker-Compose-Quick-Start)
- [Hardware Acceleration](Hardware-Acceleration)

## Requirements

- Python 3.12+
- FFmpeg (system install or via `ffmpeg_dir` in daemon.json)
- Python packages: `pip install -r setup/requirements.txt`

Optional:

- qBittorrent integration: `pip install -r setup/requirements-qbittorrent.txt`
- Deluge integration: `pip install -r setup/requirements-deluge.txt`
- OpenVINO analyzer runtime: `pip install -r setup/requirements-openvino.txt`

## Quick Start

### With mise (recommended)

```bash
git clone https://github.com/newdave/sma-ng && cd sma-ng
mise install
mise run install
mise run config
mise run convert -- /path/to/file.mkv
mise run daemon
```

### Without mise

```bash
git clone https://github.com/newdave/sma-ng && cd sma-ng
python3 -m venv venv && source venv/bin/activate
pip install -r setup/requirements.txt
make config
python manual.py -i /path/to/file.mkv -a
python daemon.py --host 0.0.0.0 --port 8585
```

### With Docker Compose

If you want the fastest daemon setup path, see [Docker Compose Quick Start](Docker-Compose-Quick-Start).

## First-Time Verification

### 1. Confirm FFmpeg is available

```bash
ffmpeg -version
ffprobe -version
```

### 2. Preview options without converting

```bash
python manual.py -i /path/to/file.mkv -oo
```

This exercises config loading, probing, stream selection, encoder selection, and optional analyzer recommendations without writing output.

If you enable the analyzer, the preview JSON includes an `analyzer` section showing any bounded recommendations. For OpenVINO, you can target `CPU`, `GPU`, `NPU`, or composite selectors such as `AUTO:NPU,CPU`. Today the backend primarily validates runtime/device availability and planner wiring; richer model-backed inference is reserved for later expansion.

### 3. Test a real conversion

```bash
python manual.py -i /path/to/file.mkv -a
```

### 4. If using GPU acceleration, verify it explicitly

```bash
make detect-gpu
# or
mise run detect-gpu
```

## Minimum Config to Review

### `[Converter]`

Check `ffmpeg`, `ffprobe`, `output-format`, `copy-to`, `move-to`, `delete-original`, and `post-process`.

### `[Video]`

Check `codec`, `gpu`, `max-bitrate`, `crf-profiles`, and `preset`.

### `[Analyzer]`

Review this section only after the baseline conversion path already works.

Check:

- `enabled`
- `backend`
- `device`
- `max-frames`
- `target-width`
- the `allow-*` toggles

Start with `enabled = false`, get a clean preview/conversion first, then enable it once the rest of the pipeline is stable.

## Safe First Commands

```bash
python manual.py -cl
python manual.py -i /path/to/file.mkv -oo
python manual.py -i /path/to/file.mkv -a -nm -nc -nd
```

## What to Read Next

- [Configuration](Configuration)
- [Hardware Acceleration](Hardware-Acceleration)
- [Daemon Mode](Daemon-Mode)
- [Integrations](Integrations)
- [Deployment](Deployment)
