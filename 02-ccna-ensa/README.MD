# Track 02 — CCNA: Enterprise Networking, Security, and Automation (ENSA)

Indeks dokumentasi praktik mandiri jalur **Data Center IT Operations** (*Network Operations, Hardening & Edge Troubleshooting*) berbasis simulator **Cisco Packet Tracer `9.0.1.0858`**. Seluruh lab difokuskan pada infrastruktur IT (*vendor-neutral*, di luar lingkup kelistrikan/pendinginan berat gedung atau MEP).

← [Kembali ke Ringkasan Repositori Utama](../README.md)

## Kredensial Terkait

| Platform / Penerbit | Nama Program | Tanggal Terbit | ID / Kode Verifikasi | Hasil Resmi | Link Verifikasi |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Cisco Networking Academy / Universitas Pamulang | CCNA: Enterprise Networking, Security, and Automation (ENSA) | 21 Sep 2026 | `9bf87745-9e48-44b9-9c37-f6f7961cbd1c` | Class Grades `94.6%` *(nama pada PDF sertifikat: Agus N.)* | [Sertifikat NetAcad](https://www.netacad.com/recognitions/verify/9bf87745-9e48-44b9-9c37-f6f7961cbd1c) · [Badge Credly](https://www.credly.com/badges/7cfb1003-d182-4d60-b476-c80d88164b4b) |
| LPKKS Universitas Pamulang (FILKOM / Cisco) | Kredensial Mikro: Enterprise Networking, Security, and Automation (`70 JP`, 24–30 Agu 2026) | 30 Agu 2026 | No: `RIN-ENSA-26-0003-0474`<br/>Kode: `JIBXKH6NSNVPXQSN` | 14 Modul, seluruhnya Grade `A` (90–100) | [Verifikasi Kredensia](https://kredensia.id/verify/JIBXKH6NSNVPXQSN) |

## Daftar Lab (3/3 Selesai)

| Lab | Folder (*Case Sensitive*) | Fokus Teknis & Bukti Utama | Berkas Utama |
| :--- | :--- | :--- | :--- |
| **Lab 01** | [`lab01-dc-acl-vty-hardening/`](./lab01-dc-acl-vty-hardening/) | Segmentasi 3 zona (pengguna, server, manajemen/OOB), *Extended Access Control List* (`ACL-USER-IN`), pengamanan akses *Secure Shell* versi 2 (SSHv2) pada *Virtual Teletype* (`ACL-VTY-ADMIN`), penyisipan aturan *sequence number* `15` tanpa membongkar daftar (*zero-downtime edit*), serta verifikasi *hit counter* (8 perangkat, 5 gambar bukti). | [README](./lab01-dc-acl-vty-hardening/README.md) · [`.pkt`](./lab01-dc-acl-vty-hardening/lab01-dc-acl-vty.pkt) · [`cli-logs.txt`](./lab01-dc-acl-vty-hardening/cli-logs.txt) |
| **Lab 02** | [`lab02-dc-ospf-ops-monitoring/`](./lab02-dc-ospf-ops-monitoring/) | *Single-Area Open Shortest Path First* v2 (OSPFv2) Area `0` (*point-to-point* + *Designated Router* `R1-DC` / *Backup Designated Router* `R2-DC` + propagasi rute *default* `O*E2`), uji *failover* otomatis (`10.255.1.2` ke `10.255.2.2`, pulih `FULL` 10 detik), penemuan tetangga CDP/LLDP, sinkronisasi jam *Network Time Protocol* (NTP `stratum 2`), *Syslog* (13 entri), dan cadangan konfigurasi *Trivial File Transfer Protocol* (`DC-EDGE-confg`, `1285 bytes`) (6 perangkat, 3 gambar bukti). | [README](./lab02-dc-ospf-ops-monitoring/README.md) · [`.pkt`](./lab02-dc-ospf-ops-monitoring/lab02-dc-ospf-ops.pkt) · [`cli-logs.txt`](./lab02-dc-ospf-ops-monitoring/cli-logs.txt) |
| **Lab 03** | [`lab03-dc-edge-nat-incident/`](./lab03-dc-edge-nat-incident/) | *Static Network Address Translation* (Static NAT `10.30.10.10` ↔ `203.0.113.10`), *Port Address Translation* (PAT / *NAT Overload* `10.30.10.0/24` → `203.0.113.2`), simulasi gangguan salah konfigurasi (`INC-LAB03-NAT-01`), pemulihan layanan, dan *Root Cause Analysis* (RCA) (6 perangkat, 3 gambar bukti). | [README](./lab03-dc-edge-nat-incident/README.md) · [`.pkt`](./lab03-dc-edge-nat-incident/lab03-dc-edge-nat.pkt) · [`cli-logs.txt`](./lab03-dc-edge-nat-incident/cli-logs.txt) |

*(Keterangan singkat istilah: **OOB / Out-of-Band** = jalur manajemen terpisah dari trafik pengguna; **CDP/LLDP** = protokol pengenalan perangkat tetangga; **Syslog** = pencatatan log terpusat; **RCA** = laporan analisis akar penyebab gangguan.)*

## Ruang Lingkup & Batas Uji Track 02

* **Lingkungan Simulator (Bukan Produksi 24/7):** Seluruh 3 lab berjalan di *Cisco Packet Tracer `9.0.1.0858`*, memodelkan aspek operasional jaringan, penguatan akses, dan *troubleshooting* tepi Data Center — bukan arsitektur Data Center penuh.
* **Topik Teori ENSA di Luar Simulasi Packet Tracer:** Materi jaringan *Wide Area Network* (WAN) lawas, *Virtual Private Network* (VPN) / IPsec, *Quality of Service* (QoS — memerlukan *traffic generator* nyata), *Simple Network Management Protocol* (SNMP), serta virtualisasi/otomasi/REST API tidak disimulasikan di Packet Tracer agar validitas bukti tetap terjaga; praktik otomasi, Linux, dan cloud dialihkan ke lingkungan nyata pada tahap berikutnya.
* **Keterbatasan Arsitektur & Protokol Lab:**
  * **Lab 01:** pengujian web hanya memakai HTTP (*port* 80 tanpa enkripsi), bukan HTTPS; *switch* akses berjalan pada Layer 2 murni tanpa *Switched Virtual Interface* (SVI).
  * **Lab 02:** ketiadaan *First Hop Redundancy Protocol* (FHRP, misalnya HSRP) menjadikan `R1-DC` sebagai *Single Point of Failure* (SPOF — satu titik kegagalan) bagi *gateway* server pemantauan `SRV OPR` (`10.20.10.1`); layanan FTP bawaan simulator tidak digunakan.
  * **Lab 03:** alamat `203.0.113.0/24` dan `198.51.100.0/24` merupakan rentang IP dokumentasi standar **RFC 5737** (bukan IP publik produksi); pengujian web hanya HTTP; terdapat anomali penghitung `show ip nat statistics` pada Cisco Packet Tracer 9.0.1 yang dicatat terbuka pada laporan Lab 03.
* **Konvensi Penamaan (*Case Sensitive*):** nama folder dan berkas menggunakan huruf kecil *kebab-case* (subfolder gambar `images/` huruf kecil, `README.md` huruf kapital), dan nama *Access Control List* (`ACL-USER-IN`, `ACL-VTY-ADMIN`) bersifat peka huruf besar-kecil.

## Catatan Keamanan & Privasi

* Seluruh file `.pkt` adalah topologi buatan sendiri (tanpa `.pka` pihak ketiga dan tanpa file cadangan `.bak`).
* Kredensial perangkat bersifat *dummy* lokal dan disensor (`[REDACTED_LAB_PASSWORD]`).
* Dokumen internal (catatan belajar pribadi, email pada *Gradebook*, *path* direktori lokal, dan skor diagnostik awal) tidak disertakan di repositori publik.
