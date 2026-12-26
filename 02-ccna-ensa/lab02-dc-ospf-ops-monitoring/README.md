# Lab 02 — Data Center Single-Area OSPFv2, Failover & Operations Monitoring

## 1. Platform & Modul Referensi
* **Simulator:** Cisco Packet Tracer `9.0.1.0858`
* **Kurikulum Acuan:** Cisco Networking Academy — CCNA: Enterprise Networking, Security, and Automation (ENSA)
  * *Module 1–2:* Single-Area Open Shortest Path First version 2 (OSPFv2) Concepts & Configuration
  * *Module 10:* Network Management (CDP, LLDP, NTP, Syslog, File Maintenance via TFTP)

## 2. Tujuan Lab
1. Membangun *routing* dinamis *Single-Area OSPFv2* (Area 0) yang menggabungkan tautan *Point-to-Point* (P2P) dan segmen *Multiaccess* dengan pemilihan *Designated Router* (DR) serta *Backup Designated Router* (BDR).
2. Menyuntikkan rute *default* eksternal (`O*E2 0.0.0.0/0`) dari router tepi ke router internal.
3. Menguji *failover* (pengalihan jalur otomatis) dan pemulihan saat tautan utama diputus.
4. Mengoperasikan empat protokol pemantauan dan pemeliharaan harian Data Center IT:
   * *Cisco Discovery Protocol* (CDP) & *Link Layer Discovery Protocol* (LLDP) untuk pemetaan tetangga fisik.
   * *Network Time Protocol* (NTP) untuk sinkronisasi waktu antar perangkat.
   * *System Logging* (Syslog) untuk pengumpulan log terpusat.
   * *Trivial File Transfer Protocol* (TFTP) untuk pencadangan konfigurasi (`running-config`).

## 3. Topologi & Lingkungan Lab
*(Catatan penamaan: nama tampilan dan deskripsi interface menggunakan spasi bila didukung perangkat; nama folder dan file portofolio menggunakan huruf kecil / kebab-case karena repositori GitHub bersifat peka huruf besar-kecil.)*

![Topologi Lab 02](./images/topology.png)

| Perangkat | Model | Interface & Koneksi | Alamat IP / Mask / Gateway | Peran OSPF & Layanan |
| --- | --- | --- | --- | --- |
| `DC-EDGE` | Router 2911 | `Gig0/0` ↔ `R1-DC Gig0/0` *(Cross-Over)*<br>`Gig0/1` ↔ `R2-DC Gig0/0` *(Cross-Over)*<br>`Gig0/2` ↔ `PC-OPR Fa0` *(Cross-Over)* | `10.255.1.1/30`<br>`10.255.2.1/30`<br>`10.20.20.1/24` | Router ID `1.1.1.1`, `cost 10` di `Gig0/1`, `passive-interface Gig0/2`, injeksi `0.0.0.0/0` (`Null0`) |
| `R1-DC` | Router 2911 | `Gig0/0` ↔ `DC-EDGE Gig0/0` *(Cross-Over)*<br>`Gig0/1` ↔ `SW-OPR Fa0/1` *(Straight-Through)* | `10.255.1.2/30`<br>`10.20.10.1/24` | Router ID `2.2.2.2`, **DR** (`priority 100`) |
| `R2-DC` | Router 2911 | `Gig0/0` ↔ `DC-EDGE Gig0/1` *(Cross-Over)*<br>`Gig0/1` ↔ `SW-OPR Fa0/2` *(Straight-Through)* | `10.255.2.2/30`<br>`10.20.10.2/24` | Router ID `3.3.3.3`, **BDR** (`priority 50`), `cost 10` di `Gig0/0` |
| `SW-OPR` | Switch 2960-24TT | `Fa0/1`, `Fa0/2`, `Fa0/10` *(Straight-Through)* | Layer 2 (tanpa IP) | Segmen *multiaccess* operasional (`lldp run` aktif) |
| `SRV OPR` | Server-PT | `Fa0` ↔ `SW-OPR Fa0/10` *(Straight-Through)* | `10.20.10.10/24` (GW `10.20.10.1`) | Server NTP (`On`), Syslog (`On`), TFTP (`On`) |
| `PC-OPR` | PC-PT | `Fa0` ↔ `DC-EDGE Gig0/2` *(Cross-Over)* | `10.20.20.10/24` (GW `10.20.20.1`) | Host uji `tracert` (*failover* & pemulihan) |

## 4. Langkah Eksekusi (Ringkas)
1. Merakit 6 perangkat dengan 12 indikator hijau (3 kabel *Copper Cross-Over* antar-router/PC dan 3 kabel *Copper Straight-Through* ke `SW-OPR`).
2. Mengaktifkan layanan NTP, Syslog, dan TFTP pada `SRV OPR`, lalu memberi alamat IP statis pada `SRV OPR` dan `PC-OPR`.
3. Menerapkan konfigurasi dasar, `lldp run`, `service timestamps log datetime msec`, `ntp server 10.20.10.10`, `logging 10.20.10.10`, dan `router ospf 1` (`auto-cost reference-bandwidth 1000`) berurutan pada `SW-OPR`, `R1-DC`, `R2-DC`, lalu `DC-EDGE`.
4. Memverifikasi *adjacency* (ketetanggaan) OSPFv2, tabel deteksi CDP/LLDP, serta jalur `tracert` awal.
5. Melakukan uji *failover* dengan `shutdown` pada `DC-EDGE GigabitEthernet0/0`, memverifikasi `tracert` pindah ke `R2-DC`, lalu `no shutdown` dan memverifikasi pemulihan ke `R1-DC`.
6. Menambahkan rute *default* statis (`ip route 0.0.0.0 0.0.0.0 Null0`) dan `default-information originate` pada `DC-EDGE`, lalu memverifikasi `O*E2`, status NTP (`stratum 2`), log Syslog, dan pencadangan TFTP (`copy running-config tftp:`).

## 5. Bukti Eksekusi
* File topologi Packet Tracer: [`./lab02-dc-ospf-ops.pkt`](./lab02-dc-ospf-ops.pkt)
* Log Command Line Interface (CLI) tersanitasi: [`./cli-logs.txt`](./cli-logs.txt)
* Topologi akhir (12 indikator hijau): [`./images/topology.png`](./images/topology.png)
* Tangkapan layar server Syslog (13 entri): [`./images/syslog.png`](./images/syslog.png)
* Tangkapan layar server TFTP (`DC-EDGE-confg`): [`./images/tftp.png`](./images/tftp.png)

![Syslog Server SRV OPR](./images/syslog.png)

![TFTP Backup DC-EDGE-confg](./images/tftp.png)

## 6. Kendala Simulator & Penyelesaian
| Gejala / Kendala | Penyebab | Tindakan Penyelesaian |
| --- | --- | --- |
| `default-information originate always` ditolak (`% Invalid input`) | Kata kunci `always` tidak didukung pada Cisco Packet Tracer `9.0.1` | Membuat rute *default* tiruan `ip route 0.0.0.0 0.0.0.0 Null0` lalu menjalankan `default-information originate` tanpa `always`; rute `O*E2 0.0.0.0/0` berhasil muncul di `R1-DC`. |
| `logging trap informational` ditolak (`% Invalid input`) | Perintah pembatasan level log Syslog tidak didukung pada simulator ini | Tetap memakai `logging 10.20.10.10`; pesan tetap masuk ke `SRV OPR` (13 entri tercatat). |
| Awalnya `show ntp status` masih `stratum 16` | Waktu *polling* sinkronisasi NTP belum selesai saat pemeriksaan pertama | Menunggu siklus pembaruan berikutnya dan memeriksa ulang; status berubah menjadi `synchronized, stratum 2` (offset `0.00 msec`). |
| Baris Syslog 1–4 bertanggal `03.01.1993` | Kejadian *boot* dan OSPF awal terjadi sebelum jam tersinkronisasi ke server NTP | Terverifikasi otomatis berubah ke `12.24.2026` (baris 5–13) setelah NTP tersinkronisasi. |

## 7. Hasil Verifikasi & Batas Uji

### Hasil Teruji
| Skenario Uji | Hasil Terverifikasi |
| --- | --- |
| Peran OSPFv2 & P2P | `R1-DC` = **DR** (`priority 100`), `R2-DC` = **BDR** (`priority 50`), link `DC-EDGE` ↔ `R1-DC`/`R2-DC` = `FULL/-` (P2P). |
| Distribusi Rute & `O*E2` | `DC-EDGE`: `O 10.20.10.0 [110/11]`; `R1-DC`: `O 10.20.20.0 [110/11]`, `O 10.255.2.0 [110/11]`, **`O*E2 0.0.0.0/0 [110/1]`** via `10.255.1.1`. |
| CDP & LLDP (`DC-EDGE`) | Keduanya mendeteksi `R1-DC` (`Gig0/0`) dan `R2-DC` (`Gig0/1`). |
| *Failover* & Pemulihan | Awal via `10.255.1.2` (`R1-DC`) → saat `Gig0/0` `shutdown` (`02:50:23`), pindah ke `10.255.2.2` (`R2-DC`, paket 1 hop 2 `*`) → setelah `no shutdown` (`02:51:16`), OSPF kembali `FULL` dalam 10 detik (`02:51:26`), `tracert` kembali via `10.255.1.2` (`0 ms`). |
| Sinkronisasi NTP (`DC-EDGE`) | `Clock is synchronized, stratum 2, reference is 10.20.10.10`, `clock offset 0.00 msec`, `root dispersion 10.03 msec`, `loopfilter 'CTRL'`. |
| Syslog Terpusat (`SRV OPR`) | `Service: On`, menangkap **13 baris** log; baris 10 & 13 menampilkan `%SYS-5-CONFIG_I: Configured from ...`. IP sumber log `DC-EDGE` berpindah dari `10.255.2.1` (`Gig0/1` saat jalur transisi) kembali ke `10.255.1.1` (`Gig0/0` di baris 13, `02:59:54.990 AM`). |
| Pencadangan TFTP | `DC-EDGE-confg` (**`1285 bytes`**) berhasil tersimpan ke `10.20.10.10` (`[OK]`). |

### Batas Uji
1. **Keterbatasan GUI Syslog Packet Tracer:** 11 dari 13 entri di kolom `Message` terpotong menjadi `...` oleh simulator sehingga teks lengkap pesan pada baris tersebut tidak dapat diverifikasi di layar `SRV OPR`.
2. **Label Zona Waktu:** `show clock` menampilkan waktu lokal host dengan label `UTC` karena perintah `clock timezone` tidak dikonfigurasi.
3. **Rute `Null0`:** Rute *default* diarahkan ke antarmuka buangan virtual `Null0` karena tidak terdapat router penyedia layanan internet (ISP) asli dalam topologi.
4. **Layanan Bawaan Server:** Layanan *File Transfer Protocol* (FTP) pada `SRV OPR` berstatus `On` secara bawaan simulator dengan akun standar lab dan tidak digunakan maupun dimodifikasi pada skenario ini.
5. **Verifikasi *Cost* Interface:** Perintah `show ip ospf interface` belum dieksekusi untuk membuktikan secara langsung sumber nilai *cost* `10` yang membentuk total metrik `[110/11]` (nilai `110` = *Administrative Distance* OSPF).
6. **Tanpa Hardening/Autentikasi:** Lab ini berfokus pada *routing*, *failover*, dan pemantauan; tidak mencakup autentikasi OSPFv2/NTP, SSH, maupun *Access Control List* (ACL) (sudah dicakup terpisah pada Lab 01).

## 8. Pelajaran Utama
* Memisahkan tautan antar-router sebagai `point-to-point` menghilangkan pemilihan DR/BDR yang tidak diperlukan, sedangkan pengaturan `priority` eksplisit mengendalikan peran DR/BDR di segmen *multiaccess*.
* Penyelarasan jam dengan NTP krusial sebelum menyelidiki insiden melalui Syslog: tanpa NTP, urutan kejadian pada *log* tercatat di tahun bawaan perangkat (`1993`) sehingga menyulitkan korelasi lintas perangkat.
* Perubahan IP sumber Syslog (`10.255.2.1` → `10.255.1.1`) membuktikan secara nyata bahwa tanpa pengaturan `logging source-interface` khusus (misalnya antarmuka *loopback*), alamat pengirim *log* berubah mengikuti jalur keluar *routing*.