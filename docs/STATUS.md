# Project status

Last updated: 2026-11-10

## Where things stand

- **Current release:** 1.1.0, published on GitHub as a normal (non-pre) release: https://github.com/abhijithkm/md-reader/releases/tag/v1.1.0
- **Branch:** `main` is at the merge of PR #5 (`f11c2f0`); CI was green on that commit.
- **Assets:** `MDReader-Setup-1.1.0.exe`, `MDReader-Portable-1.1.0.exe`, the installer `.blockmap`, `latest.yml`, `SHA256SUMS.txt`.
- **Builds are unsigned.** Windows SmartScreen warns on first run.

## What 1.1.0 added

- Multiple tabs, one Markdown file per tab, like Notepad.
  - A link opens in the same tab; Ctrl+click or middle-click opens it in a new tab.
  - Opening a file that is already open switches to its tab.
  - Tabs are reopened at the next start (can be turned off in settings).
- Automatic update check and install from GitHub Releases.
- Redesigned interface.

See `CHANGELOG.md` for the full list and `docs/ARCHITECTURE.md` for how tabs work (the main process owns the tabs; the page names a tab only by an id it was given).

## Verified

- Unit, renderer, integration and end-to-end suites passed in CI, and the release workflow passed, including installer install and uninstall and the end-to-end run against the installed app.

## Not verified

- The update path from a real installed 1.0.0: copies of 1.0.0 have no updater and need one manual update to 1.1.0. The first real test of the updater is the next release after 1.1.0.
- 1.1.0 was published as final without a beta rehearsal, although `docs/RELEASING.md` advises betas first.
- A real network share, screen readers, and the manual checklist in `docs/TESTING.md`.
- A manual install and SHA-256 comparison on a clean machine (`docs/RELEASING.md`, step 8). The workflow checked the checksums.

## Known gaps

- Back and reload read a document without the link policy applied, as in 1.0.0.

## Housekeeping

- Open Dependabot pull requests (GitHub Actions bumps: `download-artifact`, `setup-node`, `upload-artifact`).
- Old local branches: `feat/auto-update`, `feat/tabs`, `feat/ui-redesign`, `fix/ci-electron`.
- A bad release cannot be removed (tags and releases are not deleted); a fix would ship as 1.1.1.
