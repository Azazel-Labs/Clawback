<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· 日本語&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback は、ディスク容量を何が使っているかを可視化します。ドライブやフォルダーをスキャンし、使用量に比例する長方形でファイルを表示します。長方形はフォルダーの階層に沿って入れ子になります。Windows、macOS、Linux に対応し、デスクトップとターミナルの両方で使えます。

![Clawback](../images/desktop.png)

*デモ データ - 架空のファイルとサイズ*

## 機能

サイズ順のツリーとファイル形式別の内訳を確認できます。ダブルクリックで拡大し、戻るボタンや Escape で戻れます。スキャン中もマップを操作でき、一時停止、再開、変更の自動反映に対応しています。ファイルを開く、プロパティを表示する、ごみ箱へ移す操作ができ、削除機能は無効化できます。10 種類の配色、密度やサイズ計算の設定、31 言語のインターフェースを備えています。

![Clawback](../images/explore.png)

## インストール

最新リリースをダウンロードしてください。Windows では `clawback.exe` を実行し、macOS では `Clawback.app` を Applications にドラッグし、Linux では `clawback` を実行します。続いて **ファイル → フォルダーを開く** を選びます。crates.io からのインストールには Rust 1.95 以降が必要です。このビルドはシステムの中国語・日本語・韓国語フォントを使用し、配布版にはフォントが同梱されています。

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## ターミナル

以下のコマンドで、デスクトップ、対話式ターミナルマップ、テキストレポートをそれぞれ起動します。ターミナルは移動と自動更新に対応しますが、ファイル操作には対応していません。レポートはスクリプトでも使えます。

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## スキャン

Windows の Turbo は、UAC の承認を求める独立した読み取り専用ヘルパーを使い、ローカル NTFS ボリューム全体を高速に読み取ります。通常のスキャンも利用できます。macOS は管理者権限なしでメタデータを一括取得します。ディレクトリスキャナーはスレッド数を自動調整します。読み取れないフォルダーは報告され、シンボリックリンクや Windows のジャンクションはたどりません。

## ブラウザーで使う Docker 版

NAS やホームサーバーでは、Docker イメージがサーバー上で Clawback を動かし、ブラウザーのタブに配信します。見たいフォルダーを `/data` の下にマップしてください。読み書き可能なフォルダーからは削除でき、読み取り専用のフォルダーは閲覧のみで削除されることはありません。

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

`docker compose up -d` を実行して、`https://<server>:3001` を開きます。セットアップガイド（英語）: [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## 貢献

ビルド手順とユーザーガイドは英語です。翻訳は Git で管理され、CI はすべての項目を含むカタログと、現在の英語ソースに照らして確認された README を必須とします。

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
