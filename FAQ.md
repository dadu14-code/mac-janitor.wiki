# FAQ

## General

### Is this safe to run?
Yes. The script runs in dry-run mode by default and never deletes anything unless you explicitly pass `--clean`. Every path it touches is documented in [What it cleans](What-it-cleans). The script contains no obfuscated code — you can read every line before running it.

### Do I need to install anything?
No. The scripts require only `bash` and `bc`, both of which come pre-installed on every Mac. Some sections (Homebrew, npm, pip, Xcode) only activate if those tools are already on your system.

### Do I need sudo?
Most sections run without `sudo`. A few system log paths may need elevated permissions, but the script handles this gracefully and skips what it can't access.

### Will my apps stop working after cleaning?
No. The script only removes caches, logs, and temporary files — everything that apps regenerate automatically. It never touches app binaries or user data.

### How often should I run this?
Once a month is usually enough for most users. If you develop with Xcode or install/uninstall games frequently, running it every two weeks makes sense.

---

## Space & results

### I only freed a few GB, not 30+. Why?
Results depend heavily on your usage patterns. The biggest wins typically come from Time Machine snapshots, Xcode artefacts, and unused game data — if you don't use those, the gains are smaller. Use `mac-find-space.sh` first to identify where your space actually is.

### macOS still shows a lot of "System Data". What is that?
macOS groups several things under "System Data" in Storage settings, including Time Machine snapshots, cached updates, and APFS metadata. Running the snapshot cleanup section of the script is the most effective way to reduce it. Some of it is managed directly by macOS and cannot be removed manually.

### My iCloud shows a lot of space used. Can the script help?
The script never touches iCloud files. To reduce iCloud's local footprint, go to System Settings → Apple ID → iCloud → Manage and remove files you no longer need, or enable "Optimise Mac Storage" to let macOS keep only recently used files locally.

---

## Troubleshooting

### The script says `bc: command not found`
This shouldn't happen on a standard Mac, but if it does:
```bash
brew install bc
```

### I get `permission denied` errors
Run the script with `sudo` for system-level paths:
```bash
sudo bash macos-cleanup.sh --clean
```

### Xcode sections are skipped even though I have Xcode
The script checks for `~/Library/Developer/Xcode`. If you installed Xcode in a non-standard location, those sections will be skipped. You can clean manually:
```bash
rm -rf ~/Library/Developer/Xcode/DerivedData
```

### The Time Machine snapshot section shows nothing but macOS Storage still shows snapshots
Try running:
```bash
tmutil listlocalsnapshots /
tmutil listlocalsnapshots /System/Volumes/Data
```
Snapshots can exist on multiple volumes. The script targets `/` — if yours are on `/System/Volumes/Data`, run `tmutil deletelocalsnapshots` manually against that volume.

### Something was deleted that I needed
The script never empties `~/Documents`, `~/Downloads`, `~/Desktop`, or any other user-facing folder. If something important was in a cache folder (unlikely but possible), check your Trash — some removals may land there depending on system settings. For `--clean --yes` mode, consider running `--clean` interactively first.
