# Rencana Pengalamatan

Semua subnet memakai topeng /24 kecuali tautan antar-perangkat, yang memakai /30
supaya hanya dua alamat terpakai.

## Perangkat

| Nama | Model | Peran |
|---|---|---|
| ISP-DNS | Server-PT | Simulasi internet + DNS publik (203.0.113.1) |
| R1 | Cisco 2911 | Edge: NAT, DHCP, routing keluar |
| SW1 | Cisco 3560-24PS | Core layer-3: inter-VLAN, ACL, trunk |
| SW2 | Cisco 2960-24TT | Access lantai 1 (Keuangan) |
| SW3 | Cisco 2960-24TT | Access lantai 2 (Operasional) |
| SRV1 | Server-PT | DNS internal, HTTP intranet, syslog |
| SRV2 | Server-PT | Server aplikasi (hanya HTTPS untuk Keuangan) |
| AP1 | AccessPoint-PT | Wi-Fi tamu |
| PC-KEU1..3 | PC-PT | Staf keuangan |
| PC-OPS1..3 | PC-PT | Staf operasional |
| GT1..2 | SMARTPHONE-PT | Tamu, lewat Wi-Fi (VLAN 99) |

## VLAN

| VLAN | Nama | Subnet | Gateway | DHCP |
|---|---|---|---|---|
| 10 | Keuangan | 192.168.10.0/24 | 192.168.10.1 (SVI SW1) | .100–.199 |
| 20 | Operasional | 192.168.20.0/24 | 192.168.20.1 (SVI SW1) | .100–.199 |
| 30 | Server | 192.168.30.0/24 | 192.168.30.1 (SVI SW1) | statis |
| 99 | Guest | 192.168.99.0/24 | 192.168.99.1 (SVI SW1) | .100–.150 |
| 999 | Native (tidak dipakai) | — | — | — |

VLAN 999 dipakai sebagai native VLAN trunk: frame tanpa tag tidak pernah masuk
ke VLAN yang berisi pengguna.

## Alamat statis

| Perangkat | Alamat | Gateway | Catatan |
|---|---|---|---|
| ISP-DNS | 203.0.113.1/30 | 203.0.113.2 | Simulasi router ISP |
| R1 G0/0 | 203.0.113.2/30 | — | Sisi luar (NAT outside) |
| R1 G0/1 | 10.0.0.2/30 | — | Sisi dalam (NAT inside) |
| SW1 G0/1 | 10.0.0.1/30 | 10.0.0.2 | Routed port, bukan trunk |
| SRV1 | 192.168.30.10/24 | 192.168.30.1 | DNS + HTTP + syslog |
| SRV2 | 192.168.30.11/24 | 192.168.30.1 | Aplikasi, hanya 443 |

## Peta port

### R1

| Port | Sambungan | Alamat |
|---|---|---|
| G0/0 | ISP-DNS Fa0 | 203.0.113.2/30 |
| G0/1 | SW1 G0/1 | 10.0.0.2/30 |

### SW1

| Port | Sambungan | Mode |
|---|---|---|
| G0/1 | R1 G0/1 | `no switchport`, 10.0.0.1/30 |
| Fa0/1 | SRV1 | access VLAN 30 |
| Fa0/2 | AP1 | access VLAN 99 |
| Fa0/3 | SRV2 | access VLAN 30 |
| Fa0/23 | SW2 Fa0/24 | trunk, native 999 |
| Fa0/24 | SW3 Fa0/24 | trunk, native 999 |

### SW2 (Keuangan)

| Port | Sambungan | Mode |
|---|---|---|
| Fa0/24 | SW1 Fa0/23 | trunk, native 999 |
| Fa0/1 | PC-KEU1 | access VLAN 10, port-security |
| Fa0/2 | PC-KEU2 | access VLAN 10, port-security |
| Fa0/3 | PC-KEU3 | access VLAN 10, port-security |

### SW3 (Operasional)

| Port | Sambungan | Mode |
|---|---|---|
| Fa0/24 | SW1 Fa0/24 | trunk, native 999 |
| Fa0/1 | PC-OPS1 | access VLAN 20, port-security |
| Fa0/2 | PC-OPS2 | access VLAN 20, port-security |
| Fa0/3 | PC-OPS3 | access VLAN 20, port-security |

## DHCP

Server DHCP ada di **R1**, bukan di switch. SVI di SW1 memakai `ip helper-address
10.0.0.2` untuk meneruskan permintaan DHCP dari tiap VLAN — ini yang membuat satu
server bisa melayani empat subnet sekaligus.

| Pool | Network | Gateway | DNS |
|---|---|---|---|
| KEUANGAN | 192.168.10.0/24 | 192.168.10.1 | 192.168.30.10 |
| OPERASIONAL | 192.168.20.0/24 | 192.168.20.1 | 192.168.30.10 |
| GUEST | 192.168.99.0/24 | 192.168.99.1 | 192.168.30.10 |

## NAT

R1 memakai PAT (overload) pada G0/0:

```
access-list 1 permit 192.168.0.0 0.0.255.255
ip nat inside source list 1 interface GigabitEthernet0/0 overload
```

Empat subnet internal tampil sebagai satu alamat, 203.0.113.2.

## Routing

| Perangkat | Rute |
|---|---|
| SW1 | `ip routing`, default → 10.0.0.2 |
| R1 | default → 203.0.113.1, dan `192.168.0.0/16` → 10.0.0.1 |
| Host | default gateway sesuai VLAN |
