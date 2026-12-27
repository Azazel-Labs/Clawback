<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· Italiano&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback mostra cosa occupa lo spazio sul disco. Analizza un'unità o una cartella e rappresenta i file con rettangoli proporzionali allo spazio utilizzato, all'interno delle cartelle. Funziona su Windows, macOS e Linux, con un'app desktop e una modalità terminale.

![Clawback](../images/desktop.png)

*Dati demo: file e dimensioni fittizi*

## Funzionalità

Esplora l'albero ordinato per dimensione e il riepilogo per tipo di file. Fai doppio clic per ingrandire e usa Indietro o Escape per tornare. La mappa funziona durante la scansione, con pausa, ripresa e aggiornamenti in tempo reale. Apri file, visualizza proprietà o spostali nel cestino; l'eliminazione può essere disattivata. Dieci tavolozze, densità e calcolo delle dimensioni regolabili, interfaccia in 31 lingue.

![Clawback](../images/explore.png)

## Installazione

Scarica l'ultima versione. Su Windows avvia `clawback.exe`, su macOS trascina `Clawback.app` in Applications e su Linux avvia `clawback`. Seleziona **File → Apri cartella**. L'installazione da crates.io richiede Rust 1.95 o successivo e usa i caratteri cinesi, giapponesi e coreani del sistema; le versioni scaricabili li includono.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminale

I comandi seguenti avviano l'app desktop, la mappa interattiva nel terminale e un rapporto testuale. Il terminale supporta navigazione e aggiornamenti in tempo reale, ma non operazioni sui file. I rapporti funzionano anche negli script.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Scansione

Su Windows, Turbo legge più rapidamente un intero volume NTFS locale tramite un processo ausiliario separato di sola lettura che richiede l'autorizzazione UAC. La scansione normale resta disponibile. macOS legge i metadati in gruppi senza privilegi di amministratore. Lo scanner delle directory adatta automaticamente i thread. Le cartelle illeggibili vengono segnalate; i collegamenti simbolici e le giunzioni Windows non vengono seguiti.

## Docker nel browser

Per un NAS o un server domestico, l’immagine Docker esegue Clawback sul server e lo trasmette in una scheda del browser. Monta le cartelle da esaminare sotto `/data`. Puoi eliminare dalle cartelle in lettura e scrittura; quelle in sola lettura si possono sfogliare, ma da esse non si elimina mai nulla.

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

Esegui `docker compose up -d`, poi apri `https://<server>:3001`. Guida alla configurazione (in inglese): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Contribuire

Le istruzioni di compilazione e la guida utente sono in inglese. Le traduzioni sono gestite in Git; la CI richiede cataloghi completi e README verificati rispetto alle fonti inglesi attuali.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
