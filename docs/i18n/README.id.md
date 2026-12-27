<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· Bahasa&nbsp;Indonesia&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback menunjukkan apa yang menghabiskan ruang disk Anda. Aplikasi ini memindai drive atau folder dan menampilkan file sebagai persegi panjang sesuai ruang yang dipakai, di dalam foldernya. Tersedia untuk Windows, macOS, dan Linux, dengan aplikasi desktop dan mode terminal.

![Clawback](../images/desktop.png)

*Data demo - file dan ukuran fiktif*

## Fitur

Jelajahi pohon yang diurutkan berdasarkan ukuran dan rincian jenis file. Klik dua kali untuk memperbesar, lalu gunakan Kembali atau Escape untuk kembali. Peta dapat digunakan selama pemindaian, dengan jeda, lanjutkan, dan pembaruan langsung. Buka file, lihat properti, atau pindahkan ke tempat sampah; penghapusan dapat dinonaktifkan. Sepuluh palet warna, kepadatan dan perhitungan ukuran yang dapat diatur, serta antarmuka dalam 31 bahasa.

![Clawback](../images/explore.png)

## Instalasi

Unduh rilis terbaru. Di Windows jalankan `clawback.exe`, di macOS seret `Clawback.app` ke Applications, dan di Linux jalankan `clawback`. Pilih **File → Buka folder**. Instalasi dari crates.io memerlukan Rust 1.95 atau lebih baru dan memakai font Tionghoa, Jepang, dan Korea dari sistem; rilis unduhan menyertakan font tersebut.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminal

Perintah berikut membuka aplikasi desktop, peta terminal interaktif, dan laporan teks. Terminal mendukung navigasi dan pembaruan langsung, tetapi tidak mendukung tindakan pada file. Laporan juga dapat digunakan dalam skrip.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Pemindaian

Di Windows, Turbo membaca seluruh volume NTFS lokal dengan lebih cepat melalui proses pembantu terpisah yang hanya membaca dan meminta persetujuan UAC. Pemindaian biasa tetap tersedia. macOS membaca metadata secara berkelompok tanpa hak administrator. Pemindai direktori menyesuaikan jumlah utas secara otomatis. Folder yang tidak dapat dibaca dilaporkan; tautan simbolis dan junction Windows tidak diikuti.

## Docker di browser

Untuk NAS atau server rumah, image Docker menjalankan Clawback di server dan mengalirkannya ke tab browser. Petakan folder yang ingin dilihat di bawah `/data`. Anda dapat menghapus dari folder baca/tulis; folder hanya-baca dapat dijelajahi, tetapi tidak ada yang pernah dihapus darinya.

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

Jalankan `docker compose up -d`, lalu buka `https://<server>:3001`. Panduan penyiapan (bahasa Inggris): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Kontribusi

Petunjuk kompilasi dan panduan pengguna tersedia dalam bahasa Inggris. Terjemahan dikelola di Git; CI mewajibkan katalog lengkap dan README yang ditinjau berdasarkan sumber bahasa Inggris terbaru.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
