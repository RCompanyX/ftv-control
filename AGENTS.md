# AGENTS.md

Guidance for AI / contributor sessions working in this repo.

## What this repo is

A single Python script (`ftv`) that controls an Amazon Fire TV via ADB over WiFi.
No build system, no lint, no dependencies beyond Python 3 and `adb`.
The script is the only artifact; unit tests live in `tests/`.

## Verification

Verify changes in three steps:

1. **Syntax check:** `python3 -m py_compile ftv`
2. **Unit tests:** `python3 -m unittest discover -s tests -v`
3. **Manual test against a live Fire TV:** copy the script to the working
   location and run a subcommand:
   ```sh
   cp ftv ~/bin/ftv && ~/bin/ftv status
   ```

A Fire TV with ADB Debugging enabled must be on the same network. The Fire TV's
IP is stored in `~/.config/ftv/config.json` (not in the repo).

## Gotchas

- **Two copies of the script:** the repo copy (`./ftv`) and the live copy
  (`~/bin/ftv`). Edit the repo copy, then sync on request with
  `cp ftv ~/bin/ftv` to test against a real device.
- **No copyrighted references:** examples in `README.md` and code comments must
  not name real apps, movies, or brands. Use generic placeholders
  (e.g. `com.example.app`).
- **Comment style:** do not add comments containing `ponytail:` or references
  to internal modes. Keep comments focused on the technical behavior.

## Confirmation required

- **Copy to live:** never `cp ftv ~/bin/ftv` without the user explicitly asking
  for it. Only copy when asked.
- **Commit:** never `git commit` without the user explicitly asking for it.
- **Push:** never `git push` without the user explicitly asking for it.

## Script architecture

`ftv` uses subcommand dispatch in `main()` (bottom of file). Most subcommands
call `keyevent` which wraps `adb shell input keyevent`.

`ftv launch` has a two-stage fallback: it tries `monkey` with the LAUNCHER and
LEANBACK_LAUNCHER categories first, then falls back to resolving the app's
MAIN activity via `cmd package resolve-activity` and launching it with
`am start`. The fallback is for apps that expose neither category.

`ftv stream` deduces the host's LAN IP with a no-send UDP socket trick,
launches VLC on the Fire TV with an `am start VIEW` intent pointing at an
`http.server` it runs on port 8765 (optional second argument), and blocks
serving the file until interrupted. The server binds to the LAN IP and only
answers on a random tokenized path.

## Repo

Default branch is `main`.
