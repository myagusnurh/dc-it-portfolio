# Lab 02 — Incident Report: DNS & Gateway Outage Simulation

* **Track:** `01-networking-basics` (Cisco NetAcad — Networking Basics)
* **File Lab:** `lab02-troubleshooting.pkt` (salinan terpisah dari `lab01-build.pkt`)
* **Log CLI Mentah:** [`cli-logs.txt`](./cli-logs.txt)
* **Status:** Selesai & terverifikasi
* **Ringkasan Insiden:** Simulasi gangguan ganda (*double-fault*) pada **Layer 3** (gateway server zone mati) dan **Layer 7** (layanan DNS mati) untuk mempraktikkan *troubleshooting* berlapis dan mengenali efek *fault masking*.

## Skenario Gangguan (Fault Injection)

1. **Gangguan 1 (Layer 3):** `ROUTER-CORE` `GigabitEthernet0/1` dimatikan secara administratif (`shutdown` → `administratively down / down`).
2. **Gangguan 2 (Layer 7):** `DNS-SRV` → `Services` → `DNS` diubah dari `On` ke `Off` (*A Record* `portal.dc.local` tetap dipertahankan).

## Kronologi Diagnosa & Pemulihan

### 1. Kondisi *Before* (Gejala Awal dari `PC-ADMIN`)

| Layer | Perintah Uji | Hasil Aktual | Interpretasi |
| :--- | :--- | :--- | :--- |
| L1–L2 (Lokal) | `ping 192.168.10.1` | `4/4 Reply` (`0% loss`, `TTL=255`, avg `0ms`) | Kabel, `SW-USER`, DHCP, dan `Gig0/0` normal. |
| L1–L3 (Gateway Server) | `ping 192.168.20.11` | `4/4` `Reply from 192.168.10.1: Destination host unreachable.` (`100% loss`) | Router tidak dapat meneruskan paket ke subnet `192.168.20.0/28`. |
| L3 (Routing Path) | `tracert 192.168.20.11` | Tertahan di `192.168.10.1` *(output Packet Tracer mengulang `.10.1` / `*` hingga hop 30 akibat ICMP unreachable, bukan routing loop)* | Jalur putus di `ROUTER-CORE Gig0/1`. |
| L7 (DNS) | `nslookup portal.dc.local` | `DNS request timed out.` (`15000 ms` × 3) | **Belum terisolasi** (*masked* oleh gangguan L3 ke `.20.10`). |

### 2. Perbaikan L3 & Uji Isolasi (*Fault Masking*)

* **Aksi:** Mengaktifkan kembali `GigabitEthernet0/1` (`no shutdown`) → status kembali `up / up`.
* **Verifikasi saat DNS masih `Off`:**
  * `ping 192.168.20.10` dan `ping 192.168.20.11` → `4/4 Reply` (`TTL=127`).
  * `nslookup portal.dc.local` → tetap `timed-out`.
* **Temuan teknis:** Uji isolasi membuktikan ada gangguan kedua di Layer 7 yang sebelumnya tertutup (*masked*) oleh putusnya interface router.

### 3. Perbaikan L7 & Verifikasi *After*

* **Aksi:** Mengubah `DNS Service` di `DNS-SRV` kembali ke **`On`**.
* **Hasil akhir (`PC-ADMIN`):**
  * `nslookup portal.dc.local` → terjawab `192.168.20.11`.
  * `tracert 192.168.20.11` → 2 *hop* (`Trace complete.`).
  * Web Browser `http://portal.dc.local` → **`LAB-DC-WEB-01 OK`**.
* **Topologi pulih:** 7 jalur / 14 indikator segitiga hijau aktif.

![Topologi Lab 2 Pulih](./images/topology-recovered.png)

## Catatan Operasional (Lesson Learned)

* Jangan langsung menyimpulkan layanan aplikasi (`DNS`) sehat atau rusak sebelum konektivitas L3 ke alamat server dipastikan pulih (*layer-by-layer isolation*).
* Pesan `ROUTER-CORE con0 is now available` di tengah sesi merupakan *console idle timeout* normal, bukan error.
* Catatan salah mode CLI selama simulasi: `inter` / `interface` sempat diketik di mode *Privileged EXEC* (`#`), memicu `Translating "inter"...` dan `% Invalid input` — konfigurasi interface wajib dijalankan dari `(config)#`.

[← Kembali ke Track 01](../README.md)
