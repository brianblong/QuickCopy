# QuickCopy — key decisions

Each entry gives the decision, the reason, and where it shows up in the code. These are taken from the review and workflow records in `docs/development/`, the CHANGELOG and the code, as of 2026-12-18.

## Platform and stack

### 1. Windows 10/11 only, written in Python + Tkinter
- **Why:** the owner wanted a small taskbar-pinnable Windows utility. Tkinter ships with Python, so the app needs no third-party runtime packages and the source stays one readable file.
- **Trade-off:** Windows-native behavior (clipboard, placement, single instance) has to be written by hand with `ctypes`.

### 2. Standard library only at runtime, with `ctypes` instead of pywin32
- **Why:** this keeps the source runnable with a plain `py quickcopy.py` and keeps the packaged exe small. CONTRIBUTING says to avoid runtime dependencies "unless they solve a concrete problem." Pillow is used only by the developer tools.

### 3. One module (`quickcopy.py`)
- **Why:** the feature set is small (list, copy, add/edit/delete, reorder), and one file is easy to review. Split it only if a real seam appears.

## Clipboard

### 4. Win32 `CF_UNICODETEXT` handed to Windows at copy time, instead of Tk's clipboard
- **Why:** the first independent review found a **High** bug. Tk provides clipboard data only when another app asks for it, so the copied text vanished as soon as QuickCopy exited. The fix copies UTF-16LE text into `GlobalAlloc` memory and passes it to `SetClipboardData`, after which Windows owns and frees it.
- **Detail:** a hidden native `STATIC` window owns the clipboard while the data is set, so Tk's own shutdown can't clear it. `OpenClipboard` is retried 10 times because clipboard managers briefly hold the lock.
- **Guarded by:** `test_clipboard_survives_copying_process_exit`, which copies in one process and reads from another after the first exits.

## Window behavior

### 5. Start in the bottom-right of the pointer's monitor, inside the work area
- **Why:** the owner wanted the dock right above the taskbar. The code positions the decorated frame (`GetAncestor(GA_ROOT)` + `GetWindowRect`), not just the Tk client area, so the title bar is included. It uses the monitor's *work* area so the taskbar is never covered, and a 12 px margin. It runs from `after_idle` so Tk has measured the window first.

### 6. Single instance: named mutex plus a window property marker
- **Why:** launching from a pinned taskbar icon should focus the app that's already open, not open a second copy. The first version found the window by title, but review found it could pick up a stale or preview window that also had the title "QuickCopy". Now only the real main window carries a `SetPropW(APP_ID)` marker, and a second launch restores only a window with that marker.
- **Guarded by:** `test_second_launch_restores_own_window_with_same_title_preview`.

### 7. Explicit AppUserModelID, system DPI awareness, dark DWM title bar
- **Why:** these give stable taskbar pinning and grouping for both the exe and the source run, sharp text at the system scale, and a title bar that matches the charcoal UI. Older Windows versions ignore the DWM attributes.

## UI design

### 8. Floating dock (concept 4) instead of the wider dark card window
- **History:** the initial list with an input field → v0.2 dark 400 × 370 window → v0.3 floating dock.
- **Why:** the owner picked the simplest option: a narrow 260 × 398 window (minimum 240 × 320) with icon-only round copy buttons and a centered **+**. There are no permanent headings, counters or input field. Add and Edit share one panel that appears only when needed.

### 9. Copy buttons only copy; editing is a double-click or the context menu; deletion asks first
- **Why:** this keeps one-click copy safe. Keyboard access is kept: Tab to a button, then Shift+F10 or the Menu key opens Edit/Delete.

### 10. Drag reorder rules
- Drag starts **only from the row text**. Copy buttons never start a drag.
- There is a **6-pixel threshold**, so clicks and double-clicks never reorder.
- The order is saved **only on release** inside the list. Escape, releasing outside the list, or opening a menu or the editor cancels the drag.
- Holding near the top or bottom edge auto-scrolls, checking every 80 ms within 24 px of the edge.
- Moves work by row index, not by text, so duplicate rows and an open edit stay correct.
- **Alt+Up/Down** is the keyboard alternative.
- **Why release without motion still counts (0.4.1):** in the packaged exe, Windows sometimes sent a press and a release with no motion events in between, so drags were silently cancelled. `end_drag` now runs the release position through the same threshold check. Real hands-on tests of the packaged exe confirmed the fix. Guarded by `test_drag_release_without_motion_still_reorders`.
- **Hover and selected states (0.4.1):** rows get gray highlights so it's clear what will be dragged. A fast click followed by a drag doesn't open the editor.

## Storage

### 11. Plain JSON list of strings in `%LOCALAPPDATA%\QuickCopy\snippets.json`
- **Why:** it's local, private to the user profile, easy to back up (copy one file), and outside the repo and the exe. Accounts, sync, telemetry and network use were deliberately left out.
- **Trade-off:** the file is not encrypted, which the README states.

### 12. Atomic saves; never overwrite a bad file; saves happen only on success
- **Why:** an interrupted write must not lose data. The app writes `snippets.tmp`, calls `fsync`, then calls `replace`. A malformed file causes an error, and the file is left untouched. A failed save leaves the list, the order and the editor text unchanged so you can try again.
- **First run:** fictional examples are used, and they are copies, so they can't be changed through shared state.

## Build, release and process

### 13. PyInstaller one-file windowed exe, unsigned, with no installer
- **Why:** this is the simplest distribution: download one `QuickCopy.exe`, put it in a folder, pin it. It needs no Python. The version is embedded in `assets/version-info.txt` so it shows in Properties → Details. PyInstaller is pinned (6.16.0) for repeatable builds.
- **Not done:** code signing, an installer (MSI or Inno Setup), auto-update, a tray icon and a global hotkey.

### 14. `build.ps1` reuses an existing `.venv`
- **Why:** rebuilding failed when the script tried to replace a Python interpreter that tests or another build were still using.

### 15. Private repo, private prereleases with `SHA256SUMS.txt`, and the owner merges
- **Why:** the project is a preview still being refined. Each release is checked again after download (size, SHA-256, file version) to confirm the uploaded asset matches the tested build.

### 16. Lead, then independent reviewer, then GitHub agent
- **Why:** every change got an independent review. The review records had to separate checks that were actually run from static reading or checks left manual. That process found the clipboard-on-exit bug, the same-title collision and the packaged drag failure. Hands-on checks of the packaged exe use an isolated `LOCALAPPDATA` with fictional data.

### 17. Screenshots captured natively with fictional data
- **Why:** the docs show the app's own pixels, captured through `PrintWindow`, with no cursor or overlay and no retouching. No personal data appears in the repo.

### 18. CI runs on Windows only
- **Why:** the behavior that matters (clipboard ownership, placement, single instance, the exe build) exists only on Windows. If Linux becomes a development environment, consider adding a Linux job running the 20 Tk-only tests under Xvfb. That needs a decision first; see HANDOFF next steps.
