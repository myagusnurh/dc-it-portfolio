# Lab 01 — Segmented User–Server Network (IPv4)

* **Track:** `01-networking-basics` (Cisco NetAcad — Networking Basics)
* **File Lab:** `lab01-build.pkt` (Cisco Packet Tracer `9.0.1.0858`)
* **Log CLI Mentah:** [`cli-logs.txt`](./cli-logs.txt)
* **Status:** Selesai & terverifikasi
* **Tujuan:** Membangun jaringan dua segmen terpisah antara `USER LAN` dan `SERVER ZONE` dengan *inter-subnet routing* di `ROUTER-CORE` (semua port switch pada VLAN 1 default), layanan DHCP/DNS/HTTP internal, serta manajemen jarak jauh aman melalui **SSH v2**.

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

*(Catatan visual: pada tangkapan layar Packet Tracer, label port `Fa0` sedikit menutupi nama `DNS-SRV`. Pemetaan lengkap port dan alamat dirujuk pada diagram Mermaid serta tabel di bawah.)*

## Rencana Pengalamatan

| Perangkat | Interface | Alamat IPv4 / Mask | Default Gateway | Peran / Konfigurasi Inti |
| :--- | :--- | :--- | :--- | :--- |
| `ROUTER-CORE` | `GigabitEthernet0/0` | `192.168.10.1/26` (`255.255.255.192`) | — | Gateway `USER LAN` (`up / up`, MAC `00D0.BAA7.C701`) |
| `ROUTER-CORE` | `GigabitEthernet0/1` | `192.168.20.1/28` (`255.255.255.240`) | — | Gateway `SERVER ZONE` (`up / up`, MAC `00D0.BAA7.C702`) |
| `DHCP-SRV` | `FastEthernet0` | `192.168.10.2/26` (Static) | `192.168.10.1` | DHCP aktif (`serverPool`: start `.10.10`, maks `41` user, rentang `.10.10–.10.50`, DNS `.20.10`) |
| `PC-ADMIN` | `FastEthernet0` | `192.168.10.10/26` (DHCP) | `192.168.10.1` | MAC `0060.3ECD.BDA4`, klien uji konektivitas & ARP |
| `PC-USER` | `FastEthernet0` | `192.168.10.11/26` (DHCP) | `192.168.10.1` | Link-Local `FE80::201:43FF:FE74:650D`, klien uji CLI/SSH awal & web browser |
| `DNS-SRV` | `FastEthernet0` | `192.168.20.10/28` (Static) | `192.168.20.1` | `DNS Service: On`, `A Record`: `portal.dc.local` → `192.168.20.11` |
| `WEB-SRV` | `FastEthernet0` | `192.168.20.11/28` (Static) | `192.168.20.1` | HTTP aktif (`index.html`: `<h1>LAB-DC-WEB-01 OK</h1>`) |

## Ringkasan Konfigurasi Inti

* **`ROUTER-CORE`:** Interface `Gig0/0` (`LINK-TO-SW-USER`) dan `Gig0/1` (`LINK-TO-SW-SERVER`) aktif (`up / up`); `Gig0/2` dan `Vlan1` tetap `administratively down / down`.
* **Akses SSH v2:** `ip domain-name dc.local`, `enable secret`, `username admin privilege 15 secret <REDACTED_LAB_PASSWORD>`, `crypto key generate rsa` (modulus `1024` bit untuk lab), `ip ssh version 2` (verifikasi `show ip ssh`: `SSH Enabled - version 2.0`, timeout `120 secs`, retries `3`), serta `line vty 0 4` diatur ke `login local` dan `transport input ssh` (Telnet diblokir).
* **Penyimpanan Konfigurasi:** `copy running-config startup-config` (`[OK]`).
* **Server (`Server-PT`):** Layanan DHCP, DNS, dan HTTP diaktifkan pada tab `Services`.

## Ringkasan Verifikasi

| Pemeriksaan | Sumber Uji | Hasil Tercatat |
| :--- | :--- | :--- |
| `ipconfig` / DHCP | `PC-USER` & `PC-ADMIN` | `PC-USER` mendapat `192.168.10.11/26` (GW `.10.1`); `PC-ADMIN` mendapat `192.168.10.10/26` (GW `.10.1`, DHCP `.10.2`, DNS `.20.10`) |
| `ping` tahap awal | `PC-USER` | `.10.1` 4/4 (`TTL=255`, avg `2ms`), `.20.10` 4/4 (`TTL=127`, avg `0ms`), `.20.11` 4/4 (`TTL=127`, avg `0ms`) |
| `tracert 192.168.20.11` | `PC-USER` | 2 *hop* (`192.168.10.1` → `192.168.20.11`, `Trace complete.`) |
| `nslookup portal.dc.local` | `PC-USER` | Server `192.168.20.10`, terjawab `192.168.20.11` |
| `ssh -l admin 192.168.10.1` | `PC-USER` | Login berhasil ke `ROUTER-CORE#` lalu keluar (`exit`) |
| `ping` & `arp -a` pelengkap | `PC-ADMIN` | `ping .20.11` (uji 1: paket 1 RTO akibat ARP awal, `25% loss`, `TTL=127`; uji ulang: 4/4 `0% loss`), `ping .20.10` (paket 1 RTO, `25% loss`, `TTL=127`), `ping .10.1` 4/4 (`TTL=255`, avg `1ms`), `ping .10.2` 4/4 (`TTL=128`, avg `0ms`), `arp -a` mencatat `.10.1 → 00d0.baa7.c701` |
| `show ip route` | `ROUTER-CORE` | `C 192.168.10.0/26` & `L 192.168.10.1/32` (`Gig0/0`); `C 192.168.20.0/28` & `L 192.168.20.1/32` (`Gig0/1`) |
| `show ip arp` ↔ `show mac address-table` | `ROUTER-CORE`, `SW-SERVER`, `SW-USER` | `SW-SERVER` (VLAN 1): `DNS-SRV` `.20.10` (`0010.110d.6d23`, `Fa0/1`), `WEB-SRV` `.20.11` (`0050.0f7a.a0b3`, `Fa0/2`), `ROUTER-CORE Gig0/1` `.20.1` (`00d0.baa7.c702`, `Gig0/1`). `SW-USER` (VLAN 1): `DHCP-SRV` (`00e0.a3a6.895b`, `Fa0/1`), `PC-ADMIN` (`0060.3ecd.bda4`, `Fa0/2`), `ROUTER-CORE Gig0/0` (`00d0.baa7.c701`, `Gig0/1`). `PC-USER` (`Fa0/3`) `connected` di `show interface status`, tetapi entri MAC-nya tidak tampak saat pengambilan tabel (tidak ada trafik baru / melewati *aging time* 300 detik) |
| Browser `http://portal.dc.local` | `PC-USER` | Menampilkan `LAB-DC-WEB-01 OK` |

![Web Portal Lab 01](./images/web-portal.png)

## Catatan Kendala & Pelajaran

* **Salah mode konfigurasi `ROUTER-CORE`:** `description LINK-TO-SW-USER` sempat diketik di `ROUTER-CORE(config)#` (memicu `% Invalid input detected at '^' marker.`) sebelum masuk ke `(config-if)#`.
* **Salah mode `show` di switch:** `show mac address-table` dan `show interface status` sempat diketik di `SW-SERVER(config)#` (memicu `% Invalid input`). Perintah `show` dijalankan di mode `#` (atau diawali `do` dari mode config).
* **Typo CLI:** `privilage` (seharusnya `privilege`), `exot` (seharusnya `exit`), dan `ex` sebelum `exit` saat keluar sesi SSH.
* **Timeout paket pertama `ping`:** `Request timed out.` pada paket ke-1 `ping 192.168.20.11` dan `ping 192.168.20.10` di `PC-ADMIN` konsisten dengan jeda resolusi ARP awal sebelum entri MAC tersimpan di cache.

[← Kembali ke Track 01](../README.md)
