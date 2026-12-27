<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· Norsk&nbsp;bokmål&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback viser hva som bruker diskplassen din. Det skanner en stasjon eller mappe og viser filer som rektangler med størrelse etter plassbruk, inne i mappene sine. Det finnes for Windows, macOS og Linux, med skrivebordsapp og terminalmodus.

![Clawback](../images/desktop.png)

*Skjermbildene viser en innebygd demostasjon; filnavnene og størrelsene er oppdiktet.*

## Funksjoner

Utforsk mappetreet sortert etter størrelse og oversikten over filtyper. Dobbeltklikk for å zoome inn, og bruk Tilbake eller Escape for å gå tilbake. Kartet virker under skanning, med pause, fortsettelse og løpende oppdateringer. Åpne filer, vis egenskaper eller flytt dem til papirkurven; sletting kan slås av. Du får ti fargepaletter, justerbar tetthet og størrelsesberegning og et grensesnitt på 31 språk.

![Clawback](../images/explore.png)

## Installasjon

Last ned den nyeste utgivelsen. Kjør `clawback.exe` på Windows, dra `Clawback.app` til Programmer-mappen på macOS, eller kjør `clawback` på Linux. Velg **Fil → Åpne mappe**. Installasjon fra crates.io krever Rust 1.95 eller nyere og bruker systemets kinesiske, japanske og koreanske skrifter; de ferdige utgivelsene har dem med.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminal

Kommandoene nedenfor starter skrivebordsappen, det interaktive terminalkartet og en tekstrapport. Terminalen støtter navigasjon og løpende oppdateringer, men ikke filhandlinger. Rapporter fungerer også i skript.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Skanning

På Windows leser Turbo et helt lokalt NTFS-volum raskere gjennom en separat hjelpeprosess som bare leser, og som ber om UAC-godkjenning. Vanlig skanning er fortsatt tilgjengelig. macOS leser metadata i grupper uten administratorrettigheter. Mappeskanneren tilpasser trådantallet automatisk. Mapper som ikke kan leses, rapporteres; symbolske koblinger og Windows-koblingspunkter følges ikke.

## Docker i nettleseren

På en NAS eller hjemmeserver kjører Docker-imaget Clawback på serveren og strømmer det til en nettleserfane. Monter mappene du vil se på, under `/data`. Du kan slette fra mapper som er montert med lese- og skrivetilgang; mapper som er montert skrivebeskyttet, kan du bla gjennom, men ingenting slettes noen gang fra dem.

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

Kjør `docker compose up -d`, og åpne deretter `https://<server>:3001`. Oppsettsveiledning (på engelsk): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Bidra

Byggeinstruksjonene og brukerveiledningen er på engelsk. Oversettelser vedlikeholdes i Git; CI krever komplette kataloger og README-filer gjennomgått mot de gjeldende engelske kildene.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
