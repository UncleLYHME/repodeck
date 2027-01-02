# Changelog

## Unreleased — 2027-01-02

- Security: `pnpm audit` reports no known vulnerabilities (was 1 high, 8 moderate, 4 low). Overrides: `js-yaml@4` 4.3.3 closes GHSA-2xrw-5p2q-h55j (high); `minimatch` 11.0.10 → 11.0.33 closes GHSA-p9q2-3w37-w9wr, GHSA-69rp-mmxg-f33g and GHSA-x3pc-7mcg-p4r2 (moderate) and GHSA-49wm-jrhm-7jr8 and GHSA-2mvf-44v5-7m6v (low); `@electron/asar>glob` 14.0.6 → 15.0.21 closes GHSA-c2rc-mfgr-7g6v, GHSA-hp5p-9wvv-f553 and GHSA-ph72-6qx5-m2gq (moderate) and GHSA-w4g8-mp59-hhc3 (low); `app-builder-lib>tar` 8.1.7 → 8.2.4 and a new `node-gyp>tar` 8.2.4 close GHSA-4fq2-59rh-c7cw (moderate) and GHSA-q375-c72j-q2hj (low).
- Dependencies: `@tanstack/react-virtual` 3.15.4 → 3.15.7, `electron` 45.8.2 → 45.8.3, `lucide-react` 1.96.0 → 1.98.0. `@types/node` stays on 24 (24.19.5) to match Electron's bundled Node 24.

## Unreleased — 2026-12-26

- Dependencies: `vite` 8.4.4 → 8.4.6 (rolldown 1.6.0), `@vitejs/plugin-react` 6.3.1 → 6.4.0, `@codemirror/view` 6.44.3 → 6.44.5 (the override moves with it), `@tanstack/react-virtual` 3.15.3 → 3.15.4, `lucide-react` 1.94.0 → 1.96.0, `zustand` 5.1.0 → 5.1.1. `@types/node` stays on 24 (24.19.5) to match Electron's bundled Node 24.

## Unreleased — 2026-12-19

- Security: `semver` overrides close GHSA-rfgr-cjwv-66j6 (moderate) in all three majors: 7.7.4/7.8.5 → 7.8.6 (`electron-updater` and `app-builder-lib` pin `~7.7.3`, and `electron-updater` ships in the app), 6.3.1 → 6.3.2, 5.7.2 → 5.7.3. `pnpm audit` reports no known vulnerabilities.
- Dependencies: `electron` 45.7.0 → 45.8.2 (bundled Node 24.24.0), `typescript` 7.0.2 → 7.1.2, `vite` 8.4.2 → 8.4.4, `@base-ui/react` 1.9.0 → 1.10.0, `@playwright/test` 1.66.0 → 1.66.1, `@tanstack/react-virtual` 3.14.34 → 3.15.3, `@types/react` 19.3.3 → 19.3.4, `lucide-react` 1.90.0 → 1.94.0. `@types/node` stays on 24 (24.19.5) to match Electron's bundled Node 24.

## Unreleased — 2026-12-06

- The activity log is no longer saved over when RepoDeck can't read it (a `0600` log left by an old account, or one the drive fails to open or read for a moment). It used to be taken for empty and replaced on the first new entry, losing its history; now it is left as it is, this run's activity stays in memory only, and the log opens with a warning saying so.

## Unreleased — 2026-12-05

- Security: packaging-tool overrides close the `cross-spawn` advisories (critical GHSA-ghv9-86vm-4v8m, high GHSA-m6qr-m48x-3xhh and GHSA-w3gc-668g-rf8f; `cross-spawn@7` 7.0.6 → 7.1.2), `tar@7` 7.5.22 → 7.5.24 (GHSA-ph3c-p786-j4rp), `minimatch` 11.0.8 → 11.0.10 (GHSA-3924-r96c-gp9w), and drop the unused Squirrel.Windows builder (`electron-builder-squirrel-windows`, which pulled `glob` 7.2.3, GHSA-c6wh-w8c3-cv3g); Windows still ships the NSIS installer. `pnpm audit` still lists 20 `tar` 7 advisories (19 high, 1 moderate) fixed only in `tar` 8, which node-gyp's extract pipeline can't use yet; `tar` runs only at build time.
- Dependencies: `electron` 45.5.0 → 45.6.1 (Chromium 156.0.8078.129; bundled Node 24.23.0), `@playwright/test` 1.65.1 → 1.65.2, `@tanstack/react-virtual` 3.14.28 → 3.14.32, `@vitejs/plugin-react` 6.3.0 → 6.3.1, `vite` 8.4.0 → 8.4.1, `lucide-react` 1.83.0 → 1.87.0. `@types/node` stays on 24 (24.19.2) to match Electron's bundled Node 24.

## Unreleased — 2026-11-28

- Dependencies: `electron` 45.4.1 → 45.5.0 (Chromium 156.0.8078.109; bundled Node still 24.22.3), `@codemirror/merge` 6.12.3 → 6.13.0, `@codemirror/view` 6.43.15 → 6.44.2 (lockfile deduped so the language packages share the one copy), `@tanstack/react-virtual` 3.14.26 → 3.14.28, `@types/react` 19.3.0 → 19.3.3, `lucide-react` 1.77.0 → 1.83.0, `vite` 8.3.8 → 8.4.0, `vitest` 5.1.1 → 5.1.2. `@types/node` stays on 24 (24.19.2) to match Electron 45.5.0's bundled Node 24.22.3. `pnpm audit` reports no known vulnerabilities.

## Unreleased — 2026-11-25

- Security: a review of the whole app, written up in [docs/security/2026-11-25-review.md](docs/security/2026-11-25-review.md). What you may notice:
  - **Show New Projects Automatically** asks in a system dialog before a folder's other repositories join the deck.
  - A folder joins the deck only when you pick it (Add Folder, a drop on the window, the command line). The page can no longer add one by itself.
  - The cache and the activity log are readable by your account only. Files from earlier versions are replaced by private ones the first time they are read; a link, pipe or second name for another file found in their place is replaced, never written through.
  - **Open in Files** shows only repositories of the deck and the settings folder. On macOS a folder named like a bundle (`Tool.app`) is revealed in Finder instead of being run.
  - Pull requests and CI runs are shown only for a remote that is on github.com itself. An address that merely contains `github.com` (another server's path, a local folder) no longer counts.
- Security: what the review fixed underneath. Commit hashes and branch names that look like git options are refused, so a crafted request can't make git write a file or orphan a branch. Compare and Discard stay inside the repository, also where git reports a path through a symlink. The core runs only its registered methods and checks the type of every argument, setting and group change. Main answers only the top frame of RepoDeck's own page (any `file:` page used to pass), hands only parsed `http(s)` links to the system, and refuses unknown update actions and all permission requests. The page is served at an address of its own (`repodeck://app`) instead of from a file, so no other file on the disk counts as part of it, and carries a content security policy: its own scripts, styles and images, nothing inline or evaluated, nothing remote.

## Unreleased — 2026-11-21

- Dependencies: `electron` 45.3.2 → 45.4.1 (still Chromium 156.0.8078.100, plus backported Chromium, V8, ANGLE, FFmpeg and PDFium security fixes; bundled Node 24.22.3), `@playwright/test` 1.65.0 → 1.65.1, `vitest` 5.1.0 → 5.1.1, `lucide-react` 1.72.0 → 1.77.0. `@types/node` stays on 24 (24.19.2) to match Electron 45.4.1's bundled Node 24.22.3. `pnpm audit` reports no known vulnerabilities.

## Unreleased — 2026-11-14

- Dependencies: `electron` 45.2.3 → 45.3.2 (Chromium 156.0.8078.100 with upstream security backports; stops trusting eMudhra's revoked RSA intermediates), `vite` 8.3.7 → 8.3.8, `@vitejs/plugin-react` 6.2.1 → 6.3.0, `zustand` 5.0.16 → 5.1.0, `lucide-react` 1.70.0 → 1.72.0; packaging-tool overrides `minimatch` 11.0.3 → 11.0.8, `@electron/asar` 4.3.1 → 4.3.2 and its `glob` 14.0.3 → 14.0.6. `@types/node` stays on 24 to match Electron 45.3.2's bundled Node 24.22.2. `pnpm audit` reports no known vulnerabilities.

## Unreleased — 2026-11-13

- Security: automatic Git inspection disables repository-selected `core.fsmonitor`, watched folders reject and recheck symlinked repositories before background fetch/pull, Git subprocess output is capped at 16 MiB, and `.gitignore` updates use verified reads plus atomic replacement to prevent Windows symlink races.
- Security: CI and releases now run only on fresh GitHub-hosted runners. Unsigned Windows and AppImage packages no longer self-install; all packaged builds open the GitHub release page for manual download until independent signing is configured.

## Unreleased — 2026-11-12

- Security: `vite` 8.3.6 → 8.3.7 (dev-server advisory affecting 8.3.0–8.3.6) and build tooling/CI Node 26.12.1 → 26.13.1 (`.nvmrc`, `engines` `>=26.13.1 <27`, CI and release workflows) for the Node.js 26.x security release. The app itself still runs on Electron's bundled Node.

## Unreleased — 2026-11-07

- Dependencies: `electron` 45.2.1 → 45.2.3, `vite` 8.3.5 → 8.3.6, `@vitejs/plugin-react` 6.1.2 → 6.2.1, `tailwindcss`/`@tailwindcss/vite` 4.3.3 → 4.3.5, `lucide-react` 1.66.0 → 1.70.0, `@tanstack/react-virtual` 3.14.24 → 3.14.26, `vitest` 5.0.5 → 5.1.0, `@playwright/test` 1.64.1 → 1.65.0; lockfile deduped. `@types/node` stays on 24 to match Electron 45.2.3's bundled Node 24.22.2. `pnpm audit` reports no known vulnerabilities.

## Unreleased — 2026-10-31

- Security: closed the one moderate `pnpm audit` finding (`minimatch`, GHSA-g3hv-75wg-m249, a denial of service through glob amplification) with pnpm overrides: `minimatch` 11.0.3, plus `@electron/asar` 4.3.1, `@electron/universal` 3.0.6 and its `glob` 14.0.3 so the packaging tools run on the new minimatch API (a bare minimatch override emptied the universal macOS app.asar merge). It reached the project only through `electron-builder`'s packaging tools, never the shipped app. `pnpm audit` now reports no known vulnerabilities.
- Dependencies: `electron` 45.0.0 → 45.2.1, `electron-builder` 26.15.3 → 26.18.0, `electron-updater` 6.8.9 → 6.8.11, `lucide-react` 1.61.0 → 1.66.0, `@tanstack/react-virtual` 3.14.22 → 3.14.24. `@types/node` stays on 24 to match Electron's bundled Node (types for Node 26 would describe APIs the app doesn't have).

## Unreleased — 2026-10-23

- Dependencies: `electron` 44.9.3 → 45.0.0 (Chromium 156, Node 24.22.0; none of its breaking changes touch RepoDeck: the sandboxed preload uses no `Buffer`/`events`/`timers`/`url`). `vite` 8.3.5, `@codemirror/view` 6.43.15, `@codemirror/merge` 6.12.3, `lucide-react` 1.61.0, `zustand` 5.0.16, `@tanstack/react-virtual` 3.14.22, `@types/node` 24.19.2 (stays on 24 to match Electron's Node). Lockfile deduped so one `@codemirror/view` is installed.

## Unreleased — 2026-10-22

- Security: `electron` 44.8.0 → 44.9.3. 44.9.1 is the first 44.x release that distrusts the compromised eMudhra root `emSign ECC Root CA - G3`; 44.8.0 still trusted it.

## Unreleased — 2026-10-21

- Build tooling and CI pin Node 26.12.1 (`.nvmrc`, `engines` `>=26.12.1 <27`). The app itself runs on Electron's bundled Node.
- Security: "Ignore This File" no longer writes through a `.gitignore` that is a symbolic link (or any non-regular file), and refuses patterns that contain a line break, so a crafted file name can't add extra rules or overwrite a file outside the repository.
- Security: "Open in VS Code" no longer starts `code` through a shell on Windows (a file name containing a quote could inject commands). It launches `Code.exe` directly with an argument list, and refuses files outside the repository, including through symlinks.
- Dependency refresh: `electron` 44.6.0 → 44.8.0, `react`/`react-dom` 19.3.1, `vitest` 5.0.5, `@playwright/test` 1.64.1, `@base-ui/react` 1.9.0, `lucide-react` 1.58.0, `@codemirror/language` 6.13.1 (deduped with an override so one copy is installed), plus patch bumps (no change to the app).
- Majors: `vite` 7 → 8, `@vitejs/plugin-react` 5 → 6, `electron-vite` 5 → 6. `@types/node` stays on 24 to match Electron's bundled Node. One moderate advisory (`sprintf-js` 1.1.3, via `electron-builder`) has no patched release yet.
- CI and release workflows pin every action to a full commit SHA, run read-only except for the release jobs that create, upload and publish, stop after a time limit, and drop the checkout credentials; a newer push cancels the CI run in progress (no change to the app).
- Tests now cover the release scripts, version and notes logic, the message protocol between processes, settings files, Start on Login and the task scheduler (no change to the app).
- Refreshed `RESTORE.md`: where RepoDeck is installed (Harbor, Foundry), the CI runner and the backup paths (no change to the app).

## 2.2.0 — 2026-10-06

- Every change to RepoDeck is now released automatically, and RepoDeck lets you know: a card shows what's new, **Update** downloads it in the background with progress, and it installs the next time you quit (or right away with Restart Now).
- New preference: **Install Updates Automatically** downloads new versions in the background and installs them when you quit, without asking.
- **Check for Updates** in the menu and a **Check Now** button in Preferences, which also shows where the update stands; the sidebar shows an Update badge while one is waiting.
- RepoDeck checks for updates every 15 minutes instead of 30.

## 2.1.0 — 2026-10-06

- RepoDeck now comes as an installer for Linux (AppImage and .deb), macOS (Apple Silicon and Intel) and Windows, published on GitHub Releases.
- Installed copies keep themselves up to date: Windows and the AppImage download new versions in the background and restart into them with one click; the macOS app and the .deb offer the download.
- Motion that tells you what's happening: the refresh button spins until everything has been re-read, new changes and notifications slide in, counts pulse when they change, folders animate open and closed, and charts grow in. Reduced-motion settings are respected.
- Works with the paths, PATH and login items of macOS and Windows, and Home lists running dev servers on macOS too.
- Clearer message when the GitHub CLI isn't signed in.
- The old GTK version has been removed.

## 2.0.0 — 2026-10-06

- RepoDeck is now an Electron app (React and TypeScript), the first step to running on macOS and Windows too. Everything from 1.x is here: Home, project analytics, the Projects deck, Activity, Preferences, background fetch and auto-pull, compare, hunks, branches, stash and ignore.
- Your folders, settings and activity log carry over; `repodeck`, the app-menu entry and Start on Login now open the new app.
- Much lighter while it sits open: near-zero CPU when idle and less memory than the GTK version.
- Works on small screens too (say, over RDP from a phone): the window opens inside the visible desktop, and in narrow windows the sidebar becomes a drawer and cards stack.
- History draws only the rows on screen, so long histories scroll smoothly; Home's running services show the program (node, python3) instead of a thread name.
- The first start after this update builds the app, which takes a few seconds. The GTK version is still available with `REPODECK_LEGACY=1 python3 -m repodeck`.

## 1.1.0 — 2026-10-06

- Side-by-side compare with syntax highlighting, aligned lines and changed words highlighted; a Unified view is one click away.
- Right-click a changed file to ignore it, all files with its extension, or its folder.
- New Activity page: what RepoDeck did automatically and for you, with filters, search and a problems badge.
- New Preferences window (Ctrl+,): fetch interval, auto-pull per folder, update checks, banner motion, compare layout, and clearing the cache or activity log.
- Menus no longer crash under screen readers or automation (works around a GTK 4.14 bug), and sidebar rows have accessible names.

## 1.0.1 — 2026-10-06

- The Home greeting and headline sit on a translucent strip, readable over any sky.

## 1.0.0 — 2026-10-06

- First versioned release: Home dashboard with a time-of-day banner, per-project analytics, the Projects deck of repository panels, background fetch and auto-pull, caching, and lazy-loaded history.
- RepoDeck now tells you when a new version is available and restarts into it with one click.
