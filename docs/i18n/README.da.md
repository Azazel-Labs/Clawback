<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· Dansk&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback viser, hvad der optager diskpladsen. Programmet scanner et drev eller en mappe og viser hver fil som et rektangel, der svarer til pladsforbruget, indlejret i mapperne. Til Windows, macOS og Linux med både skrivebordsapp og terminaltilstand.

![Clawback](../images/desktop.png)

*Demodata – fiktive filer og størrelser*

## Funktioner

Udforsk træet sorteret efter størrelse og oversigten over filtyper. Dobbeltklik for at zoome ind, og brug Tilbage eller Escape for at gå tilbage. Kortet kan bruges under scanning med pause, genoptagelse og løbende opdateringer. Åbn filer, vis egenskaber eller flyt dem til papirkurven; sletning kan slås fra. Ti farvepaletter, justerbar tæthed og størrelsesberegning samt 31 sprog.

![Clawback](../images/explore.png)

## Installation

Hent den nyeste udgivelse. Kør `clawback.exe` på Windows, træk `Clawback.app` til mappen Programmer på macOS, eller kør `clawback` på Linux. Vælg **Fil → Åbn mappe**. Installation fra crates.io kræver Rust 1.95 eller nyere og bruger systemets kinesiske, japanske og koreanske skrifttyper; de færdige udgivelser indeholder dem.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminal

Kommandoerne nedenfor starter skrivebordsappen, det interaktive terminalkort og en tekstrapport. Terminalen understøtter navigation og løbende opdateringer, men ingen filhandlinger. Rapporter kan bruges i scripts.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Scanning

På Windows kan Turbo læse en hel lokal NTFS-diskenhed hurtigere via en separat skrivebeskyttet hjælpeproces, der kræver UAC-godkendelse. Almindelig scanning er stadig tilgængelig. macOS læser metadata i grupper uden administratorrettigheder. Mappescanneren tilpasser automatisk antallet af tråde. Mapper, der ikke kan læses, vises; symbolske links og Windows-junctions følges ikke.

## Docker i browseren

Til en NAS eller hjemmeserver kører Docker-billedet Clawback på serveren og streamer det til en browserfane. Montér de mapper, du vil se, under `/data`. Du kan slette fra mapper med læse-/skriveadgang; skrivebeskyttede mapper kan gennemses, men der slettes aldrig fra dem.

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

Kør `docker compose up -d`, og åbn derefter `https://<server>:3001`. Opsætningsvejledning (på engelsk): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Bidrag

Byggevejledningen og brugervejledningen er på engelsk. Oversættelser vedligeholdes i Git; CI kræver komplette kataloger og README-filer gennemgået mod de aktuelle engelske kilder.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
