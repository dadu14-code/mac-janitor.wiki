# Welcome to mac-janitor

**mac-janitor** is a free, open-source disk cleanup utility for macOS written in pure bash. No app to install, no subscription, no telemetry — just a script that safely reclaims your disk space.

## Quick start

```bash
# Preview what would be cleaned (nothing is deleted)
bash macos-cleanup.sh

# Clean interactively
bash macos-cleanup.sh --clean
```

## Wiki pages

| Page | Description |
|------|-------------|
| [Installation](Installation) | How to download and set up the scripts |
| [Usage](Usage) | All options, flags and examples |
| [What it cleans](What-it-cleans) | Full list of everything the script touches |
| [mac-find-space](mac-find-space) | How to use the diagnostic companion tool |
| [FAQ](FAQ) | Common questions and troubleshooting |
| [Contributing](Contributing) | How to contribute to the project |

## How much space can I recover?

Results vary by user, but in real-world testing on a 256 GB Mac mini:

| Source | Recovered |
|--------|-----------|
| User & system caches | 2–5 GB |
| Xcode artefacts | 5–20 GB |
| Time Machine snapshots | 10–50 GB |
| Game data (if unused) | 5–25 GB |
| iMazing backups | 10–30 GB |
| **Total** | **30–100+ GB** |

## Philosophy

> Safe by default. Loud about what it does. Never touches what it shouldn't.

- **Dry-run first** — the default mode shows you everything before deleting anything
- **No surprises** — every deleted path is explicitly listed in the script
- **No root required** — most sections run without `sudo`
- **No dependencies** — works on any Mac with bash and `bc` (both pre-installed)
