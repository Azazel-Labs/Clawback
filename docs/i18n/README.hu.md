<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· Magyar&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

A Clawback megmutatja, mi foglalja a lemezterületet. Átvizsgál egy meghajtót vagy mappát, és a fájlokat a helyfoglalásukkal arányos téglalapokként jeleníti meg a mappákon belül. Windows, macOS és Linux rendszeren fut, grafikus és terminálos felülettel.

![Clawback](../images/desktop.png)

*Demo adatok – kitalált fájlok és méretek*

## Funkciók

Böngésszen a méret szerint rendezett fában és a fájltípusok szerinti bontásban. Dupla kattintással nagyíthat, a Vissza vagy Escape gombbal visszatérhet. A térkép vizsgálat közben is használható, szüneteltetéssel, folytatással és élő frissítéssel. Fájlokat nyithat meg, megtekintheti tulajdonságaikat vagy a kukába helyezheti őket; a törlés letiltható. Tíz színpaletta, állítható sűrűség és méretszámítás, valamint 31 felületi nyelv.

![Clawback](../images/explore.png)

## Telepítés

Töltse le a legújabb kiadást. Windowson futtassa a `clawback.exe` fájlt, macOS-en húzza a `Clawback.app` alkalmazást az Applications mappába, Linuxon futtassa a `clawback` parancsot. Válassza a **Fájl → Mappa megnyitása** menüt. A crates.io-ról történő telepítéshez Rust 1.95 vagy újabb szükséges; ez a rendszer kínai, japán és koreai betűkészleteit használja, a letölthető kiadások sajátokat tartalmaznak.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminál

Az alábbi parancsok a grafikus alkalmazást, az interaktív termináltérképet és a szöveges jelentést indítják. A terminál támogatja a böngészést és az élő frissítést, de a fájlműveleteket nem. A jelentések parancsfájlokból is használhatók.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Vizsgálat

Windowson a Turbo külön, csak olvasó segédfolyamattal gyorsabban olvassa be a teljes helyi NTFS-kötetet; ehhez UAC-jóváhagyást kér. A normál vizsgálat továbbra is elérhető. A macOS csoportosan olvassa a metaadatokat rendszergazdai jogok nélkül. A mappavizsgáló automatikusan állítja a szálak számát. Jelzi az olvashatatlan mappákat; nem követ szimbolikus hivatkozásokat vagy Windows-csatolási pontokat.

## Docker a böngészőben

NAS-on vagy otthoni szerveren a Docker-lemezkép a szerveren futtatja a Clawbacket, és egy böngészőlapra közvetíti. A megtekinteni kívánt mappákat a `/data` alá csatolja. Az írható-olvasható mappákból törölhet; a csak olvasható mappák böngészhetők, de soha nem törlődik belőlük semmi.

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

Futtassa a `docker compose up -d` parancsot, majd nyissa meg a `https://<server>:3001` címet. Telepítési útmutató (angolul): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Közreműködés

A forráskód lefordításának útmutatója és a felhasználói kézikönyv angol nyelvű. A nyelvi fordításokat Gitben kezeljük; a CI teljes katalógusokat és az aktuális angol forrásokkal összevetett README-ket követel meg.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
