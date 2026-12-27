<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· Română&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback arată ce ocupă spațiul de pe disc. Scanează o unitate sau un dosar și afișează fișierele ca dreptunghiuri proporționale cu spațiul folosit, în interiorul dosarelor lor. Funcționează pe Windows, macOS și Linux, cu aplicație grafică și mod terminal.

![Clawback](../images/desktop.png)

*Capturile de ecran folosesc o unitate demonstrativă integrată; numele și dimensiunile fișierelor sunt fictive.*

## Funcții

Explorează arborele sortat după dimensiune și distribuția pe tipuri de fișiere. Dublu clic mărește, iar Înapoi sau Escape revine. Harta funcționează în timpul scanării, cu pauză, reluare și actualizări în timp real. Deschide fișiere, vezi proprietăți sau mută-le în coș; ștergerea poate fi dezactivată. Zece palete, densitate și calcul al dimensiunilor configurabile, interfață în 31 de limbi.

![Clawback](../images/explore.png)

## Instalare

Descarcă cea mai recentă versiune. Pe Windows rulează `clawback.exe`, pe macOS trage `Clawback.app` în Applications, iar pe Linux rulează `clawback`. Alege **Fișier → Deschide un dosar**. Instalarea din crates.io necesită Rust 1.95 sau mai nou și folosește fonturile chinezești, japoneze și coreene ale sistemului; versiunile descărcabile le includ.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminal

Comenzile de mai jos deschid aplicația grafică, harta interactivă din terminal și un raport text. Terminalul permite navigarea și actualizările în timp real, dar nu și operațiile asupra fișierelor. Rapoartele funcționează și în scripturi.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Scanare

Pe Windows, Turbo citește mai rapid un întreg volum NTFS local printr-un proces auxiliar separat, doar pentru citire, care cere aprobarea UAC. Scanarea normală rămâne disponibilă. macOS citește metadatele în loturi fără drepturi de administrator. Scanerul de directoare ajustează automat numărul de fire. Dosarele care nu pot fi citite sunt raportate; legăturile simbolice și joncțiunile Windows nu sunt urmate.

## Docker în browser

Pentru un NAS sau un server de acasă, imaginea Docker rulează Clawback pe server și îl transmite într-o filă a browserului. Mapează dosarele pe care vrei să le vezi sub `/data`. Poți șterge din dosarele cu citire/scriere; dosarele doar în citire pot fi răsfoite, dar din ele nu se șterge niciodată nimic.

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

Rulează `docker compose up -d`, apoi deschide `https://<server>:3001`. Ghid de configurare (în engleză): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Contribuții

Instrucțiunile de compilare și ghidul utilizatorului sunt în engleză. Traducerile sunt întreținute în Git; CI cere cataloage complete și fișiere README verificate față de sursele englezești actuale.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
