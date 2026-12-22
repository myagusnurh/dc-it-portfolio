# 01 — Networking Basics

Dokumentasi praktik mandiri pendukung sertifikasi **Networking Basics** (Cisco Networking Academy, `18 Dec 2026`) — Cert ID `2ae46de3-503b-4dac-9280-4cf04cf6ff03` · Gradebook `96.33%` (578/600), Final Exam `98/100` · [Badge Credly](https://www.credly.com/badges/3f1e4818-26b7-45b3-a3d6-56186e32da7c).

## Daftar Lab

| Lab | Fokus Teknis | Bukti File | Laporan |
| :--- | :--- | :--- | :--- |
| **Lab 01** | Segmentasi IPv4 `/26` (`USER LAN`) & `/28` (`SERVER ZONE`), DHCP, DNS (`A` record), HTTP/HTTPS, SSHv2, audit ARP & MAC table | `lab01-build.pkt`, 2 PNG | [`lab01-segmented-ipv4/README.md`](./lab01-segmented-ipv4/README.md) |
| **Lab 02** | *Double-fault incident* (`Gig0/1` shutdown L3 + DNS Off L7), isolasi *fault masking*, RCA & pemulihan | `lab02-troubleshooting.pkt`, `cli-logs.txt`, 1 PNG | [`lab02-dns-gateway-outage/README.md`](./lab02-dns-gateway-outage/README.md) |
| **Lab 03** | IPv6 dual-stack (`2001:db8::/32` RFC 3849), Link-Local `FE80::1`, SLAAC, `AAAA` record, error CLI nyata | `lab03-ipv6-mini.pkt`, `cli-logs.txt`, 2 PNG | [`lab03-ipv6-dualstack/README.md`](./lab03-ipv6-dualstack/README.md) |

## Catatan Keamanan

- Seluruh file `.pkt` dibuat dari nol (tanpa `.bak` / `.pka`).
- Password lab dummy disensor (`<REDACTED_LAB_PASSWORD>`); tanpa email pribadi maupun path folder lokal.
- Log CLI mentah (`cli-logs.txt`) tersedia di Lab 02 dan Lab 03; untuk Lab 01 belum disertakan.

[← Kembali ke Beranda Portofolio](../README.md)
