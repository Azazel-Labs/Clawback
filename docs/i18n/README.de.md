<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· Deutsch&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback zeigt, was deinen Speicherplatz belegt. Es scannt ein Laufwerk oder einen Ordner und stellt Dateien als Rechtecke dar, deren Fläche dem Platzbedarf entspricht, verschachtelt in ihren Ordnern. Für Windows, macOS und Linux, als Desktop-App und im Terminal.

![Clawback](../images/desktop.png)

*Demodaten – erfundene Dateien und Größen*

## Funktionen

Erkunde den nach Größe sortierten Verzeichnisbaum und die Übersicht nach Dateityp. Doppelklick zoomt hinein, Zurück oder Escape führt zurück. Die Karte ist schon während des Scans nutzbar, mit Pause, Fortsetzen und Live-Aktualisierung. Öffne Dateien, zeige Eigenschaften oder verschiebe sie in den Papierkorb; Löschen lässt sich deaktivieren. Zehn Farbpaletten, einstellbare Dichte und Größenberechnung sowie 31 Oberflächensprachen.

![Clawback](../images/explore.png)

## Installation

Lade die neueste Veröffentlichung herunter. Starte unter Windows `clawback.exe`, ziehe unter macOS `Clawback.app` nach Applications und starte unter Linux `clawback`. Wähle **Datei → Ordner öffnen**. Die Installation über crates.io benötigt Rust 1.95 oder neuer und verwendet chinesische, japanische und koreanische Systemschriften; die fertigen Downloads enthalten eigene.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminal

Die folgenden Befehle starten die Desktop-App, die interaktive Terminalkarte und einen Textbericht. Das Terminal unterstützt Navigation und Live-Aktualisierungen, aber keine Dateiaktionen. Berichte lassen sich in Skripten verwenden.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Scannen

Unter Windows liest Turbo ein ganzes lokales NTFS-Volume schneller über einen separaten, nur lesenden Hilfsprozess, der eine UAC-Zustimmung benötigt. Normale Scans bleiben verfügbar. macOS liest Metadaten stapelweise ohne Administratorrechte. Der Verzeichnisscanner passt die Threadanzahl automatisch an. Nicht lesbare Ordner werden aufgeführt; symbolischen Links und Windows-Verzeichnisverbindungen wird nicht gefolgt.

## Docker im Browser

Für ein NAS oder einen Heimserver führt das Docker-Image Clawback auf dem Server aus und streamt es in einen Browser-Tab. Binde die gewünschten Ordner unter `/data` ein. Aus Ordnern mit Lese- und Schreibzugriff kannst du löschen; schreibgeschützte Ordner lassen sich durchsuchen, aus ihnen wird aber nie etwas gelöscht.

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

Führe `docker compose up -d` aus und öffne dann `https://<server>:3001`. Einrichtungsanleitung (Englisch): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Mitwirken

Bauanleitung und Benutzerhandbuch sind auf Englisch. Übersetzungen werden in Git gepflegt; CI verlangt vollständige Kataloge und READMEs, die anhand der aktuellen englischen Quellen geprüft wurden.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
