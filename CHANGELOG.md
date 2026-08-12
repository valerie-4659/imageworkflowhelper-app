# Changelog

All notable changes to **Image Workflow Helper** are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.5.1] - 2026-03-26

### Fixed
- **Sharp module crash on Windows** — the Windows-specific native binaries
  (`@img/sharp-win32-x64`, `@img/sharp-libvips-win32-x64`) are now included in
  the Windows build. Previously only the macOS binary was bundled, causing an
  immediate crash on startup (`Could not load the "sharp" module using the
  win32-x64 runtime`).
- **Sharp module crash on Linux** — same fix for Linux x64
  (`@img/sharp-linux-x64`, `@img/sharp-libvips-linux-x64`).
- **`libvips` shared library not found on Linux / Windows** — native `.so` /
  `.dll` files inside `node_modules/sharp` and `node_modules/@img` are now
  unpacked from the ASAR archive (`asarUnpack` in `electron-builder.yml`) so
  the dynamic linker can find them at runtime.

### Technical
- `dist:linux` / `dist:win` / `dist:mac` / `dist:all` npm scripts added to
  `package.json`; each installs the correct platform-specific sharp binary
  before running electron-builder so cross-platform builds from macOS work
  reliably.
- `asarUnpack` entries added for `**/node_modules/sharp/**/*` and
  `**/node_modules/@img/**/*`.

---

## [0.5.0] - 2026-03-01

### Added
- **Final Images page** — gallery of all finalized projects in a sortable table.
  Columns: checkbox, thumbnail (click → detail), name, start date, finalized date,
  Download, ZIP, Delete.
- **Multi-select on Final Images** — check multiple rows; bulk-action bar appears
  with "Download as ZIP" (all selected projects in one archive with sub-folders)
  and "Delete selected" with confirmation dialog.
- **Per-project ZIP export** — download the entire `final/<name>/` folder as a ZIP
  directly from the Final Images table or from the ticket detail view.
- **Data Backup** section in Settings:
  - **Export Backup** — packs the entire workspace (`backlog/`, `progress/`,
    `final/`, `appdata/` including the SQLite database and thumbnails) into a
    single ZIP file of your choice.
  - **Import Backup** — picks a backup ZIP, extracts it to a folder of your choice
    and immediately switches the active workspace to the restored data.
- **Version Inspector** in ticket detail — full-screen image preview with
  left/right navigation and side-by-side compare mode.
- **Drag & drop** version upload directly onto the ticket detail page (PROGRESS
  status only).
- **Light / dark mode** toggle in the sidebar footer; preference persisted in
  `localStorage`; FOUC-prevention script applied before React renders.
- **Sidebar** redesigned: wider (`w-52`), app name + subtitle, icon + label nav,
  version number in footer links to About page.
- **Consistent page headers** across Board, Settings, User Guide, Final Images —
  centered title, absolute-right actions.
- **Board header** shows live ticket counts (Backlog · In Progress · Done) as
  coloured dots on the left.
- **Changelog** rendered inline on the About page (no modal).

### Fixed
- **Metadata not written to final images** — the Finalize Wizard now always sends
  the current parameters text to the backend, even when the user leaves it
  unchanged. Previously `undefined` was sent, causing the backend to read from the
  version file (often an AI-processed output with no `parameters` chunk), so
  CivitAI and SD Prompt Reader found no metadata in the final PNG/JPEG.
- **JPEG garbage metadata** — `writeJpegMetadata` now returns early when `meta`
  is empty instead of writing `'{}'` as the EXIF UserComment.
- **Download dialog not appearing** — `dialog.showSaveDialog` is now attached to
  the calling `BrowserWindow` so it appears as a sheet in front of the app on
  macOS instead of opening behind it.
- **Delete button** styled destructive (red background, white text).

### Technical
- `archiver` (transitive dep) used for all ZIP export operations.
- `extract-zip` (transitive dep) used for backup restore / extraction.
- `scripts/make-icons.js` — generates `resources/icon.icns` (macOS via `iconutil`),
  `resources/icon.ico` (Windows, PNG-in-ICO), `resources/icon.png` (Linux 512×512)
  from the single `appicon.png` source using `sharp`.
- electron-builder configured for Mac Universal, Windows x64 (NSIS + ZIP),
  Linux x64/arm64 (AppImage + deb).

---

## [0.1.0] - 2026-02-28

### Added
- **Kanban board** with three columns: Backlog, In Progress, Done.
  Drag-and-drop cards between columns to transition job status.
- **Job import** — drag PNG/JPEG files onto the board or use the "Import images" button.
- **Version tracking** — upload multiple AI-generated iterations (v1, v2, v3 …) per job.
- **Finalize Wizard** — 4-step wizard to pick a version, optionally clean up alternatives,
  review / edit generation metadata, and write the final output to `final/<name>/`.
- **Metadata engine** — reads & writes AI generation parameters (prompt, steps, seed, …)
  from PNG `tEXt` / `iTXt` chunks and JPEG EXIF UserComment. CivitAI-compatible output.
- **Auto-updates** via `electron-updater` — optional startup check with download progress
  and one-click install.
- **What's New modal** — shown once after each update to highlight changes.
- **Embedded User Guide** with in-page search.
- **About page** with author card and CivitAI link.
- **Settings page** — workspace picker, repair structure, auto-update toggle.
- **Integrity scan** — detects missing files for active jobs on demand.
- **Soft delete** — deleted job files are moved to `trash/` instead of being permanently
  removed, so you can recover them manually if needed.
- **File logging** — structured log written to `appdata/logs/app-YYYY-MM-DD.log` inside
  the workspace folder.
- SQLite database (better-sqlite3) for all job & version metadata — fully local.
- Thumbnail generation (sharp) stored in `appdata/thumbs/`.
- Priority badges: LOW / NORMAL / HIGH / URGENT.
- Workspace auto-structure: `backlog/`, `progress/`, `final/`, `trash/`, `appdata/`.

### Technical
- Electron 34 + electron-vite + React 19 + TypeScript (strict)
- Tailwind CSS v4 + shadcn/ui components
- Zustand state management + Zod validation
- Metadata engine ported from [metadatahelper](https://github.com/saschafuchs/metadatahelper)
- 136 integration tests (Vitest)

