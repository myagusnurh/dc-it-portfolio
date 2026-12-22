# Lab 02 — Incident Report: Gateway L3 & DNS L7 Outage

* **Track:** `01-networking-basics` (Cisco NetAcad — Networking Basics)
* **File Topologi:** `lab02-troubleshooting.pkt` (salinan terpisah dari `lab01-build.pkt`)
* **Simulator:** Cisco Packet Tracer `9.0.1.0858`
* **Status:** Teratasi & terverifikasi

## Ringkasan Insiden

| Field | Detail |
| --- | --- |
| **Kode Kasus** | `LAB02-OUTAGE-L3-L7` |
| **Gejala Awal** | Klien di `USER LAN` dapat menjangkau default gateway lokal (`192.168.10.1`), tetapi gagal mengakses `SERVER ZONE` (`192.168.20.0/28`) baik melalui IP maupun domain `portal.dc.local`. |
| **Dampak** | Seluruh akses web internal (`http://portal.dc.local`) dan resolusi nama DNS dari sisi pengguna terputus. |
| **Akar Masalah (*Root Cause*)** | Dua gangguan bersamaan (simulasi *fault masking*): (1) `ROUTER-CORE GigabitEthernet0/1` dalam kondisi `shutdown` (`administratively down / down`); (2) `DNS Service` pada `DNS-SRV` dimatikan (`Off`). |
| **Status Akhir** | Teratasi |

## Kronologi Diagnosa (Layer Bawah → Atas)

### 1. Kondisi *Before* (Kedua Gangguan Aktif)

| Uji / Perintah | Sumber | Hasil Tercatat | Interpretasi |
| --- | --- | --- | --- |
| `show ip interface brief` | `ROUTER-CORE` | `Gig0/0` `up/up`; `Gig0/1` `192.168.20.1` `administratively down/down` | Interface ke `SERVER ZONE` mati secara administratif. |
| `ping 192.168.10.1` | `PC-ADMIN` | 4/4 (0% loss, `TTL=255`, avg `0ms`) | Layer 1–2 `USER LAN` dan gateway lokal normal. |
| `ping 192.168.20.11` | `PC-ADMIN` | 4/4 `Reply from 192.168.10.1: Destination host unreachable.` (100% loss) | Paket berhenti di router karena exit interface ke `.20.0/28` nonaktif. |
| `tracert 192.168.20.11` | `PC-ADMIN` | Hop 1 tertahan di `192.168.10.1` (kemudian berulang `.10.1` / `*` hingga hop 30) | Perilaku Packet Tracer saat router mengirim ICMP *unreachable*, **bukan** *routing loop*. |
| `nslookup portal.dc.local` | `PC-ADMIN` | `timeout was 15000 milli seconds` (3×), `Request to 192.168.20.10 timed-out` | Belum bisa dipastikan hanya masalah routing atau juga DNS (*fault masking*). |

### 2. Perbaikan Layer 3 & Uji Isolasi (*Fault Masking*)

```text
ROUTER-CORE# configure terminal
ROUTER-CORE(config)# interface gigabitEthernet 0/1
ROUTER-CORE(config-if)# no shutdown
ROUTER-CORE(config-if)# end
```

Status `Gig0/1` kembali `up / up`, tetapi `DNS Service` **sengaja masih dibiarkan `Off`** untuk membuktikan gangguan kedua:

* `ping 192.168.20.10` (`PC-ADMIN`): **4/4 Reply** (0% loss, `TTL=127`).
* `ping 192.168.20.11` (`PC-ADMIN`): **4/4 Reply** (0% loss, `TTL=127`).
* `nslookup portal.dc.local` (`PC-ADMIN`): tetap **`timed-out` (`15000 milli seconds` × 3)**.

Kesimpulan isolasi: konektivitas IP (Layer 1–3) telah pulih, sehingga kegagalan `nslookup` terisolasi murni di Layer 7 (`DNS-SRV`).

### 3. Perbaikan Layer 7 & Verifikasi *After*

* `DNS-SRV` → `Services` → `DNS` → mengubah `DNS Service` dari `Off` ke **`On`** (record `portal.dc.local` → `192.168.20.11` tetap utuh).
* `nslookup portal.dc.local` (`PC-ADMIN`): server `192.168.20.10` mengembalikan `192.168.20.11`.
* `tracert 192.168.20.11` (`PC-ADMIN`): hop 1 `192.168.10.1` → hop 2 `192.168.20.11` (`Trace complete.`).
* Browser `http://portal.dc.local` (`PC-ADMIN`): menampilkan **`LAB-DC-WEB-01 OK`**.

![Topologi Lab 02 Setelah Pemulihan](images/topology-recovered.png)

## Catatan Kendala CLI & Operasional

* **Mode prompt:** Mengetik `inter` / `interface gigabitEthernet 0/1` di prompt `ROUTER-CORE#` (Privileged EXEC) memicu `Translating "inter"...` (dihentikan dengan `Ctrl+Shift+6`) dan `% Invalid input`. Masuk ke `conf t` (`ROUTER-CORE(config)#`) terlebih dahulu sebelum perintah `interface`.
* **Penyimpanan konfigurasi:** Log akhir perbaikan Lab 2 tidak mencatat ulang eksekusi `copy running-config startup-config` (startup-config salinan Lab 1 sebelumnya sudah menyimpan `Gig0/1` aktif). Di perangkat produksi, selalu jalankan simpan konfigurasi ke NVRAM setelah verifikasi pasca-perbaikan.

## Langkah Pencegahan

* Lakukan verifikasi berlapis dari bawah ke atas (L1/L2 → L3 → L7) agar gangguan di Layer 3 tidak menutupi kerusakan di Layer 7 (*fault masking*).
* Konfigurasikan `no ip domain-lookup` pada router lab/produksi sesuai standar agar salah ketik perintah di mode `#` tidak menahan terminal untuk pencarian DNS.
* Terapkan perubahan konfigurasi dan verifikasi *before/after* pada dokumen perubahan (*change log*).

[← Kembali ke Track 01](../README.md)
