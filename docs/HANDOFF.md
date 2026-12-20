# QuickCopy handoff

_Written 2026-12-18 for the move to a Linux VM dev setup (T3 Code). This is based on the repository, its review records in `docs/development/`, and the live GitHub state at that date._

## What QuickCopy does

QuickCopy is a small, always-available window for the text you paste over and over: links, IDs, certification numbers, boilerplate.

- It opens as a narrow 260 × 398 "floating dock" in the lower-right corner of the monitor under the pointer, just above the taskbar.
- Each snippet is a row with a round copy button. Clicking the button copies the **exact** original text, including line breaks, Unicode and leading/trailing whitespace. A checkmark and a `Copied.` label confirm the copy.
- **+** opens a panel to add a snippet. Ctrl+Enter saves and Escape cancels. Double-click a row, or right-click it and choose Edit, to change it. Right-click → Delete removes it after a confirmation.
- To reorder, drag the row text up or down. A line shows where it will land, and the order is saved when you release. Alt+Up/Down does the same from the keyboard.
- Launching it a second time brings the existing window forward instead of opening a second copy.
- Copied text stays on the clipboard after QuickCopy closes.
- Everything is local. Snippets live in `%LOCALAPPDATA%\QuickCopy\snippets.json` as plain JSON. There are no accounts, no sync, no telemetry and no network use. The file is not encrypted.

Screenshots are in `docs/images/` and the README.

## Tech stack

| Layer | Choice |
| --- | --- |
| Language | Python 3.12+ (CI uses 3.12) |
| UI | Tkinter / ttk (`clam` theme, custom charcoal palette), standard library only |
| Windows integration | `ctypes` calls into `user32`, `kernel32`, `dwmapi` and `shell32`. No pywin32. |
| Storage | JSON list of strings, written atomically (temp file + `fsync` + replace) |
| Tests | `unittest`, driving real Tk widgets with temporary storage and fictional text |
| Packaging | PyInstaller 6.16.0 (pinned in `requirements-build.txt`), `--onefile --windowed`, with Windows version metadata from `assets/version-info.txt` |
| CI | GitHub Actions, `windows-latest` only: tests, `py_compile`, PowerShell parse of `build.ps1`, and an exe build |
| Dev-only tools | Pillow, used by `tools/generate_icons.py` (cross-platform) and `tools/capture_screenshots.py` (Windows-only) |

Layout:

```text
quickcopy.py               the whole app (~680 lines): UI, Win32 helpers, storage
tests/test_quickcopy.py    23 tests
build.ps1                  Windows exe build
assets/                    icons, button PNGs, version-info.txt
tools/                     icon generator, native screenshot capture
docs/development/          historical review / workflow / release records
.github/workflows/windows.yml
```

## The `feat/quickcopy-desktop` branch

This was the one long-lived feature branch for the whole desktop app. It went through every redesign: initial app → dark redesign → floating dock → drag-to-reorder → packaged drag fix. It was merged to `main` twice:

- PR #1: the app through the v0.3 floating dock
- PR #2: drag-to-reorder and the 0.4.1 packaged-drag fix. Merged 2026-11-10, merge commit `64aaad6`.

As of 2026-12-18, `origin/main` contains every commit on this branch and the two trees are identical. **The branch has nothing unmerged.** Create new branches from `main`. The branch can be deleted once you no longer need it as a reference.

> Note: `docs/development/GITHUB_HANDOFF.md` and `WORKFLOW.md` still say PR #2 is a draft and should not be merged. That is stale. They were written before the owner merged it.

## Build, run, test, package

### Windows (fully supported)

```powershell
py quickcopy.py                                   # run from source
py -m unittest discover -s tests -v               # 23 tests; expect 0 skips
py -m py_compile quickcopy.py tests\test_quickcopy.py
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1   # -> dist\QuickCopy.exe
```

- `build.ps1 -Python 'C:\path\python.exe'` works if the `py` launcher is missing. The script creates `.venv` only if it doesn't exist, installs the pinned PyInstaller, and needs internet access the first time.
- To test without touching real snippets, point `LOCALAPPDATA` at a temp folder before launching (`$env:LOCALAPPDATA = 'C:\temp\qc-test'`).
- The single-instance test skips itself if a real QuickCopy is already running. Close it first if you want 0 skips.

### Linux (development only; not yet tried)

The commands below are the expected recipe and have not been run yet. Record the actual result here after the first run.

```bash
sudo apt install python3 python3-tk xvfb        # Tk plus a virtual display for the tests
python3 quickcopy.py                            # runs on a desktop session; see limitations below
xvfb-run -a python3 -m unittest discover -s tests -v
python3 -m py_compile quickcopy.py tests/test_quickcopy.py
```

- Expect **3 tests skipped**, because they are guarded by `sys.platform == "win32"`: taskbar placement, single-instance restore, and clipboard survival after the process exits. The other 20 use only Tk and should run under Xvfb.
- Layout and size tests depend on font metrics. "Segoe UI" doesn't exist on Linux, so Tk will substitute a font, and a size-based assertion could fail for that reason alone. Read any failure with that in mind before treating it as a real bug.
- On Linux, the app with no `LOCALAPPDATA` set stores data in `~/QuickCopy/snippets.json`. Set `LOCALAPPDATA=/tmp/qc-test` to keep test data separate.

### Packaging and releases

- The `.exe` **must be built on Windows**. PyInstaller doesn't cross-compile, and `build.ps1` uses Windows paths (`.venv\Scripts`) and the Windows `;` separator for `--add-data`.
- On a Linux VM, the practical options are a Windows machine or VM, or GitHub Actions. CI already runs `build.ps1` on `windows-latest` but **doesn't upload the exe as an artifact yet** (see next steps).
- Releases so far were built locally and published by hand as **private prereleases**. Each one has `QuickCopy.exe` and `SHA256SUMS.txt`. To release:
  1. Bump `assets/version-info.txt` (both the tuples and the strings).
  2. Update the README links and CHANGELOG.
  3. Build the exe and record its size and SHA-256.
  4. Tag and publish the prerelease.
  5. Download the asset again and check its hash and file version.
- Current release: `v0.4.1-preview.1`, `QuickCopy.exe` at 10,651,578 bytes, SHA-256 `0BBE5398044FAE44DE96D9862F1C0CD5CFCDBE8C65BE79DB0BDCD44CE4203EE4`.
- The exe is unsigned, so Windows SmartScreen may warn on first launch.

## Windows-specific parts and Linux

| Area | What it does on Windows | On Linux |
| --- | --- | --- |
| **Clipboard** (`write_clipboard`) | Puts the text on the clipboard as `CF_UNICODETEXT` through the Win32 API, using a hidden `STATIC` window as owner, so Windows keeps the text after QuickCopy exits. | Falls back to Tk's `clipboard_append`. Copying works while the app is open, but on X11 (and XWayland) the app owns the selection, so **copied text disappears when QuickCopy closes** unless a clipboard manager is running. |
| **Window placement** (`position_window`) | Moves the whole window frame into the pointer monitor's work area, 12 px from the bottom-right, above the taskbar. Also sets a dark title bar through DWM. | Does nothing. The window manager decides where the window goes, and the title bar uses the system theme. |
| **Single instance** (`claim_instance`, `register_window`) | Named mutex `Local\QuickCopy.Desktop.1`, plus a window property marker so a second launch restores only the real window. | Does nothing. **Several copies can run at once** against the same JSON, and the last save wins. |
| **Taskbar identity / DPI** (`main`) | `SetCurrentProcessExplicitAppUserModelID` (taskbar pinning and grouping) and `SetProcessDPIAware`. | Skipped. |
| **Icon** | `.ico` through `iconbitmap`, plus the PNG through `iconphoto`. | Only the PNG `iconphoto` is used. That works. |
| **Mouse wheel** | Bound to `<MouseWheel>`. | Probably **broken with Tk 8.6 on X11**, which sends wheel events as `<Button-4>/<Button-5>` (not bound). Tk 9 may work. The scrollbar and PageUp/PageDown still work. Not verified. |
| **Fonts** | Segoe UI | Falls back to a default font, so spacing will differ a little. |
| **Data path** | `%LOCALAPPDATA%\QuickCopy\snippets.json` | `~/QuickCopy/snippets.json`, which is not the XDG location. |
| **Packaging** (`build.ps1`) | PyInstaller onefile exe with version resource | Can't build the Windows exe. |
| **Screenshots** (`tools/capture_screenshots.py`) | Uses `PrintWindow` to capture the app's own pixels | Windows-only |
| **Tray / global hotkey / installer** | **None of these exist.** The app is a normal window that you pin to the taskbar. There is no `Shell_NotifyIcon`, no `RegisterHotKey` and no installer such as MSI or Inno Setup. | Not applicable |

**Can it be developed on Linux?** Yes, for most work: UI layout, rows, add/edit/delete, drag ordering, storage, and 20 of the 23 tests all run on Tk. **Can it be run on Linux?** Yes, as a rough preview with the limitations above. It isn't a supported target. **What still needs Windows:** anything touching clipboard ownership, placement, single instance, DPI or taskbar behavior; building and checking the `.exe`; and the manual release checks. GitHub Actions can cover automated tests and builds. Real hands-on checks need a Windows machine or VM.

## Current state

- `main` = `feat/quickcopy-desktop` = released `0.4.1-preview.1`, with CI green (runs 42769609686 and 42769616720 on 2026-11-10).
- The repository is **private**, and releases are private prereleases (v0.2.0 through v0.4.1). The owner handles merging and any visibility change.
- `.test-data/` exists only on the old Windows machine and is git-ignored. It holds review fixtures, repro scripts, old exe backups and a local Tcl copy. Nothing in it is needed to continue. Don't copy any personal `snippets.json` to the new setup.

## Known bugs and limitations

The review records end with **no open findings**. Every finding from review was fixed and retested: clipboard emptied on exit, minimized window not restoring, same-title window collision, and drag failing when Windows sent a press and release with no motion in between.

Still open:

1. **Manual Windows checks never done:** taskbar pin and reopen from the pinned icon; physical multi-monitor setups (including negative coordinates) and mixed display scaling; pasting after closing the packaged exe (the source-level test for this passes).
2. **DPI:** the app calls `SetProcessDPIAware`, which is system-DPI aware, not per-monitor. Text may blur when the window moves to a monitor with a different scale. This is an untested inference from the code.
3. **Second launch can exit silently.** If the first instance holds the mutex but its marked window can't be found within about 4 seconds (for example, it is hung or still starting), the second launch quits without any message.
4. **Linux limitations** from the table above: clipboard lost on exit, no single instance, wheel scrolling likely not working, non-XDG data path.
5. **Stale docs:** `docs/development/GITHUB_HANDOFF.md` and `WORKFLOW.md` describe PR #2 as an unmerged draft.
6. **CI builds the exe and then discards it.** There is no artifact upload, so there's no way to get a build without a Windows machine.

## Next 5 steps

1. **Get the Linux dev loop working.** Install `python3-tk` and `xvfb`, run the test suite under `xvfb-run`, and record the actual pass/skip/fail result in this file. Fix or mark any tests that fail only because of font metrics.
2. **Make CI produce the exe.** Add an `actions/upload-artifact` step after `build.ps1` in `windows.yml`, and optionally a tag-triggered job that attaches `QuickCopy.exe` and `SHA256SUMS.txt` to a release. That removes the need for a local Windows build.
3. **Clean up docs and branches.** Mark PR #2 as merged in `docs/development/`, point the README and CONTRIBUTING at this handoff, then start the next feature on a new branch off `main`. Delete `feat/quickcopy-desktop` once it's no longer needed as a reference.
4. **Decide on Linux support.** If it should be a real target, the small fixes are: bind `<Button-4>/<Button-5>` for the wheel, use an XDG data directory, add a lock-file single-instance check, and document or work around clipboard loss on exit. If not, keep Linux as a dev-only environment and say so in the README.
5. **Finish the open Windows checks** on a Windows machine or VM: taskbar pin/reopen, multi-monitor and mixed DPI (consider per-monitor DPI awareness), and paste after the packaged exe exits. Do this before the next release, and before any feature work such as a tray icon or global hotkey, which would be new Windows-only code.

## Ground rules carried over

- Use only fictional data in tests, screenshots and bug reports. Never commit or attach real snippets.
- Keep `.venv`, `build`, `dist`, `.test-data`, `*.spec` and `snippets.json` out of Git. `.gitignore` already covers them.
- Keep runtime dependencies at zero unless one solves a concrete problem.
- PRs should list the checks actually run versus the checks left manual (see the PR template). The owner merges and decides visibility.
