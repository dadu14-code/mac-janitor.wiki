# Contributing

Contributions are welcome! Whether you want to fix a bug, add support for a new app, or improve the documentation, here's how to get involved.

## Ways to contribute

- **Report a bug** — open an Issue describing what happened and on which macOS version
- **Suggest a new cleanup target** — open an Issue with the path and why it's safe to clean
- **Add game / app support** — the `GAMES` array in `macos-cleanup.sh` is easy to extend
- **Improve the documentation** — typos, clarity, translations are all welcome
- **Test on older macOS versions** — Monterey, Big Sur compatibility reports are appreciated

## Development setup

```bash
git clone https://github.com/dadu14-code/mac-janitor.git
cd mac-janitor
```

No build step needed — it's plain bash.

## Guidelines

### Safety first
Any new cleanup target must meet all of these criteria:
- The path is **never** part of active user data (documents, photos, etc.)
- The app or system **regenerates** the content automatically
- It has been **tested** in dry-run and real mode without breaking anything
- The path is **not** inside iCloud Drive, OneDrive, or other sync folders

### Code style
- Use the existing `do_clean` / `clean_contents` functions — don't add custom `rm` calls
- Keep new sections self-contained with a clear `[N] Section name` header
- Add a comment explaining what the path contains and why it's safe to remove
- Test with `--clean` (interactive) before `--clean --yes` (automatic)

### Submitting a pull request

1. Fork the repository
2. Create a branch: `git checkout -b feature/add-docker-cleanup`
3. Make your changes
4. Test in dry-run mode: `bash macos-cleanup.sh`
5. Test in clean mode on a non-critical machine: `bash macos-cleanup.sh --clean`
6. Open a Pull Request with a clear description of what was added and why

## Reporting issues

When opening a bug report, please include:
- macOS version (`sw_vers`)
- The exact command you ran
- The full terminal output
- What you expected vs what happened
