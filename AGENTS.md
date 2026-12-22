# QuickCopy

Small Windows 10/11 dock for copying saved text snippets, built with Python and
Tkinter.

Read `docs/HANDOFF.md` before packaging or releasing, and `docs/decisions.md` before
changing the clipboard, window, drag or storage behavior.

## Commands
Windows:
- Run: `py quickcopy.py`
- Test: `py -m unittest discover -s tests -v` (23 tests, 0 skips expected)
- Syntax: `py -m py_compile quickcopy.py tests\test_quickcopy.py`
- Build: `powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1`

Linux, for development only (needs `python3-tk` and `xvfb`):
- Test: `xvfb-run -a python3 -m unittest discover -s tests -v`
  (20 pass and 3 Windows-only tests skip)
- Syntax: `python3 -m py_compile quickcopy.py tests/test_quickcopy.py`

## Done means
Tests and syntax pass. The full check is the Windows CI job in
`.github/workflows/windows.yml`, which also builds the exe. A Linux pass doesn't
cover the clipboard, window placement, single instance or the exe, so list those as
not checked.

## Easy to get wrong
- Set `LOCALAPPDATA` to a temporary folder before running the app for testing.
  Otherwise it opens and saves the real snippets.
- Close any running QuickCopy before testing on Windows, or the single-instance
  test skips itself.
- Keep the Win32 clipboard code. With Tk's own clipboard, copied text disappears
  when the app closes.
- Keep the check on mouse release in `end_drag`. The packaged app can get a press
  and release with no movement between them, which used to cancel drags.
- The app uses only the standard library. Pillow is for the tools in `tools/`.
- A release needs new numbers in `assets/version-info.txt`, in both the tuples and
  the strings, plus the README links and changelog.

## Off limits
- This repo is public, even though older docs call it private. Use only made-up
  snippets in tests, screenshots and issues.
