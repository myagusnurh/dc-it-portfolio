# Data Center IT Portfolio

Dokumentasi praktik mandiri, laporan *troubleshooting*, dan bukti verifikasi kredensial untuk jalur **Data Center IT Operations** (*vendor-neutral*, *entry-level*). Ruang lingkup difokuskan pada infrastruktur IT (jaringan, layanan server, sistem operasi, otomasi/virtualisasi/cloud dasar, dan dokumentasi operasional), di luar lingkup MEP/fasilitas gedung.

## Peta Repositori

| Folder | Fokus Teknis | Status |
| :--- | :--- | :--- |
| [`01-networking-basics/`](./01-networking-basics/) | Segmentasi IPv4, DHCP, DNS, HTTP, SSH v2, *layered troubleshooting*, IPv6 *dual-stack* & SLAAC (Cisco Packet Tracer `9.0.1.0858`) | Selesai (3/3 Lab) |
| [`02-ccna-ensa/`](./02-ccna-ensa/) | Penguatan jaringan (*Extended ACL* & *VTY SSH*), *single-area OSPFv2 failover* & pemantauan (CDP/LLDP, NTP, Syslog, TFTP), serta *Static NAT*, *PAT*, & *break-fix* router tepi (Cisco Packet Tracer `9.0.1.0858`, skala simulator) | Selesai (3/3 Lab) |

## Kredensial & Sertifikat

| Platform / Penerbit | Nama Program | Tanggal Terbit | ID / Kode Verifikasi | Hasil Resmi | Link Verifikasi |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Cisco Networking Academy | Networking Basics (*student level credential*) | 18 Dec 2026 | `2ae46de3-503b-4dac-9280-4cf04cf6ff03` | Gradebook `96.33%` (578/600), Final Exam `98/100` | [Sertifikat NetAcad](https://www.netacad.com/recognitions/verify/2ae46de3-503b-4dac-9280-4cf04cf6ff03) · [Badge Credly](https://www.credly.com/badges/3f1e4818-26b7-45b3-a3d6-56186e32da7c) |
| Cisco Networking Academy / Universitas Pamulang | CCNA: Enterprise Networking, Security, and Automation (ENSA) | 21 Sep 2026 | `9bf87745-9e48-44b9-9c37-f6f7961cbd1c` | Class Grades `94.6%` *(nama pada PDF sertifikat: Agus N.)* | [Sertifikat NetAcad](https://www.netacad.com/recognitions/verify/9bf87745-9e48-44b9-9c37-f6f7961cbd1c) · [Badge Credly](https://www.credly.com/badges/7cfb1003-d182-4d60-b476-c80d88164b4b) |
| LPKKS Universitas Pamulang (FILKOM / Cisco) | Kredensial Mikro: Enterprise Networking, Security, and Automation (70 JP) | 30 Agu 2026 | No: `RIN-ENSA-26-0003-0474`<br/>Kode: `JIBXKH6NSNVPXQSN` | 14 Modul, seluruhnya Grade `A` (90–100) | [Verifikasi Kredensia](https://kredensia.id/verify/JIBXKH6NSNVPXQSN) |

## Catatan Keamanan & Privasi

- Seluruh file `.pkt` adalah topologi buatan sendiri (tanpa file `.pka` pihak ketiga dan tanpa file cadangan `.bak`).
- Kredensial perangkat pada dokumentasi lab bersifat *dummy* lokal tertutup dan disensor (`[REDACTED_LAB_PASSWORD]`).
- Data pribadi (seperti email pada *Gradebook* maupun *path* direktori lokal) tidak disertakan di repositori publik.
- Seluruh lab pada Track 01–02 berjalan pada lingkungan simulator (*Cisco Packet Tracer*), terpisah dari lingkungan produksi 24/7.
