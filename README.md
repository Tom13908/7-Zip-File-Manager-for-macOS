**English** | [简体中文](README.zh-CN.md)

<div align="center">

<img src="images/icon.png" width="112" alt="7-Zip File Manager icon">

# 7-Zip File Manager

**A minimal native front end for the official 7-Zip engine, in the File Manager layout you already know.**
Browse, extract, create and edit archives in a small AppKit app — two panels, the same toolbar and the same function keys as the Windows original.

![macOS 13.0+](https://img.shields.io/badge/macOS-13.0%2B-black?logo=apple)
![Swift + AppKit](https://img.shields.io/badge/Swift-AppKit-F05138?logo=swift&logoColor=white)
![7-Zip 26.03](https://img.shields.io/badge/7--Zip-26.03-blue)
![Universal](https://img.shields.io/badge/Apple%20Silicon%20%2B%20Intel-universal-lightgrey)
![License: LGPL-2.1](https://img.shields.io/badge/license-LGPL--2.1-green)

<br>

<img src="images/main.png" width="820" alt="7-Zip File Manager browsing a project folder">

</div>

---

## Why this app

- **The real 7-Zip engine.** The official 26.03 `7zz` is built into the app. Every format the engine reads — 7z, zip, rar, tar, gz, bz2, xz, zst, iso, dmg, cab, wim, deb, rpm, and more — runs through it.
- **The layout you already know.** Toolbar, address bar, two panels (`F9`) and the `F2`–`F9` function keys match the official 7-Zip File Manager. There is no new interaction model to learn.
- **Minimal by design.** Swift + AppKit, no SwiftUI and no third-party dependencies. One DMG, one app bundle; the engine is inside it, so there is nothing else to install.
- **Smart Extract.** A macOS-only command that reads the archive's top-level layout and decides whether to wrap the contents in an "archive name" folder or unpack them in place.
- **A good macOS citizen.** Five Finder services, dragging files in and out, and archive types registered as an alternate handler — your current default app stays the default.

## Features

**Browse**

- Files and archives in one list: enter a folder or an archive, sort by column, inspect properties, rename, delete, create folders and files, select by mask.
- Dual-panel mode (`F9`); copy or move between the two panels.
- Nested archives such as `.tar.gz` open as a single tree. Archive columns cover size, packed size, CRC, method and encryption.
- Test whole archives; compute CRC32/64, SHA-1/256/512, SHA3-256, BLAKE2sp and other checksums; compare files; split and combine.

**Extract and create**

- Extract Here, Extract To… and Smart Extract, plus extracting single entries while browsing an archive.
- Create 7z, zip, tar, xz, gzip, bzip2, wim and checksum files, with compression level, method, dictionary and word size, solid blocks, threads, volume size, AES-256 and filename encryption.
- Overwrite prompts (Overwrite / Skip / Rename) work the same across all three extract commands.

**macOS integration**

- Five Finder services: Smart Extract, Extract Here, Extract To…, Add to Archive…, Test Archive.
- Drag files or folders onto the window to archive them, hold `⌘` to copy them in instead, drop onto an archive panel to append.
- UI and Finder services in 11 languages, following the system language.

## Screenshots

| Dual panel | Inside an archive |
| ---------- | ----------------- |
| ![Dual panel](images/two-panel.png) | ![Inside an archive](images/archive.png) |

![Add to archive dialog](images/add-archive.png)

## Install

1. Download the latest DMG from [Releases](https://github.com/Tom13908/7-Zip-File-Manager-for-macOS/releases) and open it.
2. Drag **7-Zip File Manager** into **Applications**.
3. Open the app once. The first launch is blocked by Gatekeeper because the app is not notarized: on macOS 15 or later open **System Settings → Privacy & Security** and click **Open Anyway**; on macOS 13 and 14 right-click the app and choose **Open**. The same launch asks once whether to become the default app for archives.
4. Enable the five Finder services under **System Settings → Keyboard → Keyboard Shortcuts → Services → Files and Folders**. They then appear when you right-click an archive or a file.

The engine ships inside the app (`Contents/Resources/7zz`). No separate 7-Zip install is needed.

## Documentation

- [User guide](docs/USAGE.md) — Finder services, Smart Extract rules, overwrite behaviour, startup location, hidden items, keyboard shortcuts, uninstall.
- [DEVELOPING.md](DEVELOPING.md) (Chinese) — source layout, build and test scripts, automation flags.

## Build from source

There are no third-party dependencies. Building needs the Xcode Command Line Tools, plus Python 3 for the packaging scripts.

```sh
git clone https://github.com/Tom13908/7-Zip-File-Manager-for-macOS.git
cd 7-Zip-File-Manager-for-macOS
scripts/fetch-source.sh     # downloads and verifies the 7-Zip 26.03 sources
scripts/build-engine.sh     # builds 7zz for arm64 and x86_64
scripts/build-app.sh        # builds build/7-Zip File Manager.app
scripts/build-dmg.sh        # optional: packages a DMG
```

## License

GNU LGPL 2.1 or later, with the unRAR restriction — the same licence as 7-Zip itself. The full text is in [LICENSE](LICENSE); 7-Zip is © Igor Pavlov.

The UI icons, English source strings and translations come from the official 7-Zip, and the engine is built unmodified from the official 26.03 sources. The app code, its translations and build scripts were produced with DeepSeek-V4.1-Flash.
