<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· Українська&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback показує, що займає місце на диску. Він сканує диск або теку та відображає файли прямокутниками, площа яких відповідає зайнятому місцю, усередині їхніх тек. Працює у Windows, macOS і Linux, із графічним інтерфейсом та режимом термінала.

![Clawback](../images/desktop.png)

*На знімках екрана показано вбудований демонстраційний диск; назви та розміри файлів вигадані.*

## Можливості

Переглядайте дерево за розміром і розподіл за типами файлів. Подвійне клацання наближає, Назад або Escape повертає. Карта працює під час сканування, з паузою, продовженням і оновленнями наживо. Відкривайте файли, переглядайте властивості або переміщуйте їх до кошика; видалення можна вимкнути. Десять палітр, налаштування щільності й обчислення розмірів, інтерфейс 31 мовою.

![Clawback](../images/explore.png)

## Встановлення

Завантажте найновіший випуск. У Windows запустіть `clawback.exe`, у macOS перетягніть `Clawback.app` до Applications, у Linux запустіть `clawback`. Виберіть **Файл → Відкрити теку**. Встановлення з crates.io потребує Rust 1.95 або новішого та використовує системні китайські, японські й корейські шрифти; готові випуски містять власні.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Термінал

Наведені нижче команди запускають графічну програму, інтерактивну карту в терміналі та текстовий звіт. Термінал підтримує навігацію й оновлення наживо, але не дії з файлами. Звіти працюють також у скриптах.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Сканування

У Windows Turbo швидше читає весь локальний том NTFS через окремий допоміжний процес лише для читання, який запитує згоду UAC. Звичайне сканування залишається доступним. macOS читає метадані пакетами без прав адміністратора. Сканер каталогів автоматично регулює кількість потоків. Недоступні теки перелічуються; символічні посилання й точки з'єднання Windows не відстежуються.

## Docker у браузері

На NAS чи домашньому сервері образ Docker запускає Clawback на сервері й транслює його у вкладку браузера. Підключіть потрібні теки всередині `/data`. З тек із доступом на читання й запис можна видаляти; теки лише для читання можна переглядати, але з них нічого не видаляється.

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

Виконайте `docker compose up -d`, а тоді відкрийте `https://<server>:3001`. Посібник із налаштування (англійською): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Участь

Інструкції зі збирання та посібник користувача доступні англійською. Переклади зберігаються в Git; CI вимагає повних каталогів і README, перевірених за поточними англійськими джерелами.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
