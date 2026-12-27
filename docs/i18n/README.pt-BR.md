<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· Português&nbsp;(Brasil)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

O Clawback mostra o que ocupa o espaço do seu disco. Ele analisa uma unidade ou pasta e exibe os arquivos como retângulos proporcionais ao espaço usado, dentro de suas pastas. Funciona no Windows, macOS e Linux, com aplicativo de desktop e modo de terminal.

![Clawback](../images/desktop.png)

*Dados de demonstração: arquivos e tamanhos fictícios*

## Recursos

Explore a árvore ordenada por tamanho e o detalhamento por tipo de arquivo. Clique duas vezes para ampliar e use Voltar ou Escape para retornar. O mapa funciona durante a análise, com pausa, retomada e atualizações em tempo real. Abra arquivos, veja propriedades ou mova-os para a lixeira; a exclusão pode ser desativada. Dez paletas, densidade e cálculo de tamanhos ajustáveis, e interface em 31 idiomas.

![Clawback](../images/explore.png)

## Instalação

Baixe a versão mais recente. No Windows, execute `clawback.exe`; no macOS, arraste `Clawback.app` para Applications; no Linux, execute `clawback`. Selecione **Arquivo → Abrir pasta**. A instalação pelo crates.io exige Rust 1.95 ou mais recente e usa as fontes chinesas, japonesas e coreanas do sistema; as versões para download incluem essas fontes.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminal

Os comandos abaixo abrem o aplicativo de desktop, o mapa interativo no terminal e um relatório de texto. O terminal permite navegação e atualizações em tempo real, mas não ações em arquivos. Os relatórios também funcionam em scripts.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Análise

No Windows, o Turbo lê um volume NTFS local inteiro mais rapidamente por meio de um processo auxiliar separado, somente de leitura, que solicita autorização do UAC. A análise normal continua disponível. O macOS lê metadados em lotes sem privilégios de administrador. O analisador de diretórios ajusta automaticamente suas threads. Pastas ilegíveis são informadas; links simbólicos e junções do Windows não são seguidos.

## Docker no navegador

Em um NAS ou servidor doméstico, a imagem Docker executa o Clawback no servidor e o transmite para uma aba do navegador. Mapeie as pastas que você quer ver em `/data`. Você pode excluir de pastas com leitura e gravação; pastas somente leitura podem ser navegadas, mas nada é excluído delas.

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

As instruções de compilação e o guia do usuário estão em inglês. As traduções são mantidas no Git; a CI exige catálogos completos e READMEs revisados em relação às fontes atuais em inglês.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
