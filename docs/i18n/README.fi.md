<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· Suomi&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback näyttää, mihin levytila kuluu. Se tutkii aseman tai kansion ja esittää tiedostot niiden tilankäyttöä vastaavina suorakulmioina kansioidensa sisällä. Se toimii Windowsissa, macOS:ssä ja Linuxissa, ja siinä on työpöytäsovellus sekä päätetila.

![Clawback](../images/desktop.png)

*Kuvakaappauksissa on sisäänrakennettu esittelyasema; tiedostonimet ja koot ovat keksittyjä.*

## Ominaisuudet

Selaa koon mukaan järjestettyä kansiopuuta ja tiedostotyyppien yhteenvetoa. Kaksoisnapsautus lähentää, ja Takaisin tai Escape palaa takaisin. Karttaa voi käyttää jo skannauksen aikana; skannauksen voi keskeyttää ja jatkaa, ja kartta päivittyy reaaliaikaisesti. Avaa tiedostoja, katso ominaisuuksia tai siirrä roskakoriin; poistamisen voi estää. Mukana on kymmenen väripalettia, säädettävä tiheys ja kokojen laskentatapa sekä käyttöliittymä 31 kielellä.

![Clawback](../images/explore.png)

## Asennus

Lataa uusin julkaisu. Käynnistä Windowsissa `clawback.exe`, vedä macOS:ssä `Clawback.app` Ohjelmat-kansioon tai suorita Linuxissa `clawback`. Valitse **Tiedosto → Avaa kansio**. Asennus crates.io-palvelusta vaatii Rust 1.95:n tai uudemman ja käyttää järjestelmän kiinalaisia, japanilaisia ja korealaisia fontteja; valmiissa julkaisuissa fontit ovat mukana.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Pääte

Seuraavat komennot avaavat työpöytäsovelluksen, vuorovaikutteisen päätekartan ja tekstiraportin. Pääte tukee selausta ja reaaliaikaisia päivityksiä, mutta ei tiedostotoimintoja. Raportteja voi käyttää skripteissä.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Skannaus

Windowsissa Turbo lukee kokonaisen paikallisen NTFS-taltion nopeammin erillisellä, vain lukevalla apuprosessilla, joka pyytää UAC-hyväksynnän. Tavallinen skannaus on edelleen käytettävissä. macOS lukee metatietoja erissä ilman järjestelmänvalvojan oikeuksia. Hakemistoskanneri säätää säikeiden määrää automaattisesti. Kansiot, joita ei voi lukea, luetellaan; symbolisia linkkejä tai Windowsin liitoskohtia ei seurata.

## Docker selaimessa

NAS-laitteessa tai kotipalvelimella Docker-kuva ajaa Clawbackia palvelimella ja suoratoistaa sen selaimen välilehteen. Liitä katsottavat kansiot `/data`-kansion alle. Luku- ja kirjoitusoikeuksin liitetyistä kansioista voi poistaa; vain luku -tilassa liitettyjä kansioita voi selata, mutta niistä ei koskaan poisteta mitään.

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

Suorita `docker compose up -d` ja avaa `https://<server>:3001`. Asennusopas (englanniksi): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Osallistuminen

Koontiohjeet ja käyttöopas ovat englanniksi. Käännöksiä ylläpidetään Gitissä; CI edellyttää täydellisiä luetteloita ja README-tiedostoja, jotka on tarkistettu nykyisiä englanninkielisiä lähteitä vasten.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
