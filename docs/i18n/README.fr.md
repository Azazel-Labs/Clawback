<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· Français&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback montre ce qui occupe votre disque. Il analyse un lecteur ou un dossier et représente chaque fichier par un rectangle proportionnel à son espace occupé, imbriqué dans ses dossiers. Disponible sous Windows, macOS et Linux, avec une application de bureau et un mode terminal.

![Clawback](../images/desktop.png)

*Données de démonstration : fichiers et tailles fictifs*

## Fonctionnalités

Explorez l'arborescence triée par taille et la répartition par type de fichier. Double-cliquez pour zoomer, puis utilisez Retour ou Échap. La carte fonctionne pendant l'analyse, avec pause, reprise et mises à jour en direct. Ouvrez les fichiers, consultez leurs propriétés ou envoyez-les à la corbeille ; la suppression peut être désactivée. Dix palettes, densité et calcul des tailles réglables, interface en 31 langues.

![Clawback](../images/explore.png)

## Installation

Téléchargez la dernière version. Sous Windows, lancez `clawback.exe` ; sous macOS, glissez `Clawback.app` dans Applications ; sous Linux, lancez `clawback`. Choisissez **Fichier → Ouvrir un dossier**. L'installation depuis crates.io nécessite Rust 1.95 ou ultérieur et utilise les polices chinoises, japonaises et coréennes du système ; les versions téléchargeables les incluent.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminal

Les commandes suivantes ouvrent l'application de bureau, la carte interactive du terminal et un rapport texte. Le terminal permet la navigation et les mises à jour en direct, mais aucune action sur les fichiers. Les rapports fonctionnent aussi dans les scripts.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Analyse

Sous Windows, Turbo lit plus rapidement un volume NTFS local entier grâce à un processus auxiliaire distinct en lecture seule, qui demande une autorisation UAC. L'analyse normale reste disponible. macOS lit les métadonnées par lots sans droits administrateur. L'analyse des répertoires adapte automatiquement ses fils d'exécution. Les dossiers illisibles sont signalés ; les liens symboliques et jonctions Windows ne sont pas suivis.

## Docker dans le navigateur

Sur un NAS ou un serveur domestique, l’image Docker exécute Clawback sur le serveur et le diffuse dans un onglet du navigateur. Montez les dossiers à examiner sous `/data`. Vous pouvez supprimer dans les dossiers en lecture-écriture ; les dossiers en lecture seule peuvent être parcourus, mais rien n’y est jamais supprimé.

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

Lancez `docker compose up -d`, puis ouvrez `https://<server>:3001`. Guide d’installation (en anglais) : [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Contribuer

Les instructions de compilation et le guide d'utilisation sont en anglais. Les traductions sont gérées dans Git ; la CI exige des catalogues complets et des README vérifiés par rapport aux sources anglaises actuelles.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
