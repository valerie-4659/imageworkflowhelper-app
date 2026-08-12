<p align="center">
  <img src="assets/banner.jpg" alt="" width="100%">
</p>

<h1 align="center">Image Workflow Helper</h1>

<p align="center">
  <b>Track AI image jobs from backlog to finished file.</b><br>
  A local Kanban board for generation work, with versions, metadata and thumbnails kept along the way.
</p>

<p align="center">
  <img alt="macOS, Windows, Linux" src="https://img.shields.io/badge/macOS%20·%20Windows%20·%20Linux-2b2b3d?style=for-the-badge">
  <img alt="Price: free" src="https://img.shields.io/badge/price-free-7C3AED?style=for-the-badge">
</p>

<p align="center">
  <a href="https://github.com/valerie-4659/imageworkflowhelper-app/wiki">Wiki</a> ·
  <a href="https://github.com/valerie-4659/imageworkflowhelper-app/issues">Report a problem</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

---

## The problem

Generating the image is the short part. What takes the time is everything around it: which of the eleven versions was the good one, which prompt produced it, what still needs an upscale, and where the finished file went.

That usually lives in folder names and memory. This puts it on a board.

## What it does

**A Kanban board** with Backlog, In Progress and Done. Drag a card to move the job; the status transitions are real, not decoration.

**Versions per job.** Upload iteration after iteration — v1, v2, v3 — and keep them side by side instead of overwriting.

**A finalize wizard.** Pick the version that won, optionally clean up the alternatives, review and edit the generation metadata, and write the result into `final/` under a clean name. The original is kept beside it.

**Metadata that survives.** Prompt, steps, seed and the rest are read from and written to PNG text chunks and JPEG EXIF, in the form CivitAI expects.

**A workspace on disk** that stays legible: `backlog/`, `progress/`, `final/`, `trash/`, `appdata/`. Deleting a job moves its files to `trash/` rather than removing them.

**An integrity scan** for when the database and the folder disagree, because eventually they will.

Priorities, thumbnails, an embedded searchable guide, and a log file you can actually read.

## Downloads

[**→ Get the latest release**](https://github.com/valerie-4659/imageworkflowhelper-app/releases/latest)

| System | File | First launch |
|---|---|---|
| **macOS, Apple Silicon** | `…-mac-arm64.dmg` | Right-click the app → **Open** → confirm. Once is enough. |
| **macOS, Intel** | `…-mac-x64.dmg` | The same. Take the x64 file — the arm64 one will not start. |
| **Windows** | `…-win.zip` | Unpack it and run the app inside. SmartScreen: **More info** → **Run anyway**. |
| **Linux** | `…-x64.AppImage` or `…-arm64.AppImage` | `chmod +x` it, then run it. |

There is no Windows installer yet — the Windows build is a ZIP you unpack yourself.

The builds are not code-signed, so your system cannot tell who published the file and says so. The warning is about a missing certificate, not about the file. There is no auto-updater: new versions are picked up from this page.

## Privacy

Everything is local: a SQLite database and your workspace folder, both on your machine. No account, no sync, no telemetry. Your images are never uploaded.

## Something broken?

[Open an issue](https://github.com/valerie-4659/imageworkflowhelper-app/issues/new) with your platform, the version, and what you did just before it went wrong. If it concerns a specific job, the log under `appdata/logs/` in your workspace is the useful attachment.

## About this repository

This is where the releases, the wiki and the issue tracker live. The source is not public.

---

<p align="center"><sub>Built by Valerie</sub></p>
