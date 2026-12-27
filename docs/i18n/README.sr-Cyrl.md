<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· Српски&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback показује шта заузима простор на диску. Скенира диск или фасциклу и приказује датотеке као правоугаонике сразмерне заузетом простору, унутар њихових фасцикли. Ради на Windows-у, macOS-у и Linux-у, са графичком апликацијом и терминалским режимом.

![Clawback](../images/desktop.png)

*Снимци екрана приказују уграђени демонстрациони диск; имена и величине датотека су измишљени.*

## Могућности

Прегледајте стабло по величини и расподелу по типовима датотека. Двоструки клик увећава, а Назад или Escape враћа. Мапа ради током скенирања, уз паузу, наставак и ажурирања уживо. Отворите датотеке, погледајте својства или их преместите у корпу; брисање се може искључити. Десет палета, подесива густина и рачунање величина, интерфејс на 31 језику.

![Clawback](../images/explore.png)

## Инсталација

Преузмите најновије издање. На Windows-у покрените `clawback.exe`, на macOS-у превуците `Clawback.app` у Applications, а на Linux-у покрените `clawback`. Изаберите **Датотека → Отвори фасциклу**. Инсталација са crates.io захтева Rust 1.95 или новији и користи системске кинеске, јапанске и корејске фонтове; готова издања их садрже.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Терминал

Следеће команде покрећу графичку апликацију, интерактивну терминалску мапу и текстуални извештај. Терминал подржава навигацију и ажурирања уживо, али не и радње над датотекама. Извештаји раде и у скриптама.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Скенирање

На Windows-у Turbo брже чита цео локални NTFS волумен преко засебног помоћног процеса само за читање који тражи UAC одобрење. Обично скенирање остаје доступно. macOS чита метаподатке у групама без администраторских права. Скенер директоријума аутоматски прилагођава број нити. Нечитљиве фасцикле се пријављују; симболичке везе и Windows спојне тачке се не прате.

## Docker у прегледачу

За NAS или кућни сервер, Docker слика покреће Clawback на серверу и преноси га у картицу прегледача. Мапирајте фасцикле које желите да прегледате испод `/data`. Из фасцикли за читање и писање можете брисати; фасцикле само за читање могу се прегледати, али се из њих никада ништа не брише.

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

Покрените `docker compose up -d`, па отворите `https://<server>:3001`. Упутство за подешавање (на енглеском): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Доприноси

Упутства за изградњу и кориснички приручник су на енглеском. Преводи се одржавају у Git-у; CI захтева потпуне каталоге и README датотеке проверене према актуелним енглеским изворима.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
