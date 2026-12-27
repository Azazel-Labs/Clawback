<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· Türkçe&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback, disk alanınızı nelerin kullandığını gösterir. Bir sürücüyü veya klasörü tarar ve dosyaları, klasörlerinin içinde kapladıkları alanla orantılı dikdörtgenlerle gösterir. Windows, macOS ve Linux için masaüstü uygulaması ve terminal modu sunar.

![Clawback](../images/desktop.png)

*Ekran görüntülerinde yerleşik bir demo sürücüsü kullanılmıştır; dosya adları ve boyutları kurgusaldır.*

## Özellikler

Boyuta göre sıralanmış ağacı ve dosya türü dağılımını inceleyin. Yakınlaştırmak için çift tıklayın, dönmek için Geri veya Escape kullanın. Harita tarama sırasında kullanılabilir; duraklatma, sürdürme ve canlı güncellemeler desteklenir. Dosyaları açın, özelliklerini görün veya çöp kutusuna taşıyın; silme devre dışı bırakılabilir. On renk paleti, ayarlanabilir yoğunluk ve boyut hesaplama, 31 dilde arayüz.

![Clawback](../images/explore.png)

## Kurulum

En son sürümü indirin. Windows'ta `clawback.exe` çalıştırın, macOS'ta `Clawback.app` uygulamasını Applications klasörüne sürükleyin, Linux'ta `clawback` çalıştırın. **Dosya → Klasör aç** seçeneğini kullanın. crates.io üzerinden kurulum Rust 1.95 veya yenisini gerektirir ve sistemdeki Çince, Japonca ve Korece yazı tiplerini kullanır; indirilebilir sürümler bunları içerir.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminal

Aşağıdaki komutlar masaüstü uygulamasını, etkileşimli terminal haritasını ve metin raporunu açar. Terminal, gezinmeyi ve canlı güncellemeleri destekler ancak dosya işlemlerini desteklemez. Raporlar betiklerde de kullanılabilir.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Tarama

Windows'ta Turbo, UAC onayı isteyen ayrı ve salt okunur bir yardımcı işlemle yerel NTFS biriminin tamamını daha hızlı okur. Normal tarama kullanılabilir durumda kalır. macOS, yönetici yetkisi olmadan meta verileri toplu okur. Dizin tarayıcısı iş parçacığı sayısını otomatik ayarlar. Okunamayan klasörler bildirilir; sembolik bağlantılar ve Windows birleşim noktaları izlenmez.

## Tarayıcıda Docker

Bir NAS veya ev sunucusu için Docker imajı Clawback’i sunucuda çalıştırır ve bir tarayıcı sekmesine aktarır. Görmek istediğiniz klasörleri `/data` altına bağlayın. Okuma/yazma ile bağlanan klasörlerden silebilirsiniz; salt okunur klasörlere göz atılabilir, ancak onlardan hiçbir şey silinmez.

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

`docker compose up -d` komutunu çalıştırın, ardından `https://<server>:3001` adresini açın. Kurulum kılavuzu (İngilizce): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Katkıda bulunma

Derleme yönergeleri ve kullanıcı kılavuzu İngilizcedir. Çeviriler Git'te tutulur; CI, eksiksiz kataloglar ve güncel İngilizce kaynaklarla karşılaştırılarak incelenmiş README dosyaları gerektirir.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
