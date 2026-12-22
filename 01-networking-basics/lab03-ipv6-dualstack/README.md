# Lab 03 — IPv6 Dual-Stack & SLAAC

* **Track:** `01-networking-basics` (Cisco NetAcad — Networking Basics)
* **File Topologi:** `lab03-ipv6-mini.pkt`
* **Simulator:** Cisco Packet Tracer `9.0.1.0858`
* **Status:** Selesai & terverifikasi

## Tujuan

Menambahkan dukungan **IPv6 (*dual-stack*)** di atas topologi IPv4 Lab 1 dengan mengaktifkan `ipv6 unicast-routing`, alamat Link-Local seragam (`FE80::1`) sebagai gateway, **SLAAC** pada klien `PC-USER`, serta **AAAA Record** pada `DNS-SRV` tanpa mengganggu konektivitas IPv4 yang sudah berjalan.

![Topologi Lab 03 IPv6 Dual-Stack](images/topology.png)

## Rencana Pengalamatan Dual-Stack

| Perangkat | Interface | Alamat IPv4 | Alamat IPv6 (GUA / Mode) | Default Gateway | DNS Server |
| --- | --- | --- | --- | --- | --- |
| `ROUTER-CORE` | `Gig0/0` | `192.168.10.1/26` | `2001:DB8:10::1/64` (`LL: FE80::1`) | — | — |
| `ROUTER-CORE` | `Gig0/1` | `192.168.20.1/28` | `2001:DB8:20::1/64` (`LL: FE80::1`) | — | — |
| `DNS-SRV` | `FastEthernet0` | `192.168.20.10/28` | `2001:DB8:20::10/64` (Static) | `FE80::1` | `2001:DB8:20::10` |
| `WEB-SRV` | `FastEthernet0` | `192.168.20.11/28` | `2001:DB8:20::11/64` (Static) | `FE80::1` | `2001:DB8:20::10` |
| `PC-ADMIN` | `FastEthernet0` | `192.168.10.11/26` (DHCP)* | `2001:DB8:10::10/64` (Static) | `FE80::1` / `192.168.10.1` | `2001:DB8:20::10` / `192.168.20.10` |
| `PC-USER` | `FastEthernet0` | `192.168.10.10/26` (DHCP)* | `2001:DB8:10:0:201:43FF:FE74:650D/64` (**SLAAC**)<br/>`LL: FE80::201:43FF:FE74:650D` | `FE80::1` / `192.168.10.1` | `192.168.20.10` |

*\*Catatan: Pada salinan Lab 3, lease IPv4 DHCP antara `PC-ADMIN` (`.10.11`) dan `PC-USER` (`.10.10`) bertukar posisi dibanding Lab 1 karena urutan permintaan DHCP klien.*

## Konfigurasi Inti

* **`ROUTER-CORE`:** Mengaktifkan `ipv6 unicast-routing`, menetapkan alamat Link-Local `FE80::1` dan GUA pada masing-masing interface (`Gig0/0`: `2001:DB8:10::1/64`, `Gig0/1`: `2001:DB8:20::1/64`).
* **`DNS-SRV`:** Mempertahankan `A Record` `portal.dc.local` → `192.168.20.11` dan menambahkan `AAAA Record` `portal6.dc.local` → `2001:DB8:20::11`.
* **`PC-USER`:** Mode IPv6 diatur ke **Automatic** sehingga memperoleh GUA via SLAAC (`2001:DB8:10:0:201:43FF:FE74:650D/64`) berbasis *Router Advertisement* dari `ROUTER-CORE`.

## Ringkasan Verifikasi

| Pemeriksaan | Sumber | Hasil Tercatat |
| --- | --- | --- |
| `show ipv6 route` | `ROUTER-CORE` | 5 entri: `C 2001:DB8:10::/64` & `L 2001:DB8:10::1/128` (`Gig0/0`); `C 2001:DB8:20::/64` & `L 2001:DB8:20::1/128` (`Gig0/1`); `L FF00::/8` (`Null0`) |
| `show ipv6 neighbors` | `ROUTER-CORE` | 4 entri berstatus `REACH`: `PC-ADMIN` (`2001:DB8:10::10` & `FE80::260:3EFF:FECD:BDA4`, `0060.3ECD.BDA4`, `Gig0/0`); `WEB-SRV` (`2001:DB8:20::11` & `FE80::250:FFF:FE7A:A0B3`, `0050.0F7A.A0B3`, `Gig0/1`) |
| `ping 2001:db8:10::1` | `PC-ADMIN` | 4/4 Reply (0% loss, `TTL=255`, avg `0ms`) |
| `ping 2001:db8:20::11` | `PC-ADMIN` | 4/4 Reply (0% loss, `TTL=127`, avg `0ms`) |
| `tracert 2001:db8:20::11` | `PC-ADMIN` | Hop 1: `2001:DB8:10::1` → Hop 2: `2001:DB8:20::11` (`Trace complete.`) |
| `ping 192.168.20.11` | `PC-ADMIN` | Paket 1 `Request timed out.` (ARP awal), paket 2–4 Reply (`25% loss`, `TTL=127`, avg `3ms`) — memastikan jalur IPv4 tetap berfungsi |
| Browser `http://[2001:db8:20::11]` | `PC-ADMIN` | Menampilkan `LAB-DC-WEB-01 OK` |
| Browser `http://2001:db8:20::11` | `PC-USER` (SLAAC) | Menampilkan `LAB-DC-WEB-01 OK` |

![Akses Web IPv6 dari PC-USER SLAAC](images/web-ipv6.png)

## Catatan Error CLI Nyata (Pelajaran Utama)

1. **Dua kali kompresi `::`:** Mengetik `ipv6 address 2001::db8:10::1/64` menghasilkan `% Incomplete command.`. Standar IPv6 hanya mengizinkan satu kali tanda `::` dalam satu alamat; penulisan yang benar adalah `2001:db8:10::1/64`.
2. **Subnet *overlapping*:** Menetapkan `2001:db8:10::1/64` pada `Gig0/1` saat `Gig0/0` sudah memakai prefix `/64` yang sama ditolak oleh IOS (`Error: ... is overlapping`). Koreksi ke `2001:db8:20::1/64` menyelesaikan error.

[← Kembali ke Track 01](../README.md)# Lab 03 — IPv6 Dual-Stack & SLAAC

* **Track:** `01-networking-basics` (Cisco NetAcad — Networking Basics)
* **File Topologi:** `lab03-ipv6-mini.pkt`
* **Simulator:** Cisco Packet Tracer `9.0.1.0858`
* **Status:** Selesai & terverifikasi

## Tujuan

Menambahkan dukungan **IPv6 (*dual-stack*)** di atas topologi IPv4 Lab 1 dengan mengaktifkan `ipv6 unicast-routing`, alamat Link-Local seragam (`FE80::1`) sebagai gateway, **SLAAC** pada klien `PC-USER`, serta **AAAA Record** pada `DNS-SRV` tanpa mengganggu konektivitas IPv4 yang sudah berjalan.

![Topologi Lab 03 IPv6 Dual-Stack](images/topology.png)

## Rencana Pengalamatan Dual-Stack

| Perangkat | Interface | Alamat IPv4 | Alamat IPv6 (GUA / Mode) | Default Gateway | DNS Server |
| --- | --- | --- | --- | --- | --- |
| `ROUTER-CORE` | `Gig0/0` | `192.168.10.1/26` | `2001:DB8:10::1/64` (`LL: FE80::1`) | — | — |
| `ROUTER-CORE` | `Gig0/1` | `192.168.20.1/28` | `2001:DB8:20::1/64` (`LL: FE80::1`) | — | — |
| `DNS-SRV` | `FastEthernet0` | `192.168.20.10/28` | `2001:DB8:20::10/64` (Static) | `FE80::1` | `2001:DB8:20::10` |
| `WEB-SRV` | `FastEthernet0` | `192.168.20.11/28` | `2001:DB8:20::11/64` (Static) | `FE80::1` | `2001:DB8:20::10` |
| `PC-ADMIN` | `FastEthernet0` | `192.168.10.11/26` (DHCP)* | `2001:DB8:10::10/64` (Static) | `FE80::1` / `192.168.10.1` | `2001:DB8:20::10` / `192.168.20.10` |
| `PC-USER` | `FastEthernet0` | `192.168.10.10/26` (DHCP)* | `2001:DB8:10:0:201:43FF:FE74:650D/64` (**SLAAC**)<br/>`LL: FE80::201:43FF:FE74:650D` | `FE80::1` / `192.168.10.1` | `192.168.20.10` |

*\*Catatan: Pada salinan Lab 3, lease IPv4 DHCP antara `PC-ADMIN` (`.10.11`) dan `PC-USER` (`.10.10`) bertukar posisi dibanding Lab 1 karena urutan permintaan DHCP klien.*

## Konfigurasi Inti

* **`ROUTER-CORE`:** Mengaktifkan `ipv6 unicast-routing`, menetapkan alamat Link-Local `FE80::1` dan GUA pada masing-masing interface (`Gig0/0`: `2001:DB8:10::1/64`, `Gig0/1`: `2001:DB8:20::1/64`).
* **`DNS-SRV`:** Mempertahankan `A Record` `portal.dc.local` → `192.168.20.11` dan menambahkan `AAAA Record` `portal6.dc.local` → `2001:DB8:20::11`.
* **`PC-USER`:** Mode IPv6 diatur ke **Automatic** sehingga memperoleh GUA via SLAAC (`2001:DB8:10:0:201:43FF:FE74:650D/64`) berbasis *Router Advertisement* dari `ROUTER-CORE`.

## Ringkasan Verifikasi

| Pemeriksaan | Sumber | Hasil Tercatat |
| --- | --- | --- |
| `show ipv6 route` | `ROUTER-CORE` | 5 entri: `C 2001:DB8:10::/64` & `L 2001:DB8:10::1/128` (`Gig0/0`); `C 2001:DB8:20::/64` & `L 2001:DB8:20::1/128` (`Gig0/1`); `L FF00::/8` (`Null0`) |
| `show ipv6 neighbors` | `ROUTER-CORE` | 4 entri berstatus `REACH`: `PC-ADMIN` (`2001:DB8:10::10` & `FE80::260:3EFF:FECD:BDA4`, `0060.3ECD.BDA4`, `Gig0/0`); `WEB-SRV` (`2001:DB8:20::11` & `FE80::250:FFF:FE7A:A0B3`, `0050.0F7A.A0B3`, `Gig0/1`) |
| `ping 2001:db8:10::1` | `PC-ADMIN` | 4/4 Reply (0% loss, `TTL=255`, avg `0ms`) |
| `ping 2001:db8:20::11` | `PC-ADMIN` | 4/4 Reply (0% loss, `TTL=127`, avg `0ms`) |
| `tracert 2001:db8:20::11` | `PC-ADMIN` | Hop 1: `2001:DB8:10::1` → Hop 2: `2001:DB8:20::11` (`Trace complete.`) |
| `ping 192.168.20.11` | `PC-ADMIN` | Paket 1 `Request timed out.` (ARP awal), paket 2–4 Reply (`25% loss`, `TTL=127`, avg `3ms`) — memastikan jalur IPv4 tetap berfungsi |
| Browser `http://[2001:db8:20::11]` | `PC-ADMIN` | Menampilkan `LAB-DC-WEB-01 OK` |
| Browser `http://2001:db8:20::11` | `PC-USER` (SLAAC) | Menampilkan `LAB-DC-WEB-01 OK` |

![Akses Web IPv6 dari PC-USER SLAAC](images/web-ipv6.png)

## Catatan Error CLI Nyata (Pelajaran Utama)

1. **Dua kali kompresi `::`:** Mengetik `ipv6 address 2001::db8:10::1/64` menghasilkan `% Incomplete command.`. Standar IPv6 hanya mengizinkan satu kali tanda `::` dalam satu alamat; penulisan yang benar adalah `2001:db8:10::1/64`.
2. **Subnet *overlapping*:** Menetapkan `2001:db8:10::1/64` pada `Gig0/1` saat `Gig0/0` sudah memakai prefix `/64` yang sama ditolak oleh IOS (`Error: ... is overlapping`). Koreksi ke `2001:db8:20::1/64` menyelesaikan error.

[← Kembali ke Track 01](../README.md)
