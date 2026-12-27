<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· Ελληνικά&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Το Clawback δείχνει τι καταλαμβάνει τον χώρο του δίσκου σας. Σαρώνει μια μονάδα δίσκου ή έναν φάκελο και εμφανίζει τα αρχεία ως ορθογώνια ανάλογα με τον χώρο τους, μέσα στους φακέλους τους. Λειτουργεί σε Windows, macOS και Linux, με γραφική εφαρμογή και λειτουργία τερματικού.

![Clawback](../images/desktop.png)

*Δεδομένα επίδειξης – φανταστικά αρχεία και μεγέθη*

## Δυνατότητες

Περιηγηθείτε στο δέντρο κατά μέγεθος και στην ανάλυση τύπων αρχείων. Κάντε διπλό κλικ για μεγέθυνση και επιστρέψτε με Πίσω ή Escape. Ο χάρτης λειτουργεί κατά τη σάρωση, με παύση, συνέχιση και ζωντανές ενημερώσεις. Ανοίξτε αρχεία, δείτε ιδιότητες ή μετακινήστε τα στον κάδο· η διαγραφή μπορεί να απενεργοποιηθεί. Δέκα παλέτες, ρυθμιζόμενη πυκνότητα και υπολογισμός μεγεθών, με διεπαφή σε 31 γλώσσες.

![Clawback](../images/explore.png)

## Εγκατάσταση

Κατεβάστε την τελευταία έκδοση. Στα Windows εκτελέστε `clawback.exe`, στο macOS σύρετε το `Clawback.app` στον φάκελο Εφαρμογές και στο Linux εκτελέστε `clawback`. Επιλέξτε **Αρχείο → Άνοιγμα φακέλου**. Η εγκατάσταση από το crates.io απαιτεί Rust 1.95 ή νεότερη και χρησιμοποιεί τις κινεζικές, ιαπωνικές και κορεατικές γραμματοσειρές του συστήματος· οι έτοιμες εκδόσεις τις περιλαμβάνουν.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Τερματικό

Οι παρακάτω εντολές ανοίγουν τη γραφική εφαρμογή, τον διαδραστικό χάρτη τερματικού και μια αναφορά κειμένου. Το τερματικό υποστηρίζει πλοήγηση και ζωντανές ενημερώσεις, αλλά όχι ενέργειες αρχείων. Οι αναφορές μπορούν να χρησιμοποιηθούν σε σενάρια (scripts).

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Σάρωση

Στα Windows, το Turbo διαβάζει ταχύτερα έναν ολόκληρο τοπικό τόμο NTFS μέσω ξεχωριστής βοηθητικής διεργασίας μόνο ανάγνωσης που ζητά έγκριση UAC. Η κανονική σάρωση παραμένει διαθέσιμη. Το macOS διαβάζει μεταδεδομένα σε ομάδες χωρίς δικαιώματα διαχειριστή. Η σάρωση φακέλων προσαρμόζει αυτόματα τα νήματα. Αναφέρονται οι μη αναγνώσιμοι φάκελοι· οι συμβολικές συνδέσεις και τα junction των Windows δεν ακολουθούνται.

## Docker στο πρόγραμμα περιήγησης

Για NAS ή οικιακό διακομιστή, η εικόνα Docker εκτελεί το Clawback στον διακομιστή και το μεταδίδει σε μια καρτέλα του προγράμματος περιήγησης. Προσαρτήστε τους φακέλους που θέλετε να δείτε κάτω από το `/data`. Μπορείτε να διαγράφετε από φακέλους ανάγνωσης/εγγραφής· οι φάκελοι μόνο για ανάγνωση εμφανίζονται, αλλά δεν διαγράφεται ποτέ τίποτα από αυτούς.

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

Εκτελέστε `docker compose up -d` και ανοίξτε το `https://<server>:3001`. Οδηγός ρύθμισης (στα αγγλικά): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Συνεισφορά

Οι οδηγίες μεταγλώττισης και ο οδηγός χρήσης είναι στα αγγλικά. Οι μεταφράσεις διατηρούνται στο Git· το CI απαιτεί πλήρεις καταλόγους μηνυμάτων και αρχεία README ελεγμένα σε σχέση με τις τρέχουσες αγγλικές πηγές.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
