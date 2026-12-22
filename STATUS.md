# QuickCopy — status

_Last updated: 2026-12-18_

**What it is:** a small Windows desktop dock (Python + Tkinter, one file) that holds snippets of text you reuse. Click a row's button to copy the exact text. Snippets are stored locally as JSON.

**Current version:** `0.4.1-preview.1`, a private GitHub prerelease published 2026-11-10.

**State:** stable. No review findings are open. All work on `feat/quickcopy-desktop` was merged to `main` in PR #2 (merge commit `64aaad6`, 2026-11-10). The branch and `main` have identical trees. Start any new work on a fresh branch off `main`.

**Verification as of the last release:**
- 23 automated tests pass on Windows with no skips. Windows CI passes on GitHub Actions (`.github/workflows/windows.yml`).
- The packaged `QuickCopy.exe` was checked by hand with real mouse input: hover, select, drag in both directions, outside-drop cancel, exact copy, edit, and restart persistence.
- Still not checked by hand: taskbar pin/reopen, physical multi-monitor and display-scaling setups, and pasting from the packaged exe after it exits.

**Platform:** the target is Windows 10/11 only. On Linux, most code and 20 of the 23 tests are expected to run (not yet tried). Clipboard persistence, window placement, single-instance handling and `.exe` packaging need Windows. See [docs/HANDOFF.md](docs/HANDOFF.md#windows-specific-parts-and-linux).

**Not in the app:** there is no system-tray icon, no global hotkey and no installer. The app is one unsigned `.exe` that you pin to the taskbar.

**Next up:** see [docs/HANDOFF.md § Next 5 steps](docs/HANDOFF.md#next-5-steps).

More detail: [docs/HANDOFF.md](docs/HANDOFF.md) · [docs/decisions.md](docs/decisions.md) · [CHANGELOG.md](CHANGELOG.md)
