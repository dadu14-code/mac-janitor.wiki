# Installation

No installation required. mac-janitor is a standalone bash script — download it and run it.

## Option 1 — Clone the repository (recommended)

```bash
git clone https://github.com/dadu14-code/mac-janitor.git
cd mac-janitor
chmod +x macos-cleanup.sh mac-find-space.sh
```

Cloning makes it easy to pull future updates with `git pull`.

## Option 2 — Download directly

```bash
curl -O https://raw.githubusercontent.com/dadu14-code/mac-janitor/main/macos-cleanup.sh
curl -O https://raw.githubusercontent.com/dadu14-code/mac-janitor/main/mac-find-space.sh
chmod +x macos-cleanup.sh mac-find-space.sh
```

## Requirements

| Requirement | Notes |
|-------------|-------|
| macOS Ventura, Sonoma, or Sequoia | May work on older versions |
| bash | Pre-installed on all Macs |
| `bc` | Pre-installed on all Macs |
| Xcode CLI tools | Only needed for simulator cleanup |
| Homebrew | Only needed for Homebrew cache cleanup |
| npm / pip | Only needed for their respective cache cleanups |

## Verify the download

Before running any script from the internet, it's good practice to read it first:

```bash
cat macos-cleanup.sh
```

The script is fully commented and contains no obfuscated code.

## Updating

If you cloned the repo:

```bash
cd mac-janitor
git pull
```
