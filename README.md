<h1 align="center">Everything 1 5 - Instant NTFS Filename Search on Windows 10/11</h1>

<p align="center"><i>Everything 1 5 indexes NTFS volumes and returns filename matches across local and network drives without waiting on a full disk walk. This page covers requirements, configuration paths, CLI flags, keyboard shortcuts, and fixes for admins and power users deploying it on Windows 10/11.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-3178c6?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Everything 1 5 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://walkerel1f.github.io/everything-1-5/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#index-backend-comparison">Index Backend Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Everything 1 5 is a filename search utility for Windows that reads the NTFS Master File Table directly, so result lists populate as you type instead of after a full directory scan.

### What It Does

Builds and maintains an in-memory index of file and folder names for each selected NTFS volume, then matches query text against that index. Full-path searching, regex, and content search are available as separate opt-in modes.

### Who It Is For

Admins, developers, and power users who need to locate files by name across many drives or mapped network shares faster than Explorer search allows. Also used for bulk file operations driven by exported result lists.

### What Ships in the Build

The installer, a portable ZIP, the `Everything.exe` main binary, the `es.exe` command-line search tool, and the optional Everything Service used for indexing without elevation.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (1809+) | Windows 11 23H2 or later |
| CPU | x64 dual-core 1.6 GHz | x64 quad-core 2.5 GHz+ |
| RAM | 512 MB | 2 GB+ (index size scales with file count) |
| Display | 1024x768, 100% scaling | 1920x1080, per-monitor DPI aware |
| Storage | 30 MB for install | 30 MB plus index space on system volume |
| Filesystem | NTFS for full MFT indexing | NTFS on all indexed volumes; FAT/exFAT/network use folder indexing |

## Key Features

* **MFT Indexing** , reads the NTFS Master File Table to enumerate names without traversing directories.
* **Live Result Updates** , refreshes the result list on every keystroke against the in-memory index.
* **Multi-Volume and Network Search** , indexes local NTFS volumes plus mapped drives and UNC paths via folder indexing.
* **Search Syntax** , supports wildcards, boolean operators, regex, and case/whole-word modifiers in the search box.
* **Result Export** , writes the current result set to TXT, CSV, or EFU for downstream scripting.
* **Everything Service** , runs the indexer under a service account so standard users can search without UAC prompts.
* **HTTP and FTP Server** , exposes the index over a local or LAN HTTP endpoint for browser-based queries.
* **Bookmarks and Filters** , saves named queries and reusable filter macros for one-click recall.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\Everything` | Per-user settings, filters, bookmarks, and search history |
| `%LOCALAPPDATA%\Everything` | Per-user cache and temporary index fragments |
| `%PROGRAMDATA%\Everything` | Machine-wide settings when installed for all users |
| `%APPDATA%\Everything\Everything.ini` | Main configuration file (portable mode keeps it beside the exe) |
| `%PROGRAMDATA%\Everything\Run History.csv` | Search history when run-as-service logging is enabled |
| `%APPDATA%\Everything\Filters.csv` | User-defined filter definitions |

| Setting | Default | Notes |
|---|---|---|
| Run as administrator | Off | Required for indexing without the service; use the service instead |
| Everything Service | Installed | Lets standard users search without elevation |
| Index network drives | Off | Enable per drive under Tools > Options > Folders |
| Update channel | Stable | Switch to beta under Options > General |
| ETW / debug log level | Info | Raise only while diagnosing indexing issues |
| Hotkey (global search window) | `Win+Shift+F` (unbound by default) | Assign under Options > Keyboard |
| Start with Windows | Off | Toggle at Options > General > Start with system |

## Index Backend Comparison

| Backend | Index source | Typical first-index time (1M files) | Memory per 1M files | When to pick |
|---|---|---|---|---|
| NTFS MFT | Master File Table | 2 to 5 s | ~80 to 120 MB | Local fixed NTFS drives, fastest path |
| Folder indexing | Directory enumeration | 30 to 90 s | ~100 to 150 MB | FAT/exFAT volumes and network shares |
| Network folder (UNC) | Remote enumeration | 60 to 300 s | ~100 to 200 MB | Mapped drives where MFT is unavailable |
| ReFS / non-NTFS | Directory enumeration | 20 to 60 s | ~100 to 150 MB | ReFS data volumes, no MFT access |
| HTTP server view | Live index passthrough | n/a | n/a | Browser access to the existing in-memory index |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Focus search box | `Ctrl+F` |
| New search window | `Ctrl+N` |
| Open selected result | `Enter` |
| Open containing folder | `Ctrl+Enter` |
| Copy full path of selection | `Ctrl+Shift+C` |
| Copy filename only | `Ctrl+C` |
| Toggle match case | `Ctrl+I` |
| Toggle match whole word | `Ctrl+U` |
| Toggle regex mode | `Ctrl+R` |
| Refresh index | `F5` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `-search` | query string | Runs a search on launch and populates the result list |
| `-path` | directory | Restricts results to a specific path |
| `-regex` | none | Enables regex matching for the supplied query |
| `-case` | none | Forces case-sensitive matching |
| `-export-txt` | file path | Writes results to a TXT file (also `-export-csv`, `-export-efu`) |
| `-close` | none | Closes an existing Everything window before opening a new one |
| `-instance` | name | Targets a named instance for multi-profile setups |
| `-service` | install / uninstall / start / stop | Manages the Everything Service from an elevated prompt |

```
Everything.exe -search "invoice 2024" -path "D:\Archive" -export-csv "C:\temp\results.csv"
```

| Exit Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Invalid argument or unknown flag |
| 2 | Specified instance not found |
| 3 | Export path not writable |
| 4 | Service operation failed (privilege required) |

## Troubleshooting

### Index Stops Updating After a Volume Mount

Results no longer reflect new files on a drive added after startup.

1. Open Tools > Options > NTFS and confirm the volume is listed with its journal enabled.
2. Click Force Rebuild on the affected volume.
3. If the volume uses BitLocker, unlock it before the service starts.
4. Check Event Viewer under Applications for NTFS journal read errors.
5. Restart the Everything Service from an elevated prompt.

### Mapped Network Drive Yields No Results

UNC-backed drives return zero matches while local drives work.

1. Verify the drive is added under Tools > Options > Folders, not NTFS.
2. Confirm the mapping exists in the service account's context, not just the interactive session.
3. Switch the folder entry from drive letter to full UNC path.
4. Increase the rescan interval if the share changes frequently.
5. Test with `es.exe` against the same path to isolate GUI issues.

### Search Window Loses Focus or Hotkey Does Nothing

The global hotkey fails to summon the search window.

1. Open Tools > Options > Keyboard and re-record the hotkey.
2. Check for a conflicting binding in another background app.
3. Run Everything as administrator only if the hotkey must fire over elevated windows.
4. Confirm the service is running, otherwise the hotkey may be session-scoped.
5. Rebind to a modifier combo not claimed by Windows itself.

### High Memory Use With Large Indexes

RAM climbs above expectations on volumes with tens of millions of files.

1. Disable indexing of unnecessary volumes under Options > NTFS.
2. Turn off folder indexing on network shares that change rarely.
3. Reduce the history and result cache under Options > History.
4. Consider 64-bit build; 32-bit caps index size.
5. Restart to release fragmented index memory after a rebuild.

## FAQ

### Can Everything 1 5 index a volume that is not NTFS?

Yes. Non-NTFS volumes, including FAT32, exFAT, and ReFS, fall back to folder indexing, which enumerates directories instead of reading the MFT. It is slower on first scan but results are still kept in memory afterward.

### Does the Everything Service need administrator rights to install?

The service install itself requires an elevated prompt, but once running it indexes on behalf of all users. This is why a standard user can search every drive without triggering UAC on each launch.

### Can everything 1 5 search file contents, not just names?

Content search is a separate opt-in mode and requires the appropriate index to be built. Name-only queries remain the default and are the fastest path; content matching trades speed for broader coverage.

## Notes

Everything is a product of voidtools. Windows, NTFS, and ReFS are trademarks of Microsoft Corporation. Version numbering and bundled binaries follow the upstream voidtools release cadence.