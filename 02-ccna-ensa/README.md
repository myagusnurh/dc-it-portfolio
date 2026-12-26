# Lab 01 — Data Center Zone Segmentation, ACL, & VTY Hardening

## 1. Platform & Modul Referensi

- **Simulator:** Cisco Packet Tracer `9.0.1.0858`
- **Kurikulum Acuan:** Cisco Networking Academy — CCNA: Enterprise Networking, Security, and Automation (ENSA)
  - _Module 4–5:_ Access Control List (ACL) Concepts & ACLs for IPv4 Configuration
  - Penguatan akses jarak jauh perangkat menggunakan _Secure Shell_ versi 2 (SSHv2) dan _Virtual Teletype_ (VTY)

## 2. Tujuan Lab

1. Memisahkan jaringan Data Center menjadi tiga zona: _User Zone_ (`10.10.10.0/26`), _Server Zone_ (`10.10.20.0/28`), dan _Management / Out-of-Band Zone_ (`10.10.30.0/28`).
2. Menerapkan _Extended Access Control List_ (`ACL-USER-IN`) pada arah masuk `GigabitEthernet0/0` untuk mengizinkan hanya _Hypertext Transfer Protocol_ (HTTP) ke `SRV WEB` dan memblokir akses ke `SRV DB` serta zona manajemen.
3. Membatasi akses baris perintah jarak jauh VTY dengan _Standard Access Control List_ (`ACL-VTY-ADMIN`) agar SSHv2 hanya diterima dari _Jump Host_ `PC ADMIN` (`10.10.30.10`), sekaligus mengunci `transport input ssh`.
4. Menguji penyisipan aturan _sequence number_ `15` (_zero-downtime edit_) untuk membuka _Internet Control Message Protocol_ (ICMP) `echo` menuju `SRV WEB` tanpa menghapus daftar aturan.

## 3. Topologi & Lingkungan Lab

_(Catatan penamaan: label kanvas menggunakan spasi sesuai dukungan simulator, sedangkan nama perangkat di dalam CLI menggunakan tanda hubung karena Cisco IOS menolak spasi. Nama daftar aturan `ACL-USER-IN` dan `ACL-VTY-ADMIN`, folder `images/`, serta file `README.md` bersifat peka huruf besar-kecil / case sensitive.)_

![Topologi Lab 01](./images/topology.png)

| Nama CLI (_Label Kanvas_) | Model              | Interface & Koneksi (_Copper Straight-Through_)                                          | Alamat IP / Mask / Gateway                            | Peran                                                                   |
| ------------------------- | ------------------ | ---------------------------------------------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------------------------- |
| `DC-GW` (_DC GW_)         | Router `2911`      | `Gig0/0` ↔ `SW-USER Fa0/24`<br>`Gig0/1` ↔ `SW-SRV Fa0/24`<br>`Gig0/2` ↔ `SW-MGMT Fa0/24` | `10.10.10.1/26`<br>`10.10.20.1/28`<br>`10.10.30.1/28` | Gateway 3 zona, SSHv2 (RSA `1024` bit), `ACL-USER-IN` & `ACL-VTY-ADMIN` |
| `SW-USER` (_SW USER_)     | Switch `2960-24TT` | `Fa0/24` ↔ `DC-GW Gig0/0`<br>`Fa0/1` ↔ `PC CLIENT Fa0`                                   | Layer 2 (tanpa IP)                                    | Switch akses _User Zone_ (`Vlan1 shutdown`)                             |
| `SW-SRV` (_SW SRV_)       | Switch `2960-24TT` | `Fa0/24` ↔ `DC-GW Gig0/1`<br>`Fa0/1` ↔ `SRV WEB Fa0`<br>`Fa0/2` ↔ `SRV DB Fa0`           | Layer 2 (tanpa IP)                                    | Switch akses _Server Zone_ (`Vlan1 shutdown`)                           |
| `SW-MGMT` (_SW MGMT_)     | Switch `2960-24TT` | `Fa0/24` ↔ `DC-GW Gig0/2`<br>`Fa0/1` ↔ `PC ADMIN Fa0`                                    | Layer 2 (tanpa IP)                                    | Switch akses _Management Zone_ (`Vlan1 shutdown`)                       |
| `PC CLIENT`               | `PC-PT`            | `Fa0` ↔ `SW-USER Fa0/1`                                                                  | `10.10.10.10/26` (GW `10.10.10.1`)                    | Host uji dari zona pengguna                                             |
| `SRV WEB`                 | `Server-PT`        | `Fa0` ↔ `SW-SRV Fa0/1`                                                                   | `10.10.20.10/28` (GW `10.10.20.1`)                    | Web server uji (`HTTP On`: `Lab01 Data Center Web`)                     |
| `SRV DB`                  | `Server-PT`        | `Fa0` ↔ `SW-SRV Fa0/2`                                                                   | `10.10.20.11/28` (GW `10.10.20.1`)                    | Database server uji (`HTTP On`: `Lab01 Data Center Database`)           |
| `PC ADMIN`                | `PC-PT`            | `Fa0` ↔ `SW-MGMT Fa0/1`                                                                  | `10.10.30.10/28` (GW `10.10.30.1`)                    | _Jump Host_ administrator di zona manajemen                             |

## 4. Langkah Eksekusi (Ringkas)

1. Memasang 8 perangkat dan menyambungkan 7 kabel _Copper Straight-Through_ (14 indikator hijau).
2. Mengatur alamat IPv4 statis pada `PC CLIENT`, `SRV WEB`, `SRV DB`, dan `PC ADMIN`, serta mengaktifkan layanan HTTP pada `SRV WEB` dan `SRV DB` untuk uji _before/after_.
3. Menerapkan konfigurasi dasar dan deskripsi port pada `SW-USER`, `SW-SRV`, dan `SW-MGMT` (Layer 2 murni).
4. Mengonfigurasi 3 antarmuka gateway, `service password-encryption`, `ip domain-name dc.local`, kredensial lokal (disensor `[REDACTED_LAB_PASSWORD]` pada log publik), kunci _Rivest-Shamir-Adleman_ (RSA) `1024` bit, `ip ssh version 2`, serta `line vty 0 4` (`login local`, `transport input ssh`) pada `DC-GW`.
5. Menjalankan pengujian konektivitas awal (_Before ACL_) dari `PC CLIENT`.
6. Memasang `ACL-VTY-ADMIN` (`access-class ACL-VTY-ADMIN in` pada `line vty 0 4`) dan `ACL-USER-IN` (`ip access-group ACL-USER-IN in` pada `GigabitEthernet0/0`), lalu menjalankan pengujian pasca-penerapan (_After ACL_).
7. Menyisipkan aturan _sequence number_ `15` (`permit icmp 10.10.10.0 0.0.0.63 host 10.10.20.10 echo`) pada `ACL-USER-IN`, memverifikasi ulang `ping` serta _hit counter_ `show access-lists`, dan menyimpan konfigurasi (`copy running-config startup-config`).

## 5. Bukti Eksekusi

- File topologi Packet Tracer: [`./lab01-dc-acl-vty.pkt`](./lab01-dc-acl-vty.pkt)
- Log _Command Line Interface_ (CLI) tersanitasi: [`./cli-logs.txt`](./cli-logs.txt)
- Topologi akhir (8 perangkat, 14 indikator hijau): [`./images/topology.png`](./images/topology.png)
- Akses HTTP `SRV WEB` tetap berhasil pasca-ACL: [`./images/browser-web-ok.png`](./images/browser-web-ok.png)
- Akses HTTP `SRV DB` sebelum ACL: [`./images/browser-db-before.png`](./images/browser-db-before.png)
- Akses HTTP `SRV DB` diblokir pasca-ACL (`Request Timeout`): [`./images/browser-db-blocked.png`](./images/browser-db-blocked.png)
- Verifikasi `show access-lists` dan `line vty` di `DC-GW`: [`./images/cli-verify-acl.png`](./images/cli-verify-acl.png)

![Browser SRV WEB OK](./images/browser-web-ok.png)

![Browser SRV DB Before ACL](./images/browser-db-before.png)

![Browser SRV DB Blocked](./images/browser-db-blocked.png)

![Verifikasi ACL dan VTY DC-GW](./images/cli-verify-acl.png)

## 6. Hasil Verifikasi & Batas Uji

### Hasil Teruji

| Skenario Uji                   | Sumber Uji  | Sebelum ACL                               | Sesudah ACL                                                                                                                                                                                |
| ------------------------------ | ----------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| HTTP `10.10.20.10` (`SRV WEB`) | `PC CLIENT` | `Lab01 Data Center Web / Status OK!`      | `Lab01 Data Center Web / Status OK!` (`ACL-USER-IN` _sequence number_ `10`, `31 match(es)`)                                                                                                |
| HTTP `10.10.20.11` (`SRV DB`)  | `PC CLIENT` | `Lab01 Data Center Database / Status OK!` | `Request Timeout` (`ACL-USER-IN` _sequence number_ `30`, `40 match(es)`)                                                                                                                   |
| ICMP `ping 10.10.20.10`        | `PC CLIENT` | `4/4` (`0% loss`, `TTL=127`, Avg `0ms`)   | Sebelum urutan `15`: `Destination host unreachable` (`4/4` hilang, urutan `50`) → sesudah sisip urutan `15`: `4/4` (`0% loss`, `TTL=127`, Min `0ms`, Max `27ms`, Avg `6ms`, `4 match(es)`) |
| ICMP `ping 10.10.20.11`        | `PC CLIENT` | `4/4` (`0% loss`, `TTL=127`, Avg `8ms`)   | `Destination host unreachable` (`4/4` hilang, `ACL-USER-IN` _sequence number_ `30`)                                                                                                        |
| ICMP `ping 10.10.30.10`        | `PC CLIENT` | `4/4` (`0% loss`, `TTL=127`, Avg `0ms`)   | `Destination host unreachable` (`4/4` hilang, `ACL-USER-IN` _sequence number_ `40`, `4 match(es)`)                                                                                         |
| SSH `10.10.10.1`               | `PC CLIENT` | Tidak tercatat pada log uji awal          | `% Connection refused by remote host` (`ACL-VTY-ADMIN` _sequence number_ `20`)                                                                                                             |
| Telnet `10.10.10.1`            | `PC CLIENT` | —                                         | `% Connection timed out` (`ACL-USER-IN` _sequence number_ `50`; VTY juga mengunci `transport input ssh`)                                                                                   |
| SSH `10.10.30.1`               | `PC ADMIN`  | —                                         | Berhasil masuk prompt `DC-GW#` (`ACL-VTY-ADMIN` _sequence number_ `10`, `4 match(es)`)                                                                                                     |

**Ringkasan `show access-lists` akhir (`DC-GW`, selaras dengan `cli-logs.txt` dan `cli-verify-acl.png`):**

- `ACL-VTY-ADMIN` (_standard_): urutan `10 permit host 10.10.30.10` (`4 match(es)`), urutan `20 deny any` (`5 match(es)`).
- `ACL-USER-IN` (_extended_): urutan `10 eq www` (`31 match(es)`), urutan `15 icmp echo` (`4 match(es)`), urutan `20 eq 22` (`1 match(es)`), urutan `30 deny ... host 10.10.20.11` (`40 match(es)`), urutan `40 deny ... 10.10.30.0 0.0.0.15` (`4 match(es)`), urutan `50 deny ip any any` (`16 match(es)`).

**Status SSH (`show ip ssh` pada `DC-GW`):** `SSH Enabled - version 2.0`, `Authentication timeout: 120 secs; Authentication retries: 3`.

### Batas Uji

1. **HTTP Tanpa Enkripsi:** Pengujian web hanya memakai HTTP (_cleartext_); _Hypertext Transfer Protocol Secure_ (HTTPS) aktif bawaan simulator namun belum diuji.
2. **Switch Layer 2 Murni:** Ketiga switch (`SW-USER`, `SW-SRV`, `SW-MGMT`) beroperasi tanpa _Switched Virtual Interface_ (SVI / antarmuka IP manajemen).
3. **Nilai Simulasi:** Nomor seri `license udi pid CISCO2911/K9 sn FTX15242E23-` pada keluaran `running-config` merupakan nilai simulasi _Packet Tracer_.
4. **Kosmetik `<title>` HTML:** Tag `<title>` di dalam kode `index.html` milik `SRV DB` masih bertuliskan `Lab01 Server WEB - Connect!`; tampilan utama `<h1>` pada jendela browser sudah `Lab01 Data Center Database`.
5. **Koreksi Bukti Uji:** Pada log uji awal tidak tercatat asal perangkat sesi SSH awal, sehingga kolom `Sebelum ACL` untuk `SSH 10.10.10.1` ditulis apa adanya.
6. **Sanitasi Kredensial:** Nilai `enable secret` dan `username dcadmin privilege 15 secret` pada `cli-logs.txt` telah disensor menjadi `[REDACTED_LAB_PASSWORD]`.

## 7. Pelajaran Utama

- Memasang `ACL-USER-IN` pada arah _inbound_ `GigabitEthernet0/0` memfilter lalu lintas di titik terdekat sumber sehingga paket Telnet atau akses ilegal ke zona manajemen dihentikan lebih awal sebelum mencapai proses VTY maupun zona tujuan.
- Penambahan _explicit deny_ di urutan paling bawah (`deny ip any any` dan `deny any`) memunculkan _hit counter_ yang dapat diaudit secara nyata saat proses verifikasi dan investigasi insiden.
- Penyisipan baris dengan _sequence number_ manual (`15`) memungkinkan perubahan kebijakan selektif tanpa membongkar ulang seluruh ACL.
