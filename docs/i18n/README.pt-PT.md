<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· Português&nbsp;(Portugal)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

O Clawback mostra o que ocupa o espaço do seu disco. Analisa uma unidade ou pasta e apresenta os ficheiros como retângulos proporcionais ao espaço utilizado, dentro das respetivas pastas. Funciona em Windows, macOS e Linux, com aplicação gráfica e modo de terminal.

![Clawback](../images/desktop.png)

*Dados de demonstração: ficheiros e tamanhos fictícios*

## Funcionalidades

Explore a árvore ordenada por tamanho e a distribuição por tipo de ficheiro. Faça duplo clique para ampliar e use Voltar ou Escape para regressar. O mapa funciona durante a análise, com pausa, retoma e atualizações em tempo real. Abra ficheiros, consulte propriedades ou mova-os para a reciclagem; a eliminação pode ser desativada. Dez paletas, densidade e cálculo de tamanhos ajustáveis, e interface em 31 idiomas.

![Clawback](../images/explore.png)

## Instalação

Transfira a versão mais recente. Em Windows, execute `clawback.exe`; em macOS, arraste `Clawback.app` para Applications; em Linux, execute `clawback`. Selecione **Ficheiro → Abrir pasta**. A instalação através do crates.io requer Rust 1.95 ou posterior e utiliza os tipos de letra chineses, japoneses e coreanos do sistema; as versões prontas a usar incluem-nos.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminal

Os comandos abaixo abrem a aplicação gráfica, o mapa interativo no terminal e um relatório de texto. O terminal permite navegação e atualizações em tempo real, mas não operações sobre ficheiros. Os relatórios também funcionam em scripts.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Análise

Em Windows, o Turbo lê mais depressa um volume NTFS local completo através de um processo auxiliar separado, só de leitura, que solicita autorização UAC. A análise normal continua disponível. O macOS lê metadados em lotes sem privilégios de administrador. O analisador de diretórios ajusta automaticamente as threads. As pastas ilegíveis são indicadas; não são seguidas ligações simbólicas nem junções do Windows.

## Docker no browser

Num NAS ou servidor doméstico, a imagem Docker executa o Clawback no servidor e transmite-o para um separador do browser. Mapeie as pastas que pretende ver em `/data`. Pode eliminar de pastas com leitura e escrita; as pastas só de leitura podem ser exploradas, mas nada é eliminado delas.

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

Execute `docker compose up -d` e abra `https://<server>:3001`. Guia de configuração (em inglês): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Contribuições

As instruções de compilação e o guia do utilizador estão em inglês. As traduções são mantidas no Git; a CI exige catálogos completos e READMEs revistos face às fontes atuais em inglês.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
