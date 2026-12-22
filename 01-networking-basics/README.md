# Track 01 — Networking Basics

Dokumentasi praktik mandiri untuk jalur **Cisco Networking Academy — Networking Basics** sebagai bukti teknis fundamental jaringan pada operasional **Data Center IT**.

## Kredensial Terkait

| Item | Keterangan |
| :--- | :--- |
| **Program** | Cisco Networking Academy — Networking Basics (*student level credential*) |
| **Tanggal Selesai** | 18 Dec 2026 |
| **Hasil Asesmen** | Gradebook `578/600` (`96.33%`), Final Exam `98/100` |
| **Verifikasi** | [Sertifikat NetAcad](https://www.netacad.com/recognitions/verify/2ae46de3-503b-4dac-9280-4cf04cf6ff03) · [Badge Credly](https://www.credly.com/badges/3f1e4818-26b7-45b3-a3d6-56186e32da7c) |

## Daftar Lab

| Lab | Direktori | File Lab | Log CLI | Fokus Teknis | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Lab 01** | [lab01-segmented-ipv4](./lab01-segmented-ipv4/) | `lab01-build.pkt` | [`cli-logs.txt`](./lab01-segmented-ipv4/cli-logs.txt) | Segmentasi IPv4 (`/26` & `/28`), DHCP, DNS (`A`), HTTP, SSH v2, audit ARP/MAC | Selesai |
| **Lab 02** | [lab02-dns-gateway-outage](./lab02-dns-gateway-outage/) | `lab02-troubleshooting.pkt` | [`cli-logs.txt`](./lab02-dns-gateway-outage/cli-logs.txt) | Simulasi insiden gateway L3 + DNS L7, pembuktian *fault masking*, pemulihan berurutan | Selesai |
| **Lab 03** | [lab03-ipv6-dualstack](./lab03-ipv6-dualstack/) | `lab03-ipv6-mini.pkt` | [`cli-logs.txt`](./lab03-ipv6-dualstack/cli-logs.txt) | IPv6 *dual-stack*, Link-Local `FE80::1`, SLAAC, DNS `AAAA`, verifikasi neighbor & route | Selesai |

## Lingkungan & Catatan Keamanan

* **Simulator:** Cisco Packet Tracer `9.0.1.0858` (Windows).
* **Keamanan repositori publik:** Password lab disensor (`<REDACTED_LAB_PASSWORD>`), alamat email pribadi dan path direktori lokal tidak ditampilkan, serta seluruh file `.pkt` merupakan topologi buatan sendiri (tanpa `.bak` maupun `.pka`).

[← Kembali ke Portofolio Utama](../README.md)
