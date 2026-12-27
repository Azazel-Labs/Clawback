<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· 繁體中文

</div>

Clawback 幫你了解磁碟空間被什麼占用。它掃描磁碟機或資料夾，將檔案顯示為面積與占用空間成比例的矩形，並依資料夾階層巢狀排列。支援 Windows、macOS 和 Linux，提供桌面應用程式與終端機模式。

![Clawback](../images/desktop.png)

*螢幕擷取畫面使用內建的示範磁碟機；檔案名稱與大小皆為虛構。*

## 功能

瀏覽依大小排序的目錄樹與檔案類型統計。按兩下可放大，使用返回按鈕或 Escape 可返回。掃描期間也能操作地圖，支援暫停、繼續與即時更新。可以開啟檔案、檢視內容或移至資源回收筒，也可停用刪除功能。提供十種配色，可調整密度與大小計算方式，介面支援 31 種語言。

![Clawback](../images/explore.png)

## 安裝

下載最新版本。在 Windows 上執行 `clawback.exe`，在 macOS 上將 `Clawback.app` 拖到 Applications，在 Linux 上執行 `clawback`。接著選擇 **檔案 → 開啟資料夾**。從 crates.io 安裝需要 Rust 1.95 或更新版本，並使用系統的中文、日文與韓文字型；下載的發行版自帶這些字型。

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## 終端機

以下指令分別啟動桌面應用程式、互動式終端機地圖與文字報告。終端機支援瀏覽與即時更新，但不提供檔案操作。報告也可用於指令碼。

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## 掃描

在 Windows 上，Turbo 透過獨立的唯讀輔助程序更快地讀取整個本機 NTFS 磁碟區，並要求 UAC 授權。一般掃描仍可使用。macOS 不需管理員權限即可批次讀取中繼資料。目錄掃描器會自動調整執行緒數量。無法讀取的資料夾會列出；不會跟隨符號連結或 Windows 目錄接合點。

## 在瀏覽器中使用 Docker 版

在 NAS 或家用伺服器上，Docker 映像會在伺服器上執行 Clawback，並將其串流到瀏覽器分頁。把要查看的資料夾對應到 `/data` 下。讀寫對應的資料夾可以刪除內容；唯讀對應的資料夾可以瀏覽，但絕不會從中刪除任何內容。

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

執行 `docker compose up -d`，然後開啟 `https://<server>:3001`。設定指南（英文）：[docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## 參與貢獻

建置說明與使用指南為英文。翻譯在 Git 中維護；CI 要求完整的翻譯目錄，以及根據目前英文來源審核過的 README。

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
