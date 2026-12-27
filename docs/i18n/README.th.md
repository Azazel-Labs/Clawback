<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· ไทย&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback แสดงว่าอะไรใช้พื้นที่ดิสก์ของคุณ โดยสแกนไดรฟ์หรือโฟลเดอร์และแสดงไฟล์เป็นสี่เหลี่ยมที่มีขนาดตามพื้นที่ที่ใช้ ซ้อนอยู่ภายในโฟลเดอร์ รองรับ Windows, macOS และ Linux ทั้งแอปเดสก์ท็อปและโหมดเทอร์มินัล

![Clawback](../images/desktop.png)

*ภาพหน้าจอใช้ไดรฟ์สาธิตที่มีในแอป ชื่อไฟล์และขนาดเป็นข้อมูลสมมติ*

## คุณสมบัติ

สำรวจโครงสร้างที่เรียงตามขนาดและสรุปตามชนิดไฟล์ ดับเบิลคลิกเพื่อขยาย และใช้ปุ่มย้อนกลับหรือ Escape เพื่อกลับ ใช้แผนที่ได้ระหว่างสแกน พร้อมหยุดชั่วคราว ทำต่อ และอัปเดตแบบเรียลไทม์ เปิดไฟล์ ดูคุณสมบัติ หรือย้ายไปถังขยะได้ และปิดการลบได้ มีชุดสีสิบชุด ปรับความหนาแน่นและวิธีคำนวณขนาดได้ พร้อมส่วนติดต่อ 31 ภาษา

![Clawback](../images/explore.png)

## การติดตั้ง

ดาวน์โหลดรุ่นล่าสุด บน Windows เรียกใช้ `clawback.exe` บน macOS ลาก `Clawback.app` ไปที่ Applications และบน Linux เรียกใช้ `clawback` จากนั้นเลือก **ไฟล์ → เปิดโฟลเดอร์** การติดตั้งจาก crates.io ต้องใช้ Rust 1.95 ขึ้นไป และใช้แบบอักษรจีน ญี่ปุ่น และเกาหลีของระบบ ส่วนรุ่นที่ดาวน์โหลดมีแบบอักษรเหล่านี้มาให้

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## เทอร์มินัล

คำสั่งด้านล่างเปิดแอปเดสก์ท็อป แผนที่เทอร์มินัลแบบโต้ตอบ และรายงานข้อความตามลำดับ เทอร์มินัลรองรับการนำทางและอัปเดตแบบเรียลไทม์ แต่ไม่รองรับการดำเนินการกับไฟล์ รายงานใช้ในสคริปต์ได้ด้วย

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## การสแกน

บน Windows โหมด Turbo อ่านทั้งโวลุ่ม NTFS ภายในเครื่องได้เร็วขึ้นผ่านกระบวนการช่วยแยกต่างหากที่อ่านอย่างเดียวและขออนุมัติ UAC โดยยังใช้การสแกนปกติได้ macOS อ่านข้อมูลเมตาเป็นชุดโดยไม่ต้องใช้สิทธิ์ผู้ดูแลระบบ ตัวสแกนไดเรกทอรีปรับจำนวนเธรดโดยอัตโนมัติ มีรายงานโฟลเดอร์ที่อ่านไม่ได้ และไม่ติดตามลิงก์สัญลักษณ์หรือจังก์ชันของ Windows

## Docker ในเบราว์เซอร์

สำหรับ NAS หรือเซิร์ฟเวอร์ที่บ้าน อิมเมจ Docker จะเรียกใช้ Clawback บนเซิร์ฟเวอร์และสตรีมไปยังแท็บเบราว์เซอร์ แมปโฟลเดอร์ที่ต้องการดูไว้ใต้ `/data` คุณลบได้จากโฟลเดอร์ที่แมปแบบอ่าน/เขียน ส่วนโฟลเดอร์แบบอ่านอย่างเดียวเรียกดูได้ แต่จะไม่มีการลบสิ่งใดออกจากโฟลเดอร์นั้น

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

เรียกใช้ `docker compose up -d` แล้วเปิด `https://<server>:3001` คู่มือการตั้งค่า (ภาษาอังกฤษ): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## การมีส่วนร่วม

คำแนะนำการบิลด์และคู่มือผู้ใช้เป็นภาษาอังกฤษ จัดการคำแปลใน Git โดย CI กำหนดให้แค็ตตาล็อกครบถ้วนและ README ผ่านการตรวจเทียบกับต้นฉบับภาษาอังกฤษปัจจุบัน

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
