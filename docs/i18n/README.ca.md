<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· Català&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback mostra on va a parar l'espai del disc. Escaneja una unitat o carpeta i representa cada fitxer amb un rectangle proporcional a l'espai que ocupa, dins de la seva carpeta. Funciona a Windows, macOS i Linux, amb una aplicació d'escriptori i un mode de terminal.

![Clawback](../images/desktop.png)

*Dades de demostració: fitxers i mides de ficció*

## Funcions

Explora l'arbre ordenat per mida i el desglossament per tipus de fitxer. Fes doble clic per ampliar i torna amb Enrere o Escape. El mapa es pot utilitzar durant l'escaneig, amb pausa, represa i actualitzacions en directe. Obre fitxers, consulta propietats o envia'ls a la paperera; es pot desactivar l'eliminació. Deu paletes, densitat i càlcul de mides configurables, i interfície en 31 idiomes.

![Clawback](../images/explore.png)

## Instal·lació

Baixa la versió més recent. A Windows, executa `clawback.exe`; a macOS, arrossega `Clawback.app` a Applications; a Linux, executa `clawback`. Tria **Fitxer → Obre una carpeta**. La instal·lació des de crates.io requereix Rust 1.95 o posterior i utilitza les fonts xineses, japoneses i coreanes del sistema; les versions descarregables les inclouen.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminal

Les ordres següents obren l’aplicació d’escriptori, el mapa interactiu al terminal i un informe de text. El terminal permet navegar i veure actualitzacions en directe, però no fer accions sobre fitxers. Els informes també funcionen en scripts.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Escaneig

A Windows, Turbo llegeix més ràpidament un volum NTFS local sencer mitjançant un procés auxiliar de només lectura que demana autorització UAC. L'escaneig normal continua disponible. macOS llegeix metadades per lots sense permisos d'administrador. L'escàner de directoris ajusta els fils automàticament. S'indiquen les carpetes il·legibles i no se segueixen enllaços simbòlics ni unions de Windows.

## Docker al navegador

Per a un NAS o un servidor domèstic, la imatge de Docker executa Clawback al servidor i el transmet a una pestanya del navegador. Munta les carpetes que vulguis veure sota `/data`. Pots suprimir de les carpetes de lectura i escriptura; les de només lectura es poden explorar, però mai no se’n suprimeix res.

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

Executa `docker compose up -d` i obre `https://<server>:3001`. Guia de configuració (en anglès): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Contribucions

Les instruccions de compilació i la guia d'ús són en anglès. Les traduccions es mantenen a Git; CI exigeix catàlegs complets i README revisats amb les fonts angleses actuals.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
