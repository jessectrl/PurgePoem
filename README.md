![PurgePoem for Windows](https://files.arksercdn.com/nlySBlYeL8cZOQvDkVekr/image_2026-12-23_150959918.png)


# PurgePoem

**A faster, simpler way to explore, search, and clean your Windows storage.**

PurgePoem helps you understand exactly where your disk space goes, whether it's a single large video or thousands of small files buried deep inside folders.

Instantly search files by name, visualize storage usage, review unnecessary caches, and safely manage files—all from one lightweight Windows application.

**Windows 10 / 11** · **x64** · **Free**

---

## Installation

1. Visit [Releases](../../releases) and download `PurgePoemSetup.exe`.
2. Run the installer. PurgePoem installs for the current user and launches automatically.
3. Optionally enable **Settings → Desktop Icon** to create a shortcut.

### System Requirements

| Requirement | Details |
|---|---|
| Operating System | Windows 10 (1903+) / Windows 11 |
| Architecture | x64 |
| Framework | .NET Framework 4.8 (built into supported Windows versions) |
| WebView2 | Recommended for the full interface |
| Internet | Not required for core functionality |

**Note:** If WebView2 is unavailable, PurgePoem falls back to a simplified native interface supporting folder browsing, searching, cache review, and recycling.

The installer is currently unsigned.

---

## Features

### Storage Explorer
- Analyze folders by size, file count, and disk usage percentage.
- Identify large files and hidden storage usage.
- Expand directories and inspect individual files.
- Stop scans at any time and explore partial results.
- View file properties or open locations directly in Explorer.

### Instant File Search
- Quickly find files by name across your storage.
- Search individual drives or select **All drives**.
- Filter results by file type, including images, videos, and PDFs.
- Search literal filenames using quotation marks.

### Smart Cleanup
- Review system, application, and other eligible caches.
- Preview selected files before deleting anything.
- Deselect individual files or categories.
- Confirm deletions before execution.
- Choose between recycling and permanent deletion where supported.

**Safety:** Cleanup preselects eligible cache files, but deletion always requires confirmation. Permanent deletion cannot be undone.

### File Transfers
- Copy selected files and folders to another destination.
- Detect insufficient disk space and filename conflicts.
- Preserve folder structures during transfers.
- Verify transfers by comparing copied bytes.
- Stop transfers without losing completed copies.
- Optionally recycle verified source files when moving from a fixed drive to NTFS.

### Ask Feather
A built-in assistant for quickly exploring your storage using natural language.

Example commands:

- `Find what's taking up the most space`
- `Largest videos`
- `How much space is free?`
- `Find invoices`
- `find "backup"`
- `type:image`
- `type:video`
- `type:pdf`

Storage queries run locally.

For optional general questions, Feather supports installed **Ollama** models. Configure the exact model name under **Settings → Feather** and prefix questions with `ask:`.

Only the question is sent to the local Ollama service. Model responses cannot execute commands or modify files.

---

## What's New in v1.1

### Feather Assistant
Ask natural-language questions about your storage, locate files, and filter results without navigating multiple menus.

### Storage Review
Compare nonempty files using size and SHA-256 hashes to identify duplicates. Review matching application names and publishers, large downloads, archives, and disk images.

Results can be inspected through Explorer or Windows Installed Apps.

**Nothing is automatically selected for deletion.** Different installed application versions may still be necessary.

### Verified Transfers
Transfer files with destination space checks, conflict detection, preserved folder structures, and copied-byte verification.

Completed copies remain when a transfer is stopped. Empty source directories are preserved.

### Automatic Update Checks
PurgePoem checks the public GitHub release feed when the full interface launches.

- Disable automatic checks in Settings.
- Check for updates manually.
- Select **Install & Restart** to download and verify an update.

**Upgrading from v1.0.0:** Download and install v1.1.0 manually once.

> Features introduced in v1.1 require the full WebView2 interface.

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + F` | Search files |
| `Ctrl + B` | Toggle sidebar |
| `F11` | Expand file list |
| `Ctrl + Mouse Wheel` | Zoom file list |
| `Right Click` | File properties and actions |

---

## Uninstallation

1. Open **Windows Settings → Apps → Installed Apps**.
2. Find **PurgePoem**.
3. Select **Uninstall**.

On Windows 10, use **Settings → Apps → Apps & Features**.

Local settings and shared runtimes are retained after uninstallation.

---

## Privacy & Safety

- Core storage analysis and searches run locally.
- File deletion requires user confirmation.
- Storage Review never automatically selects matches for deletion.
- Optional Ollama requests are sent to a locally configured service.
- Feather model responses cannot execute commands or modify files.
- Transfers include verification and conflict checks.

---

<sub>Created by **Jesse G.** · © 2026–2027 PurgePoem · Third-party notices</sub>
