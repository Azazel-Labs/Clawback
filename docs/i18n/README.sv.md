<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· Svenska&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback visar vad som tar upp diskutrymmet. Det skannar en enhet eller mapp och visar filer som rektanglar efter utrymmesanvändning, inuti sina mappar. För Windows, macOS och Linux, med skrivbordsapp och terminalläge.

![Clawback](../images/desktop.png)

*Skärmbilderna visar en inbyggd demoenhet; filnamnen och storlekarna är påhittade.*

## Funktioner

Utforska trädet sorterat efter storlek och fördelningen per filtyp. Dubbelklicka för att zooma in och använd Tillbaka eller Escape för att återvända. Kartan fungerar under skanning, med paus, återupptagning och uppdateringar i realtid. Öppna filer, visa egenskaper eller flytta till papperskorgen; radering kan stängas av. Tio färgpaletter, justerbar täthet och storleksberäkning samt gränssnitt på 31 språk.

![Clawback](../images/explore.png)

## Installation

Hämta den senaste utgåvan. Kör `clawback.exe` på Windows, dra `Clawback.app` till Applications på macOS eller kör `clawback` på Linux. Välj **Fil → Öppna mapp**. Installation från crates.io kräver Rust 1.95 eller senare och använder systemets kinesiska, japanska och koreanska typsnitt; färdiga utgåvor innehåller egna.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminal

Kommandona nedan startar skrivbordsappen, den interaktiva terminalkartan och en textrapport. Terminalen stöder navigering och uppdateringar i realtid, men inga filåtgärder. Rapporter fungerar också i skript.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Skanning

På Windows läser Turbo en hel lokal NTFS-volym snabbare via en separat hjälpprocess som bara läser och begär UAC-godkännande. Vanlig skanning finns fortfarande tillgänglig. macOS läser metadata i grupper utan administratörsrättigheter. Mappskannern anpassar antalet trådar automatiskt. Oläsbara mappar rapporteras; symboliska länkar och Windows-kopplingspunkter följs inte.

## Docker i webbläsaren

På en NAS eller hemserver kör Docker-avbildningen Clawback på servern och strömmar det till en webbläsarflik. Mappa de mappar du vill titta på under `/data`. Du kan ta bort från mappar med läs- och skrivbehörighet; skrivskyddade mappar kan bläddras i, men inget tas någonsin bort från dem.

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

Kör `docker compose up -d` och öppna sedan `https://<server>:3001`. Installationsguide (på engelska): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Bidra

Bygginstruktionerna och användarhandboken är på engelska. Översättningar underhålls i Git; CI kräver fullständiga kataloger och README-filer granskade mot de aktuella engelska källorna.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
