# Usage

## macos-cleanup.sh

### Syntax

```bash
bash macos-cleanup.sh [--clean] [--yes] [--help]
```

### Flags

| Flag | Description |
|------|-------------|
| *(none)* | **Dry-run mode** (default) — shows what would be deleted, nothing is touched |
| `--clean` | Enables actual deletion. Optional sections ask for confirmation |
| `--yes` | Combined with `--clean`: skips all prompts and cleans everything automatically |
| `--help` | Prints usage information |

### Examples

```bash
# See what would be cleaned — safe to run anytime
bash macos-cleanup.sh

# Clean with interactive prompts for optional sections
bash macos-cleanup.sh --clean

# Clean everything without any prompts (great for scheduled tasks)
bash macos-cleanup.sh --clean --yes
```

### Recommended workflow

```
1. bash macos-cleanup.sh              ← preview first
2. read the output
3. bash macos-cleanup.sh --clean      ← clean when ready
```

### Running on a schedule

You can automate cleanup with a weekly cron job:

```bash
# Open crontab editor
crontab -e

# Add this line to run every Sunday at 9:00 AM
0 9 * * 0 bash /path/to/mac-janitor/macos-cleanup.sh --clean --yes >> /tmp/mac-janitor.log 2>&1
```

---

## mac-find-space.sh

The diagnostic companion tool. Read-only — nothing is ever deleted.

```bash
bash mac-find-space.sh
```

See the [mac-find-space](mac-find-space) wiki page for full details.
