<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· Русский&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback показывает, чем занято место на диске. Он сканирует диск или папку и отображает файлы прямоугольниками, площадь которых соответствует занимаемому месту, внутри их папок. Работает в Windows, macOS и Linux, с графическим интерфейсом и режимом терминала.

![Clawback](../images/desktop.png)

*На снимках экрана показан встроенный демонстрационный диск; имена и размеры файлов вымышлены.*

## Возможности

Просматривайте дерево по размеру и сводку по типам файлов. Двойной щелчок приближает, Назад или Escape возвращает. Карта доступна во время сканирования; есть пауза, продолжение и обновления в реальном времени. Открывайте файлы, смотрите свойства или перемещайте их в корзину; удаление можно отключить. Десять палитр, настройка плотности и подсчёта размеров, интерфейс на 31 языке.

![Clawback](../images/explore.png)

## Установка

Скачайте последний выпуск. В Windows запустите `clawback.exe`, в macOS перетащите `Clawback.app` в Applications, в Linux запустите `clawback`. Выберите **Файл → Открыть папку**. Установка из crates.io требует Rust 1.95 или новее и использует системные китайские, японские и корейские шрифты; готовые сборки содержат собственные.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Терминал

Команды ниже запускают графическое приложение, интерактивную карту в терминале и текстовый отчёт. Терминал поддерживает навигацию и обновления в реальном времени, но не действия с файлами. Отчёты работают и в скриптах.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Сканирование

В Windows Turbo быстрее читает весь локальный том NTFS через отдельный вспомогательный процесс только для чтения, запрашивающий согласие UAC. Обычное сканирование остаётся доступным. macOS читает метаданные пакетами без прав администратора. Сканер каталогов автоматически регулирует число потоков. Недоступные папки перечисляются; символические ссылки и точки соединения Windows не прослеживаются.

## Docker в браузере

На NAS или домашнем сервере Docker-образ запускает Clawback на сервере и транслирует его во вкладку браузера. Подключите нужные папки внутри `/data`. Из папок с доступом на чтение и запись можно удалять; папки только для чтения можно просматривать, но из них ничего не удаляется.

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

Выполните `docker compose up -d`, затем откройте `https://<server>:3001`. Руководство по настройке (на английском): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Участие

Инструкции по сборке и руководство пользователя доступны на английском. Переводы хранятся в Git; CI требует полных каталогов и README, проверенных по текущим английским исходникам.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
