# Maintaining this fork

- `origin`: https://github.com/s0rasiruha/omarchy-stocks.git
- `upstream`: https://github.com/5d0tal1gat0r/omarchy-stocks.git
- Plugin ID: `io.github.s0rasiruha.stocks`
- Preserve the original LICENSE and upstream history.

## Changes and checks

Develop in a separate checkout on a topic branch. Run the Node model tests and
Omarchy manifest validation before merging. Check QML against the installed
Omarchy shell, then verify the ticker, panel, refresh, chart ranges and currency
switch on the desktop. A passing model test does not verify shell compatibility.
Keep user watchlists and preferences in shell.json, not in repository defaults.

## Upstream updates

Fetch upstream explicitly with `git fetch upstream`. Review changes using
`git log --oneline HEAD..upstream/main` and `git diff HEAD...upstream/main`.
Merge selected updates on a topic branch, resolve conflicts while retaining our
plugin identity, rerun checks, and merge only after review. Do not automatically
reset this fork to upstream or overwrite the installed plugin from upstream.

## Runtime and updates

The widget contacts Yahoo Finance when enabled, on refresh, and periodically
(default: every five minutes). Disable the plugin to stop its background work:
`omarchy plugin disable io.github.s0rasiruha.stocks`.

Push tested changes to origin, then use
`omarchy plugin update io.github.s0rasiruha.stocks` to update the installed copy.
Record the previously working commit before updates so regressions can be
reverted in this repository and distributed through the same update command.
