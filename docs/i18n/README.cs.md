<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· Čeština&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback ukazuje, co zabírá místo na disku. Prohledá disk nebo složku a zobrazí soubory jako obdélníky s plochou úměrnou jejich velikosti, vnořené do složek. Funguje ve Windows, macOS a Linuxu jako grafická aplikace i v terminálu.

![Clawback](../images/desktop.png)

*Demo data - fiktivní soubory a velikosti*

## Funkce

Procházejte strom seřazený podle velikosti a přehled typů souborů. Dvojklik přiblíží složku, Zpět nebo Escape vás vrátí. Mapa funguje už během skenování; podporuje pozastavení, pokračování a živé aktualizace. Soubory lze otevřít, zobrazit jejich vlastnosti nebo přesunout do koše; mazání lze zakázat. Deset barevných palet, nastavitelná hustota a výpočet velikostí, rozhraní ve 31 jazycích.

![Clawback](../images/explore.png)

## Instalace

Stáhněte nejnovější vydání. Ve Windows spusťte `clawback.exe`, v macOS přetáhněte `Clawback.app` do Applications a v Linuxu spusťte `clawback`. Vyberte **Soubor → Otevřít složku**. Instalace z crates.io vyžaduje Rust 1.95 nebo novější a používá systémová čínská, japonská a korejská písma; vydané balíčky je obsahují.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminál

Následující příkazy spustí grafickou aplikaci, interaktivní mapu v terminálu a textový přehled. Terminál podporuje navigaci a živé aktualizace, nikoli operace se soubory. Přehledy lze použít ve skriptech.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Skenování

Ve Windows umí Turbo rychleji načíst celý místní svazek NTFS pomocí samostatného pomocného procesu pouze pro čtení, který vyžaduje souhlas UAC. Běžné skenování zůstává dostupné. macOS čte metadata dávkově bez práv správce. Procházení adresářů automaticky přizpůsobuje počet vláken. Nečitelné složky jsou uvedeny v přehledu; symbolické odkazy ani spojení Windows se nenásledují.

## Docker v prohlížeči

Pro NAS nebo domácí server spustí obraz Dockeru Clawback na serveru a streamuje ho do karty prohlížeče. Složky, které chcete prohlížet, připojte pod `/data`. Ze složek připojených pro čtení i zápis můžete mazat; složky jen pro čtení lze procházet, ale nikdy se z nich nemaže.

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

Spusťte `docker compose up -d` a otevřete `https://<server>:3001`. Návod k nastavení (anglicky): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Přispívání

Návod k sestavení a uživatelská příručka jsou v angličtině. Překlady se spravují v Gitu; CI vyžaduje úplné katalogy a README zkontrolované vůči aktuálním anglickým zdrojům.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
