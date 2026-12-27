<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· Polski&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback pokazuje, co zajmuje miejsce na dysku. Skanuje dysk lub folder i przedstawia pliki jako prostokąty proporcjonalne do zajętej przestrzeni, wewnątrz ich folderów. Działa w Windows, macOS i Linuksie, z interfejsem graficznym i trybem terminalowym.

![Clawback](../images/desktop.png)

*Dane demonstracyjne - fikcyjne pliki i rozmiary*

## Funkcje

Przeglądaj drzewo według rozmiaru i zestawienie typów plików. Podwójne kliknięcie przybliża, a Wstecz lub Escape cofa. Mapa działa podczas skanowania, z pauzą, wznowieniem i aktualizacjami na żywo. Otwieraj pliki, sprawdzaj właściwości lub przenoś do kosza; usuwanie można wyłączyć. Dziesięć palet, regulowana gęstość i sposób liczenia rozmiarów oraz interfejs w 31 językach.

![Clawback](../images/explore.png)

## Instalacja

Pobierz najnowsze wydanie. W Windows uruchom `clawback.exe`, w macOS przeciągnij `Clawback.app` do Applications, a w Linuksie uruchom `clawback`. Wybierz **Plik → Otwórz folder**. Instalacja z crates.io wymaga Rust 1.95 lub nowszego i korzysta z systemowych czcionek chińskich, japońskich i koreańskich; gotowe wydania zawierają własne.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminal

Poniższe polecenia uruchamiają aplikację graficzną, interaktywną mapę w terminalu i raport tekstowy. Terminal obsługuje nawigację i aktualizacje na żywo, ale nie operacje na plikach. Raporty działają też w skryptach.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Skanowanie

W Windows Turbo szybciej odczytuje cały lokalny wolumin NTFS przez osobny proces pomocniczy tylko do odczytu, wymagający zgody UAC. Zwykłe skanowanie pozostaje dostępne. macOS odczytuje metadane partiami bez uprawnień administratora. Skaner katalogów automatycznie dobiera liczbę wątków. Nieczytelne foldery są zgłaszane; dowiązania symboliczne i punkty połączeń Windows nie są śledzone.

## Docker w przeglądarce

Na serwerze NAS lub domowym obraz Dockera uruchamia Clawback na serwerze i przesyła go strumieniowo do karty przeglądarki. Podłącz foldery, które chcesz przejrzeć, pod `/data`. Z folderów do odczytu i zapisu możesz usuwać; foldery tylko do odczytu można przeglądać, ale nic nie jest z nich usuwane.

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

Uruchom `docker compose up -d`, a następnie otwórz `https://<server>:3001`. Instrukcja konfiguracji (po angielsku): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Współtworzenie

Instrukcje kompilacji i podręcznik użytkownika są po angielsku. Tłumaczenia utrzymujemy w Git; CI wymaga kompletnych katalogów i plików README sprawdzonych względem aktualnych źródeł angielskich.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
