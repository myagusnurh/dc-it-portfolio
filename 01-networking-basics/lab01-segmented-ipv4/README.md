# Lab 01 — Segmented IPv4 User & Server Network

* **Track:** `01-networking-basics` (Cisco NetAcad — Networking Basics)
* **File Topologi:** `lab01-build.pkt`
* **Simulator:** Cisco Packet Tracer `9.0.1.0858`
* **Status:** Selesai & terverifikasi

## Tujuan

Membangun jaringan dua segmen terpisah antara **USER LAN** dan **SERVER ZONE** dengan *inter-VLAN/inter-subnet routing* di `ROUTER-CORE`, layanan DHCP/DNS/HTTP internal, serta akses manajemen jarak jauh via **SSH v2**.

## Topologi

```mermaid
flowchart LR
  subgraph USER["USER LAN (192.168.10.0/26)"]
    DHCP["DHCP-SRV<br/>192.168.10.2"]
    PCA["PC-ADMIN<br/>192.168.10.10 (DHCP)"]
    PCU["PC-USER<br/>192.168.10.11 (DHCP)"]
    SWU["SW-USER<br/>Catalyst 2960"]
    DHCP ---|"Fa0 - Fa0/1"| SWU
    PCA ---|"Fa0 - Fa0/2"| SWU
    PCU ---|"Fa0 - Fa0/3"| SWU
  end

  R["ROUTER-CORE (2911)<br/>Gig0/0: 192.168.10.1/26<br/>Gig0/1: 192.168.20.1/28"]

  subgraph SRV["SERVER ZONE (192.168.20.0/28)"]
    SWS["SW-SERVER<br/>Catalyst 2960"]
    DNS["DNS-SRV<br/>192.168.20.10"]
    WEB["WEB-SRV<br/>192.168.20.11"]
    SWS ---|"Fa0/1 - Fa0"| DNS
    SWS ---|"Fa0/2 - Fa0"| WEB
  end

  SWU ---|"Gig0/1 - Gig0/0"| R
  R ---|"Gig0/1 - Gig0/1"| SWS
```

![Topologi Lab 01](images/topology.png)

## Rencana Pengalamatan

| Perangkat | Interface | Alamat IP / Prefix | Default Gateway | Layanan / Catatan |
| --- | --- | --- | --- | --- |
| `ROUTER-CORE` | `GigabitEthernet0/0` | `192.168.10.1/26` | — | `LINK-TO-SW-USER` (`up/up`) |
| `ROUTER-CORE` | `GigabitEthernet0/1` | `192.168.20.1/28` | — | `LINK-TO-SW-SERVER` (`up/up`) |
| `DHCP-SRV` | `FastEthernet0` | `192.168.10.2/26` | `192.168.10.1` | Static; pool `serverPool` start `.10.10`, mask `/26`, max `41` user, DNS `.20.10` |
| `PC-ADMIN` | `FastEthernet0` | `192.168.10.10/26` | `192.168.10.1` | DHCP; MAC `0060.3ECD.BDA4` |
| `PC-USER` | `FastEthernet0` | `192.168.10.11/26` | `192.168.10.1` | DHCP |
| `DNS-SRV` | `FastEthernet0` | `192.168.20.10/28` | `192.168.20.1` | Static; DNS `On`, `A` record `portal.dc.local` → `192.168.20.11` |
| `WEB-SRV` | `FastEthernet0` | `192.168.20.11/28` | `192.168.20.1` | HTTP & HTTPS `On`; `index.html` → `<h1>LAB-DC-WEB-01 OK</h1>` |

## Ringkasan Konfigurasi Inti

1. **Interface & Routing (`ROUTER-CORE`, Cisco 2911)**
   * Mengaktifkan `Gig0/0` (`192.168.10.1/26`, `description LINK-TO-SW-USER`) dan `Gig0/1` (`192.168.20.1/28`, `description LINK-TO-SW-SERVER`).
   * Interface tidak terpakai (`Gig0/2`, `Vlan1`) tetap `administratively down / down`.
2. **Keamanan Manajemen & SSH v2 (`ROUTER-CORE`)**
   * `hostname ROUTER-CORE`, `enable secret` dan `username admin privilege 15 secret <REDACTED_LAB_PASSWORD>`.
   * `ip domain-name dc.local`, `crypto key generate rsa` (modulus `1024`), `ip ssh version 2`.
   * `line vty 0 4` diatur ke `login local` dan `transport input ssh`.
   * Menyimpan konfigurasi dengan `copy running-config startup-config` (`[OK]`).
3. **Layanan Server**
   * `DHCP-SRV`: layanan DHCP aktif pada `FastEthernet0` (`serverPool`, start `.10.10`, `255.255.255.192`, max `41` user, GW `.10.1`, DNS `.20.10`).
   * `DNS-SRV`: layanan DNS aktif dengan `A Record` `portal.dc.local` → `192.168.20.11`.
   * `WEB-SRV`: layanan HTTP & HTTPS aktif dengan halaman `index.html` menampilkan `LAB-DC-WEB-01 OK`.

## Ringkasan Verifikasi

| Pemeriksaan | Sumber | Hasil Tercatat |
| --- | --- | --- |
| `show ip interface brief` | `ROUTER-CORE` | `Gig0/0` `.10.1` `up/up`, `Gig0/1` `.20.1` `up/up`, `Gig0/2` & `Vlan1` `administratively down/down` |
| `show ip route` | `ROUTER-CORE` | `C 192.168.10.0/26`, `L 192.168.10.1/32` (`Gig0/0`); `C 192.168.20.0/28`, `L 192.168.20.1/32` (`Gig0/1`) |
| `show ip ssh` | `ROUTER-CORE` | `SSH Enabled - version 2.0` (`timeout 120 secs`, `retries 3`) |
| `show ip arp` | `ROUTER-CORE` | `.10.1` (`00D0.BAA7.C701`), `.10.10` (`0060.3ECD.BDA4`), `.20.1` (`00D0.BAA7.C702`), `.20.10` (`0010.110D.6D23`), `.20.11` (`0050.0F7A.A0B3`) |
| `show interface status` | `SW-USER` | `Fa0/1`, `Fa0/2`, `Fa0/3`, `Gig0/1` `connected` (VLAN 1, `a-full`, `a-100`); `Fa0/4–24`, `Gig0/2` `notconnect` |
| `show mac address-table` | `SW-USER` | 3 entri `DYNAMIC` VLAN 1: `00e0.a3a6.895b` (`Fa0/1`), `0060.3ecd.bda4` (`Fa0/2`), `00d0.baa7.c701` (`Gig0/1`). *Catatan: MAC `PC-USER` (`Fa0/3`) belum muncul saat snapshot karena aging time 300 detik / tidak ada trafik sesaat sebelum cek.* |
| `show interface status` | `SW-SERVER` | `Fa0/1`, `Fa0/2`, `Gig0/1` `connected` (VLAN 1, `a-full`, `a-100`); `Fa0/3–24`, `Gig0/2` `notconnect` |
| `show mac address-table` | `SW-SERVER` | 3 entri `DYNAMIC` VLAN 1: `0010.110d.6d23` (`Fa0/1`), `0050.0f7a.a0b3` (`Fa0/2`), `00d0.baa7.c702` (`Gig0/1`) |
| `ping` lintas segmen | `PC-USER` | Ke `192.168.10.1`: 4/4 (0% loss, `TTL=255`); ke `192.168.20.10` & `192.168.20.11`: masing-masing 4/4 (0% loss, `TTL=127`) |
| `tracert 192.168.20.11` | `PC-USER` | Hop 1: `192.168.10.1` → Hop 2: `192.168.20.11` (`Trace complete.`) |
| `nslookup portal.dc.local` | `PC-USER` | Server `192.168.20.10` mengembalikan `192.168.20.11` |
| `ssh -l admin 192.168.10.1` | `PC-USER` | Login berhasil ke `ROUTER-CORE#`, keluar dengan `exit` |
| `http://portal.dc.local` | `PC-USER` / `PC-ADMIN` | Halaman web merender `LAB-DC-WEB-01 OK` |

![Akses Web Portal Lab 01](images/web-portal.png)

## Catatan Kendala & Pelajaran

* **ARP resolution awal:** Pengujian pertama `ping 192.168.20.11` dari `PC-ADMIN` sempat mengalami 1 kali `Request timed out.` (25% loss, 3 reply `TTL=127`). Ini normal saat entri ARP gateway/tujuan belum terisi.
* **Mode CLI:** Perintah `show mac address-table` dan `show interface status` ditolak (`% Invalid input`) saat dijalankan di mode `(config)#`; harus dijalankan di mode `#` (Privileged EXEC) atau diawali `do`.
* **Typo minor:** `exot` pada mode `(config-line)#` menghasilkan `% Invalid input` lalu diperbaiki ke `exit`.

[← Kembali ke Track 01](../README.md)
