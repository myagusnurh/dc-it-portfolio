# Lab 03 — Data Center Edge Static NAT, PAT & Break-Fix Incident

## 1. Informasi Umum
* **Track / Modul:** Track 02 — Cisco CCNA: Enterprise Networking, Security, and Automation (ENSA), Modul *Network Address Translation* (NAT) dan *Network Troubleshooting*.
* **Simulator:** Cisco Packet Tracer Version 9.0.1.0858.
* **File Lab:** `./lab03-dc-edge-nat.pkt`
* **Log Lengkap (Tersanitasi):** `./cli-logs.txt`

## 2. Tujuan Lab
1. Mempublikasikan server web internal (`10.30.10.10`) ke jaringan eksternal melalui **Static Network Address Translation (Static NAT)** pada alamat dokumentasi publik `203.0.113.10`.
2. Mengizinkan perangkat internal (`PC-ADMIN`, `10.30.10.20`) mengakses tujuan eksternal (`198.51.100.10`) dengan berbagi satu alamat publik keluar (`203.0.113.2`) melalui **Port Address Translation (PAT / NAT Overload)**.
3. Mensimulasikan gangguan salah konfigurasi (*misconfiguration*), melakukan diagnosa berbasis *Command-Line Interface* (CLI), memulihkan layanan, dan menyusun **Root Cause Analysis (RCA)** (analisis akar penyebab gangguan).

## 3. Topologi & Lingkungan
![Topologi Lab 03](./images/topology.png)

| Perangkat | Peran | Koneksi Port | Alamat IP / Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| `SRV-WEB` | Server web HTTP internal | `FastEthernet0` ↔ `SW-DC FastEthernet0/10` | `10.30.10.10/24` | `10.30.10.1` |
| `PC-ADMIN` | Klien internal (uji PAT keluar) | `FastEthernet0` ↔ `SW-DC FastEthernet0/1` | `10.30.10.20/24` | `10.30.10.1` |
| `SW-DC` | Switch akses Layer 2 (Cisco 2960) | `FastEthernet0/24` ↔ `DC-EDGE GigabitEthernet0/0` | *(Layer 2, tanpa IP)* | — |
| `DC-EDGE` | Router tepi Data Center (Cisco 2911) | `GigabitEthernet0/0` (Inside) ↔ `SW-DC`<br>`GigabitEthernet0/1` (Outside) ↔ `R-ISP GigabitEthernet0/0` | `10.30.10.1/24`<br>`203.0.113.2/30` | — *(default route ke `203.0.113.1`)* |
| `R-ISP` | Router simulasi penyedia internet (Cisco 2911) | `GigabitEthernet0/0` ↔ `DC-EDGE`<br>`GigabitEthernet0/1` ↔ `PC-EXT FastEthernet0` | `203.0.113.1/30`<br>`198.51.100.1/24` | — *(static route `203.0.113.10/32` ke `203.0.113.2`)* |
| `PC-EXT` | Klien eksternal (uji Static NAT masuk) | `FastEthernet0` ↔ `R-ISP GigabitEthernet0/1` | `198.51.100.10/24` | `198.51.100.1` |

*(Catatan: alamat `203.0.113.0/24` dan `198.51.100.0/24` adalah blok alamat IP dokumentasi standar **RFC 5737**, bukan alamat IP publik produksi.)*

## 4. Ringkasan Konfigurasi Inti
* **`DC-EDGE`:**
  * Menandai `GigabitEthernet0/0` sebagai `ip nat inside` dan `GigabitEthernet0/1` sebagai `ip nat outside`.
  * *Access Control List* (ACL, daftar izin trafik; nama peka huruf besar-kecil bila memakai nama huruf): `access-list 1 permit 10.30.10.0 0.0.0.255`.
  * Static NAT: `ip nat inside source static 10.30.10.10 203.0.113.10`.
  * PAT (NAT Overload): `ip nat inside source list 1 interface GigabitEthernet0/1 overload`.
* **`R-ISP`:** *static route* khusus `ip route 203.0.113.10 255.255.255.255 203.0.113.2` untuk mengembalikan trafik publik menuju `DC-EDGE`.

## 5. Bukti Eksekusi & Pemulihan
* **Tabel Translasi NAT (6 entri aktif sekaligus):** `./images/nat-translations.png`
![Tabel Translasi NAT](./images/nat-translations.png)
* **Akses Web Eksternal Pasca-Pemulihan (`http://203.0.113.10`):** `./images/external-web-ok.png`
![Halaman Web Eksternal](./images/external-web-ok.png)

*(Rincian output lengkap tersedia pada [`./cli-logs.txt`](./cli-logs.txt).)*

## 6. Hasil Verifikasi (Sebelum, Saat Insiden & Sesudah Pemulihan)

| Pengujian | Sumber Uji | Baseline Normal | Saat Insiden (`no ip nat inside`) | Sesudah Pemulihan |
| :--- | :--- | :--- | :--- | :--- |
| `ping 198.51.100.10` (PAT keluar) | `PC-ADMIN` | 2/4 *reply* (50% *loss*, ARP timeout), TTL=126 | **0/4 (*100% loss*, *Request timed out*)** | **4/4 *reply* (0% *loss*, TTL=126, avg 0 ms)** |
| `http://203.0.113.10` (Static NAT masuk) | `PC-EXT` | `Lab03 DC Edge NAT Web OK!` | **`Request Timeout`** | **`Lab03 DC Edge NAT Web OK!` / `Status OK!`** |
| `Inside Interfaces` | `DC-EDGE` | `GigabitEthernet0/0` | **(Kosong)** | **`GigabitEthernet0/0`** |
| `show ip nat translations` | `DC-EDGE` | 1 Static + 2 TCP port 80 (`1025`, `1026`) | 1 baris Static tersisa (tidak berfungsi) | **4 ICMP PAT (`203.0.113.2:5–8`) + 1 Static + 1 TCP:80 (`1026`)** |
| `Hits` / `Misses` / `Expired` | `DC-EDGE` | `17` / `6` / `4` | `11` / `1` / `0` *(pasca-clear)* | `22` / `6` / `5` |

## 7. Laporan Insiden & *Root Cause Analysis* (RCA)
* **Kode Kasus:** `INC-LAB03-NAT-01` (simulasi *Break-Fix* pemeliharaan, 24 Desember 2026).
* **Gejala:** Seluruh indikator tautan fisik tetap hijau (10/10), tetapi konektivitas *Internet Control Message Protocol* (ICMP) keluar dari `PC-ADMIN` ke `198.51.100.10` terputus total (100% *loss*) dan akses web masuk dari `PC-EXT` ke `http://203.0.113.10` menampilkan `Request Timeout`.
* **Dampak:** Layanan PAT keluar bagi klien internal dan publikasi server web `SRV-WEB` melalui Static NAT berhenti serentak meskipun entri Static NAT tetap muncul di tabel konfigurasi.
* **Root Cause (Akar Penyebab):** Penanda `ip nat inside` pada `DC-EDGE GigabitEthernet0/0` terhapus (`no ip nat inside`), sehingga *router* tidak lagi memicu proses translasi NAT pada paket yang masuk dari sisi LAN internal meskipun tautan fisik tetap `up/up`.
* **Langkah Perbaikan:** Mengembalikan `ip nat inside` pada `interface GigabitEthernet0/0`, memverifikasi ulang baris `Inside Interfaces: GigabitEthernet0/0` serta tabel translasi aktif, menguji ulang *ping* dan HTTP dari kedua sisi, lalu menyimpan konfigurasi (`write memory` `[OK]`).
* **Status Akhir:** **Teratasi & Terverifikasi** (uji fungsi dan penyimpanan NVRAM selesai).
* **Pencegahan ke Depan:** Wajibkan *Change Control* (tinjauan perubahan sebelum eksekusi), jalankan pemeriksaan cepat `show ip nat statistics` pasca-perubahan pada *router* tepi, serta pastikan cadangan konfigurasi aktif sebelum menyentuh antarmuka produksi.

## 8. Batas Uji
1. *Ping* pertama pada tahap *baseline* mengalami 50% *loss* karena jeda awal resolusi *Address Resolution Protocol* (ARP).
2. Pengujian layanan web hanya memakai **HTTP** (*port* 80, teks polos tanpa enkripsi); **HTTPS** (*port* 443) tidak diuji.
3. Terdapat **anomali penghitung simulator** pada Cisco Packet Tracer 9.0.1: `show ip nat statistics` menampilkan `Total translations: 2 (1 static, 1 dynamic, 1 extended)` baik saat insiden (1 baris) maupun pasca-pemulihan (6 baris, `Expired translations: 5`).
4. Lingkungan ISP hanya dimodelkan oleh 1 *router* (`R-ISP`) tanpa *Border Gateway Protocol* (BGP), tanpa *firewall*/ACL tepi, dan tanpa NAT64.
5. `show running-config` akhir pasca-insiden tidak disertakan; verifikasi pemulihan bertumpu pada `show ip nat statistics`, `show ip nat translations`, *ping*, browser HTTP, dan `write memory [OK]`.

## 9. Pelajaran Utama (*Key Takeaway*)
* Indikator lampu hijau (Layer 1/2) dan keberadaan baris *static NAT* di tabel translasi **tidak menjamin** layanan berjalan bila arah translasi antarmuka (`ip nat inside` / `ip nat outside`) hilang.
* Pemeriksaan `show ip nat statistics` pada bagian `Inside Interfaces` dan `Outside Interfaces` adalah langkah isolasi cepat pertama saat insiden NAT terjadi.
