<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· Nederlands&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback laat zien wat je schijfruimte gebruikt. Het scant een schijf of map en toont bestanden als rechthoeken naar ruimtegebruik, genest in hun mappen. Voor Windows, macOS en Linux, met een desktopapp en terminalmodus.

![Clawback](../images/desktop.png)

*Demogegevens - fictieve bestanden en groottes*

## Functies

Verken de boom op grootte en het overzicht per bestandstype. Dubbelklik om in te zoomen en gebruik Terug of Escape om terug te gaan. De kaart werkt tijdens het scannen, met pauzeren, hervatten en live bijwerken. Open bestanden, bekijk eigenschappen of verplaats ze naar de prullenbak; verwijderen kan worden uitgeschakeld. Tien kleurenpaletten, instelbare dichtheid en grootteberekening, en een interface in 31 talen.

![Clawback](../images/explore.png)

## Installatie

Download de nieuwste versie. Start op Windows `clawback.exe`, sleep op macOS `Clawback.app` naar Applications en start op Linux `clawback`. Kies **Bestand → Map openen**. Installatie via crates.io vereist Rust 1.95 of nieuwer en gebruikt de Chinese, Japanse en Koreaanse systeemlettertypen; de kant-en-klare downloads bevatten eigen lettertypen.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminal

De volgende opdrachten starten de desktopapp, de interactieve terminalkaart en een tekstrapport. De terminal ondersteunt navigatie en live updates, maar geen bestandsacties. Rapporten werken ook in scripts.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Scannen

Op Windows leest Turbo een volledig lokaal NTFS-volume sneller via een afzonderlijk hulpproces dat alleen leest en UAC-toestemming vraagt. Normaal scannen blijft beschikbaar. macOS leest metadata in groepen zonder beheerdersrechten. De mappenscanner past het aantal threads automatisch aan. Onleesbare mappen worden gemeld; symbolische koppelingen en Windows-junctions worden niet gevolgd.

## Docker in de browser

Voor een NAS of thuisserver draait de Docker-image Clawback op de server en streamt het naar een browsertabblad. Koppel de mappen die je wilt bekijken onder `/data`. Uit mappen met lees- en schrijfrechten kun je verwijderen; alleen-lezen mappen kun je doorbladeren, maar daaruit wordt nooit iets verwijderd.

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

Voer `docker compose up -d` uit en open daarna `https://<server>:3001`. Installatiehandleiding (Engels): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Bijdragen

De bouwinstructies en gebruikershandleiding zijn in het Engels. Vertalingen worden beheerd in Git; CI vereist volledige catalogi en README-bestanden die tegen de huidige Engelse bronnen zijn gecontroleerd.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
