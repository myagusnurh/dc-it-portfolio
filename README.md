# Data Center IT Portfolio

Dokumentasi praktik mandiri, laporan *troubleshooting*, log CLI mentah, dan bukti verifikasi kredensial jalur karier **Data Center Operations (IT)** — fokus pada *networking*, layanan server dasar, dan dokumentasi teknis operasional (di luar lingkup MEP/fasilitas gedung).

> **Catatan keamanan:** Seluruh password lab (`<REDACTED_LAB_PASSWORD>`), alamat email pribadi, dan *local filesystem path* telah disensor dari repositori publik ini. File `.pkt` yang disertakan adalah topologi buatan sendiri (tanpa file cadangan `.bak` maupun `.pka` berhak cipta).

---

## Ringkasan Kredensial

| Platform / Penerbit | Program | Tanggal Selesai | Skor / Catatan | Verifikasi |
| :--- | :--- | :--- | :--- | :--- |
| Cisco Networking Academy | **Networking Basics** (*student level credential*) | 18 Dec 2026 | Gradebook `96.33%` (578/600), Final Exam `98/100` | [Sertifikat](https://www.netacad.com/recognitions/verify/2ae46de3-503b-4dac-9280-4cf04cf6ff03) · [Badge Credly](https://www.credly.com/badges/3f1e4818-26b7-45b3-a3d6-56186e32da7c) |
| Cisco Networking Academy | **CCNA: Enterprise Networking, Security, and Automation (ENSA)** | 21 Sep 2026 | Gradebook `94.6%` | [Sertifikat](https://www.netacad.com/recognitions/verify/9bf87745-9e48-44b9-9c37-f6f7961cbd1c) · [Badge Credly](https://www.credly.com/badges/7cfb1003-d182-4d60-b476-c80d88164b4b) |
| LPKKS UNPAM (FILKOM / Cisco) | **Kredensial Mikro: ENSA** (`RIN-ENSA-26-0003-0474`) | 30 Agu 2026 | 70 JP / 14 modul Grade A | [Verifikasi Kredensia](https://kredensia.id/verify/JIBXKH6NSNVPXQSN) |

---

## Daftar Track & Lab

| Track | Lab | Fokus Teknis | Artefak | Status |
| :--- | :--- | :--- | :--- | :--- |
| [01-networking-basics](./01-networking-basics/) | [Lab 01 — Segmented IPv4 Network](./01-networking-basics/lab01-segmented-ipv4/) | Subnetting `/26` & `/28`, DHCP, DNS (`A` record), HTTP, SSH v2, audit ARP & MAC | `.pkt`, `cli-logs.txt`, `images/` | Selesai |
| [01-networking-basics](./01-networking-basics/) | [Lab 02 — DNS & Gateway Outage](./01-networking-basics/lab02-dns-gateway-outage/) | Isolasi gangguan L3 vs L7 (*fault masking*), RCA & pemulihan | `.pkt`, `cli-logs.txt`, `images/` | Selesai |
| [01-networking-basics](./01-networking-basics/) | [Lab 03 — IPv6 Dual-Stack & SLAAC](./01-networking-basics/lab03-ipv6-dualstack/) | IPv6 unicast routing, Link-Local GW, SLAAC, DNS `AAAA` record | `.pkt`, `cli-logs.txt`, `images/` | Selesai |

---

## Lingkungan Praktik

* **Simulator:** Cisco Packet Tracer Version `9.0.1.0858` (Windows)
* **Perangkat:** Router Cisco `2911`, Switch Cisco `2960`, `Server-PT`, `PC-PT`
* **Dokumentasi:** Markdown + diagram Mermaid + log CLI mentah (`cli-logs.txt`) + tangkapan layar verifikasi

---

**Pemilik:** Agus Nurhidayatullah — *Data Center IT Track*
