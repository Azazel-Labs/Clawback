<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· Español&nbsp;(España)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback muestra qué ocupa el espacio de tu disco. Analiza una unidad o carpeta y representa los archivos con rectángulos proporcionales al espacio que ocupan, dentro de sus carpetas. Funciona en Windows, macOS y Linux, con aplicación de escritorio y modo de terminal.

![Clawback](../images/desktop.png)

*Datos de demostración: archivos y tamaños ficticios*

## Funciones

Explora el árbol ordenado por tamaño y el desglose por tipo de archivo. Haz doble clic para ampliar y usa Atrás o Escape para volver. El mapa funciona durante el análisis, con pausa, reanudación y actualizaciones en directo. Abre archivos, consulta sus propiedades o muévelos a la papelera; puedes desactivar la eliminación. Diez paletas, densidad y cálculo de tamaños ajustables, e interfaz en 31 idiomas.

![Clawback](../images/explore.png)

## Instalación

Descarga la última versión. En Windows ejecuta `clawback.exe`; en macOS arrastra `Clawback.app` a Applications; en Linux ejecuta `clawback`. Selecciona **Archivo → Abrir carpeta**. La instalación desde crates.io requiere Rust 1.95 o posterior y utiliza las fuentes chinas, japonesas y coreanas del sistema; las versiones descargables las incluyen.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminal

Los siguientes comandos abren la aplicación de escritorio, el mapa interactivo de terminal y un informe de texto. El terminal admite navegación y actualizaciones en directo, pero no operaciones sobre archivos. Los informes también funcionan en scripts.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Análisis

En Windows, Turbo lee más deprisa un volumen NTFS local completo mediante un proceso auxiliar independiente de solo lectura que solicita autorización UAC. El análisis normal sigue disponible. macOS lee metadatos por lotes sin permisos de administrador. El analizador de directorios ajusta sus hilos automáticamente. Se indican las carpetas que no se pueden leer; no se siguen enlaces simbólicos ni uniones de Windows.

## Docker en el navegador

Para un NAS o un servidor doméstico, la imagen de Docker ejecuta Clawback en el servidor y lo transmite a una pestaña del navegador. Monta las carpetas que quieras ver dentro de `/data`. Puedes eliminar de las carpetas de lectura y escritura; las de solo lectura se pueden explorar, pero nunca se elimina nada de ellas.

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

Ejecuta `docker compose up -d` y abre `https://<server>:3001`. Guía de configuración (en inglés): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Colaboración

Las instrucciones de compilación y la guía de uso están en inglés. Las traducciones se mantienen en Git; CI exige catálogos completos y README revisados con las fuentes inglesas actuales.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
