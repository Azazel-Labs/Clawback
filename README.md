<div align="center">

# <img src="assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](#install)

<!-- languages:start -->
English&nbsp;· [Afrikaans](docs/i18n/README.af.md)&nbsp;· [Català](docs/i18n/README.ca.md)&nbsp;· [Čeština](docs/i18n/README.cs.md)&nbsp;· [Dansk](docs/i18n/README.da.md)&nbsp;· [Deutsch](docs/i18n/README.de.md)&nbsp;· [Ελληνικά](docs/i18n/README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](docs/i18n/README.es-419.md)&nbsp;· [Español&nbsp;(España)](docs/i18n/README.es-ES.md)&nbsp;· [Suomi](docs/i18n/README.fi.md)&nbsp;· [Français](docs/i18n/README.fr.md)&nbsp;· [Magyar](docs/i18n/README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](docs/i18n/README.id.md)&nbsp;· [Italiano](docs/i18n/README.it.md)&nbsp;· [日本語](docs/i18n/README.ja.md)&nbsp;· [한국어](docs/i18n/README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](docs/i18n/README.nb.md)&nbsp;· [Nederlands](docs/i18n/README.nl.md)&nbsp;· [Polski](docs/i18n/README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](docs/i18n/README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](docs/i18n/README.pt-PT.md)&nbsp;· [Română](docs/i18n/README.ro.md)&nbsp;· [Русский](docs/i18n/README.ru.md)&nbsp;· [Српски](docs/i18n/README.sr-Cyrl.md)&nbsp;· [Svenska](docs/i18n/README.sv.md)&nbsp;· [ไทย](docs/i18n/README.th.md)&nbsp;· [Türkçe](docs/i18n/README.tr.md)&nbsp;· [Українська](docs/i18n/README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](docs/i18n/README.vi.md)&nbsp;· [简体中文](docs/i18n/README.zh-Hans.md)&nbsp;· [繁體中文](docs/i18n/README.zh-Hant.md)
<!-- languages:end -->

</div>

Clawback shows where your disk space went. It scans a drive or folder and draws it as a treemap, where each file is a box sized by how much space it uses, nested inside boxes for its folders. It runs on Windows, macOS, and Linux, with a desktop app and a terminal mode.

[Releases](https://github.com/Azazel-Labs/Clawback/releases) · [User guide](docs/usage.md) · [Building](docs/development.md) · [License (MIT-0)](LICENSE)

**Get it:** download the [latest release](https://github.com/Azazel-Labs/Clawback/releases/latest) for Windows, macOS, or Linux, or install it from [crates.io](https://crates.io/crates/clawback) with Rust 1.95 or newer:

```sh
cargo install clawback
```

The crates.io build uses your system's Chinese, Japanese, and Korean fonts, while the release downloads include their own.

![Clawback desktop window showing a directory tree, a file-type breakdown, and a treemap of a demo drive](docs/images/desktop.png)

*Screenshots use a built-in demo drive; the file names and sizes are made up.*

## Features

- Treemap of a drive or folder, with a size-sorted directory tree and a breakdown by file extension for the selected folder.
- Double-click a folder to zoom into it. Back, Escape, and the mouse Back button return to previous views.
- The map is usable while the scan is running, and scans can be paused and resumed.
- After a scan finishes, Clawback watches for filesystem changes and updates the map, so deleted or moved files disappear without a rescan.
- Open files, view properties, or move items to the Recycle Bin / Trash from the right-click menu. Deletion can be turned off in Settings.
- Ten color palettes, an option to mute them, and settings for map density, tooltips, and how sizes are counted.
- Interface translated into 31 languages.

![Zoomed into the Projects folder of the demo drive](docs/images/explore.png)

## Install

Download a build from [Releases](https://github.com/Azazel-Labs/Clawback/releases).

- **Windows:** run `clawback.exe`.
- **macOS:** drag `Clawback.app` into Applications.
- **Linux:** run `clawback`. See the user guide for [adding a desktop launcher](docs/usage.md#native-application-icons).

Then choose **File → Open folder** and pick a drive or folder.

To build from source, see [docs/development.md](docs/development.md).

## Terminal mode

```sh
clawback                       # desktop app
clawback --tui .               # interactive treemap in the terminal
clawback --report --top 10 .   # print a text summary, 10 entries per section
```

The terminal interface supports browsing, zooming, and live updates, but not file actions. `--report` works in scripts and with redirected output. See the [command-line reference](docs/usage.md#command-line) for all options.

![Terminal mode showing the demo drive](docs/images/terminal.png)

## How scanning works

- **Windows:** scanning a whole NTFS volume as administrator reads the Master File Table directly, which is much faster than walking directories. Other scans walk the directory tree and estimate disk usage from file sizes rounded up to the cluster size.
- **macOS:** directory metadata is read in batches with `getattrlistbulk`, falling back to ordinary directory reads on filesystems that don't support it. No administrator access is needed.
- **All platforms:** the directory scanner adjusts how many threads it uses based on measured throughput and latency.

Clawback only counts what your account can read and lists the folders it couldn't. It doesn't follow symlinks or Windows junctions. Permissions and size accounting are covered in the [user guide](docs/usage.md).

## Run it in a browser with Docker

For a NAS or home server, the Docker image runs Clawback on the server and streams it to a browser tab. Map the folders you want to look at under `/data`. You can delete from folders mapped read/write; folders mapped read-only can be browsed but never deleted from.

```yaml
services:
  clawback:
    image: ghcr.io/azazel-labs/clawback:latest
    shm_size: 1gb
    ports:
      - 3001:3001
    environment:
      - PASSWORD=change-me
    volumes:
      - ./config:/config
      - /srv/media:/data/media
      - /mnt/backups:/data/backups:ro
    restart: unless-stopped
```

Run `docker compose up -d`, then open `https://<server>:3001`. [Running Clawback in Docker](docs/docker.md) covers TSDProxy, GPU acceleration, and the other options.

![Clawback running in a browser tab, showing the demo drive's treemap](docs/images/browser.png)

## Contributing

Build instructions and project layout are in [docs/development.md](docs/development.md).
Translations are [maintained in Git](docs/translations.md); CI requires complete
catalogs and localized READMEs reviewed against the current English sources.
Maintainers can find the release process in [docs/releases.md](docs/releases.md).

## License

Copyright © 2026 Azazel Labs LLC. Released under [MIT-0](LICENSE).
