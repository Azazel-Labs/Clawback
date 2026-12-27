<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· Afrikaans&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback wys waar jou skyfspasie heen is. Dit skandeer 'n skyf of vouer en wys lêers as reghoeke waarvan die grootte hul ruimtegebruik voorstel, binne hul vouers. Beskikbaar vir Windows, macOS en Linux, met 'n lessenaar- en terminaalkoppelvlak.

![Clawback](../images/desktop.png)

*Demo-data - fiktiewe lêers en groottes*

## Kenmerke

Verken die boom volgens grootte en lêertipe; dubbelklik om in te zoem en gebruik Terug of Escape om terug te gaan. Gebruik die kaart terwyl dit skandeer, onderbreek en hervat, en sien lewendige opdaterings. Maak lêers oop, bekyk eienskappe of skuif dit na die asblik. Verwydering kan afgeskakel word. Tien kleurpalette, aanpasbare digtheid en grootteberekening, en 31 koppelvlaktale.

![Clawback](../images/explore.png)

## Installeer

Laai die jongste weergawe af. Op Windows, voer `clawback.exe` uit; op macOS, sleep `Clawback.app` na Applications; op Linux, voer `clawback` uit. Kies dan **Lêer → Maak vouer oop**. Installasie vanaf crates.io vereis Rust 1.95 of nuwer en gebruik die stelsel se Chinese, Japannese en Koreaanse lettertipes; aflaaibare vrystellings sluit dit in.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminaal

Die opdragte hieronder begin die lessenaartoepassing, die interaktiewe terminaalkaart en 'n teksverslag. Die terminaal ondersteun navigasie en lewendige opdaterings, maar geen lêeraksies nie. Verslae werk ook in skrifte.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Skandering

Op Windows kan Turbo 'n hele plaaslike NTFS-volume vinniger lees met 'n aparte, leesalleen-hulpproses wat UAC-goedkeuring vereis. Gewone skandering bly beskikbaar. macOS lees metadata in groepe sonder administrateurregte. Die gidskandeerder pas sy draadtelling outomaties aan. Onleesbare vouers word gerapporteer; simboliese skakels en Windows-aansluitings word nie gevolg nie.

## Docker in die blaaier

Vir ’n NAS of tuisbediener laat die Docker-beeld Clawback op die bediener loop en stroom dit na ’n blaaieroortjie. Koppel die vouers wat jy wil sien onder `/data`. Jy kan uit lees/skryf-vouers uitvee; leesalleen-vouers kan net deurblaai word.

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

Voer `docker compose up -d` uit en maak dan `https://<server>:3001` oop. Opstelgids (Engels): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Bydra

Bou-instruksies en die gebruikersgids is in Engels. Vertalings word in Git onderhou; CI vereis volledige katalogusse en README-lêers wat teen die huidige Engelse bronne nagegaan is.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
