# Lab 1 — Segmented User–Server Network (IPv4)

- **Track:** `01-networking-basics` (Cisco NetAcad — Networking Basics)
- **File Lab:** `lab01-build.pkt` (Cisco Packet Tracer `9.0.1.0858`)
- **Status:** Selesai & terverifikasi
- **Tujuan:** Membangun jaringan dua segmen terpisah antara `USER LAN` dan `SERVER ZONE` dengan *inter-subnet routing* di `ROUTER-CORE`, layanan DHCP/DNS/HTTP internal, serta manajemen jarak jauh aman melalui **SSH v2**.

## Topologi Logis

```mermaid
flowchart LR
  subgraph USER_LAN["USER LAN (192.168.10.0/26)"]
    DHCP["DHCP-SRV<br/>192.168.10.2/26"]
    ADM["PC-ADMIN<br/>DHCP .10.10"]
    USR["PC-USER<br/>DHCP .10.11"]
    SWU["SW-USER (2960)"]
    DHCP ---|"Fa0 - Fa0/1"| SWU
    ADM ---|"Fa0 - Fa0/2"| SWU
    USR ---|"Fa0 - Fa0/3"| SWU
  end

  RTR["ROUTER-CORE (2911)<br/>G0/0: .10.1 | G0/1: .20.1"]
  SWU ---|"Gig0/1 - Gig0/0"| RTR

  subgraph SERVER_ZONE["SERVER ZONE (192.168.20.0/28)"]
    SWS["SW-SERVER (2960)"]
    DNS["DNS-SRV<br/>192.168.20.10/28"]
    WEB["WEB-SRV<br/>192.168.20.11/28"]
    SWS ---|"Fa0/1 - Fa0"| DNS
    SWS ---|"Fa0/2 - Fa0"| WEB
  end

  RTR ---|"Gig0/1 - Gig0/1"| SWS
```

![Topologi Lab 01](./images/topology.png)

*(Catatan visual: pada tangkapan layar Packet Tracer, label port `Fa0` sedikit menutupi nama `DNS-SRV`. Pemetaan lengkap port dan alamat dirujuk pada diagram Mermaid dan tabel di bawah.)*

## Rencana Pengalamatan

| Perangkat | Interface | Alamat IPv4 / Mask | Default Gateway | Peran / Konfigurasi Inti |
| :--- | :--- | :--- | :--- | :--- |
| `ROUTER-CORE` | `GigabitEthernet0/0` | `192.168.10.1/26` (`255.255.255.192`) | — | Gateway `USER LAN` (`up / up`) |
| `ROUTER-CORE` | `GigabitEthernet0/1` | `192.168.20.1/28` (`255.255.255.240`) | — | Gateway `SERVER ZONE` (`up / up`) |
| `DHCP-SRV` | `FastEthernet0` | `192.168.10.2/26` (Static) | `192.168.10.1` | Layanan DHCP aktif (pool `/26`, maks `41` user, DNS `.20.10`) |
| `PC-ADMIN` | `FastEthernet0` | `192.168.10.10/26` (DHCP) | `192.168.10.1` | MAC `0060.3ECD.BDA4`, klien uji CLI & SSH |
| `PC-USER` | `FastEthernet0` | `192.168.10.11/26` (DHCP) | `192.168.10.1` | Klien uji web browser |
| `DNS-SRV` | `FastEthernet0` | `192.168.20.10/28` (Static) | `192.168.20.1` | `DNS Service: On`, `A Record`: `portal.dc.local` → `192.168.20.11` |
| `WEB-SRV` | `FastEthernet0` | `192.168.20.11/28` (Static) | `192.168.20.1` | HTTP `index.html`: `<h1>LAB-DC-WEB-01 OK</h1>` |

## Ringkasan Konfigurasi Inti

- **`ROUTER-CORE`:** IP gateway diatur pada `Gig0/0` dan `Gig0/1` (`no shutdown`); `Gig0/2` dan `Vlan1` tetap `administratively down / down`.
- **Akses SSH v2:** `ip domain-name dc.local`, `username admin privilege 15 secret <REDACTED_LAB_PASSWORD>`, `crypto key generate rsa` (modulus `1024`), `ip ssh version 2` (log konsol menampilkan `SSH 1.99 has been enabled`), serta `line vty 0 4` diatur ke `transport input ssh` dan `login local` (Telnet diblokir).
- **Penyimpanan Konfigurasi:** `copy running-config startup-config` (`[OK]`).
- **Server (`Server-PT`):** layanan DHCP, DNS, dan HTTP diatur melalui tab `Services`.

## Ringkasan Verifikasi

| Pemeriksaan | Sumber Uji | Hasil Tercatat |
| :--- | :--- | :--- |
| `ipconfig /all` & DHCP | `PC-ADMIN` / `PC-USER` | `PC-ADMIN` menerima `192.168.10.10/26` (GW `.10.1`, DHCP `.10.2`, DNS `.20.10`); `PC-USER` menerima `192.168.10.11/26` (GW `.10.1`) |
| `ping` lintas segmen | `PC-ADMIN` | Berhasil ke GW `.10.1` (`TTL=255`), `DHCP-SRV` `.10.2` (`TTL=128`), `DNS-SRV` `.20.10`, dan `WEB-SRV` `.20.11` (`TTL=127`; pada salah satu uji `ping 192.168.20.11`, paket 1 RTO akibat ARP awal lalu paket 2–4 Reply, `25% loss`) |
| `tracert 192.168.20.11` | `PC-ADMIN` | Selesai dalam 2 *hop* |
| `nslookup portal.dc.local` | `PC-ADMIN` | Terjawab `192.168.20.11` |
| `ssh -l admin 192.168.10.1` | `PC-ADMIN` | Login berhasil ke `ROUTER-CORE#` |
| `show ip route` | `ROUTER-CORE` | `C 192.168.10.0/26` & `L 192.168.10.1/32` (`Gig0/0`); `C 192.168.20.0/28` & `L 192.168.20.1/32` (`Gig0/1`) |
| `show ip arp` ↔ `show mac address-table` | `ROUTER-CORE`, `SW-SERVER`, `SW-USER` | `SW-SERVER`: `DNS-SRV` `.20.10` (`0010.110d.6d23`, `Fa0/1`), `WEB-SRV` `.20.11` (`0050.0f7a.a0b3`, `Fa0/2`), `ROUTER-CORE Gig0/1` `.20.1` (`00d0.baa7.c702`, `Gig0/1`). `SW-USER`: `DHCP-SRV` (`00e0.a3a6.895b`, `Fa0/1`), `PC-ADMIN` (`0060.3ecd.bda4`, `Fa0/2`), `ROUTER-CORE Gig0/0` (`00d0.baa7.c701`, `Gig0/1`). Entri `PC-USER` (`Fa0/3`) tidak tampak saat pengambilan tabel (tidak ada trafik aktif / melewati *aging time* 300 detik) |
| Browser `http://portal.dc.local` | `PC-USER` | Menampilkan `LAB-DC-WEB-01 OK` |

![Web Portal Lab 01](./images/web-portal.png)

## Catatan Kendala & Pelajaran

- **Typo CLI:** `privilage` (seharusnya `privilege`) saat mengetik `username admin` di `(config)#` dan `exot` (seharusnya `exit`) di `(config-line)#` menghasilkan `% Invalid input detected at '^' marker.` lalu diperbaiki.
- **Salah mode CLI:** `show mac address-table` dan `show interface status` sempat diketik di `SW-SERVER(config)#`, memicu `% Invalid input detected at '^' marker.` — perintah `show` dijalankan di mode `#` (atau diawali `do` dari mode config).
- **Timeout paket pertama `ping`:** `Request timed out.` pada paket ke-1 `ping 192.168.20.11` disebabkan proses resolusi ARP awal sebelum entri MAC tersimpan di cache.

[← Kembali ke Track 01](../README.md)
