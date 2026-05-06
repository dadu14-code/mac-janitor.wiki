# mac-find-space

`mac-find-space.sh` is a read-only diagnostic companion to `macos-cleanup.sh`. It helps you understand where your disk space went before you start cleaning.

**Nothing is deleted when you run this script.**

## Usage

```bash
bash mac-find-space.sh
```

## What it shows

### 1. Disk overview
A quick summary of your main volume — total size, used, free and percentage full.

### 2. Largest folders by area
Breaks down disk usage across the most common locations:

- Home directory (`~`)
- Library and Application Support
- Downloads, Documents, Desktop, Movies
- iCloud local copies
- Applications
- System data (`/private/var`)

### 3. Files larger than 500 MB
Uses **Spotlight** (`mdfind`) to find large files instantly — no slow full-disk scan. Results appear in seconds because macOS already maintains the index.

Common culprits found here:
- Virtual machine disk images (`.utm`, `.vmwarevm`, `.vmdk`)
- Old iOS firmware updates
- Large video files
- Downloaded installers and `.zip` archives

### 4. Time Machine local snapshots
Lists all local snapshots stored on your disk with their identifiers. Includes the exact command to delete them if you want to reclaim that space.

### 5. iOS backups
Shows the total size and number of iPhone/iPad backups in `MobileSync/Backup`, with instructions for removing old ones via Finder.

### 6. Virtual machines
Detects disk images from UTM, VMware Fusion, Parallels, and VirtualBox. These are often the single biggest space hog on a Mac.

## Recommended workflow

```bash
# Step 1 — find out what's eating your disk
bash mac-find-space.sh

# Step 2 — clean it up safely
bash macos-cleanup.sh --clean
```

## Why Spotlight instead of `find /`?

A full-disk scan with `find /` can hang on macOS because it tries to traverse protected system paths, network volumes, and special filesystems. `mdfind` queries the Spotlight index which macOS keeps up to date in the background — results are instant and never get stuck.
