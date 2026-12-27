<div align="center">

# <img src="../../assets/icons/clawback.svg" alt="" height="32" align="absmiddle"> Clawback

[![CI](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/Clawback/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/Clawback)](https://github.com/Azazel-Labs/Clawback/releases/latest)
[![crates.io](https://img.shields.io/crates/v/clawback.svg)](https://crates.io/crates/clawback)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#install)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· Tiếng&nbsp;Việt&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

Clawback cho biết những gì đang chiếm dung lượng đĩa. Ứng dụng quét ổ đĩa hoặc thư mục và hiển thị tệp dưới dạng hình chữ nhật có kích thước theo dung lượng sử dụng, nằm trong thư mục của chúng. Hỗ trợ Windows, macOS và Linux, với ứng dụng đồ họa và chế độ terminal.

![Clawback](../images/desktop.png)

*Ảnh chụp màn hình dùng ổ đĩa minh họa tích hợp sẵn; tên và kích thước tệp là giả định.*

## Tính năng

Khám phá cây sắp xếp theo kích thước và thống kê theo loại tệp. Nhấp đúp để phóng to, dùng Quay lại hoặc Escape để trở về. Bản đồ dùng được ngay khi đang quét, hỗ trợ tạm dừng, tiếp tục và cập nhật trực tiếp. Mở tệp, xem thuộc tính hoặc chuyển vào thùng rác; có thể tắt chức năng xóa. Mười bảng màu, điều chỉnh mật độ và cách tính kích thước, giao diện 31 ngôn ngữ.

![Clawback](../images/explore.png)

## Cài đặt

Tải bản phát hành mới nhất. Trên Windows chạy `clawback.exe`, trên macOS kéo `Clawback.app` vào Applications, trên Linux chạy `clawback`. Chọn **Tệp → Mở thư mục**. Cài từ crates.io yêu cầu Rust 1.95 trở lên và dùng phông chữ Trung, Nhật và Hàn của hệ thống; các bản tải sẵn có kèm những phông chữ này.

[GitHub Releases](https://github.com/Azazel-Labs/Clawback/releases/latest) · [crates.io](https://crates.io/crates/clawback)

```sh
cargo install clawback
```

## Terminal

Các lệnh dưới đây mở ứng dụng đồ họa, bản đồ terminal tương tác và báo cáo văn bản. Terminal hỗ trợ điều hướng và cập nhật trực tiếp nhưng không hỗ trợ thao tác tệp. Báo cáo cũng dùng được trong tập lệnh.

```sh
clawback
clawback --tui .
clawback --report --top 10 .
```

![Clawback](../images/terminal.png)

## Quét

Trên Windows, Turbo đọc toàn bộ ổ NTFS cục bộ nhanh hơn qua một tiến trình trợ giúp riêng chỉ đọc và yêu cầu chấp thuận UAC. Chế độ quét thường vẫn khả dụng. macOS đọc siêu dữ liệu theo lô mà không cần quyền quản trị. Bộ quét thư mục tự điều chỉnh số luồng. Các thư mục không đọc được sẽ được báo cáo; không đi theo liên kết tượng trưng hay junction của Windows.

## Docker trong trình duyệt

Với NAS hoặc máy chủ tại nhà, image Docker chạy Clawback trên máy chủ và truyền nó tới một thẻ trình duyệt. Ánh xạ các thư mục bạn muốn xem vào bên dưới `/data`. Bạn có thể xóa khỏi thư mục đọc/ghi; thư mục chỉ đọc có thể duyệt nhưng không bao giờ bị xóa gì.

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

Chạy `docker compose up -d`, rồi mở `https://<server>:3001`. Hướng dẫn thiết lập (tiếng Anh): [docs/docker.md](../docker.md)

![Clawback](../images/browser.png)

## Đóng góp

Hướng dẫn biên dịch và hướng dẫn sử dụng bằng tiếng Anh. Bản dịch được quản lý trong Git; CI yêu cầu danh mục đầy đủ và README đã được kiểm tra theo nguồn tiếng Anh hiện tại.

[docs/usage.md](../usage.md) · [docs/development.md](../development.md) · [docs/translations.md](../translations.md) · [docs/releases.md](../releases.md)

Copyright © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE).
