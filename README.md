# Jaringan Kantor Dua Lantai — Desain & Implementasi

Desain jaringan untuk kantor pusat dua lantai (40 staf, 3 departemen), dibangun
dan diuji di **Cisco Packet Tracer 9.0.1**. Fokusnya bukan "bisa ping", tetapi
keputusan desain yang bisa dipertanggungjawabkan: kenapa layer-3 switch, kenapa
routed port, kenapa ACL di SVI, dan apa yang sengaja tidak dibangun.

> **TL;DR (EN)** — A two-floor branch office built in Cisco Packet Tracer 9.0.1:
> four VLANs on a layer-3 core switch, 802.1Q trunks with an unused native VLAN,
> DHCP relay to a single edge router, PAT to a simulated ISP, and two ACLs (guest
> isolation, finance restricted to one HTTPS app server). Every claim is backed by
> a test in [`docs/04-test-plan.md`](docs/04-test-plan.md), including the bug found
> during the build.

![Topologi](diagrams/topology.png)

*Garis putus-putus adalah kabel crossover (konvensi gambar Packet Tracer), bukan
koneksi nirkabel.*

## Perangkat

| Perangkat | Model | Peran |
|---|---|---|
| R1 | 2911 | Edge: NAT/PAT, DHCP, default route |
| SW1 | 3560-24PS | Core layer-3: SVI, routing antar-VLAN, ACL, DHCP relay |
| SW2 | 2960-24TT | Access lantai 1 (Keuangan) |
| SW3 | 2960-24TT | Access lantai 2 (Operasional) |
| SRV1 | Server-PT | DNS internal, HTTP intranet |
| SRV2 | Server-PT | Server aplikasi (HTTPS) |
| AP1 | AccessPoint-PT | Wi-Fi tamu |
| 6 PC + 2 smartphone | PC-PT / SMARTPHONE-PT | Staf dan tamu |

## VLAN

| VLAN | Nama | Subnet | Gateway | DHCP |
|---|---|---|---|---|
| 10 | Keuangan | 192.168.10.0/24 | SVI SW1 | relay ke R1 |
| 20 | Operasional | 192.168.20.0/24 | SVI SW1 | relay ke R1 |
| 30 | Server | 192.168.30.0/24 | SVI SW1 | statis |
| 99 | Guest | 192.168.99.0/24 | SVI SW1 | relay ke R1 |
| 999 | Native (kosong) | — | — | — |

Tautan SW1–R1 memakai /30 (`10.0.0.0/30`) sebagai routed port, bukan trunk.
Alamat WAN memakai blok dokumentasi `203.0.113.0/30`.

## Yang dibuktikan

| Kemampuan | Bukti |
|---|---|
| Inter-VLAN routing di switch L3 | Tes 5–6: ping antar-VLAN dua arah |
| Trunk 802.1Q + native VLAN terpisah | `show interfaces trunk` (SW1: Fa0/23–24, native 999) |
| DHCP relay dari satu server | Tes 1–3: 8 lease di tiga VLAN |
| PAT ke satu alamat publik | Tes 10: tabel NAT, 4 host → 203.0.113.2 |
| ACL isolasi tamu | Tes 11–14: tamu hanya internet + DNS |
| ACL Keuangan → satu server | Tes 8–9: ICMP ditolak, HTTPS tembus |
| Port-security | Tes 17: 1 MAC per port, violation restrict |
| STP deterministik | Tes 15: SW1 root, SW2/SW3 sekunder |
| Manajemen SSH saja | Tes 16: `show ip ssh` → v2.0, Telnet tidak diterima |

## Cara membuka

**Paling cepat:** buka `packet-tracer/sinar-andalas-network.pkt` dengan Packet
Tracer 9.x. Semua perangkat sudah terkonfigurasi; host memakai DHCP, jadi tunggu
beberapa detik setelah file terbuka.

**Membangun ulang dari nol:** tempel isi `configs/` ke perangkat yang sesuai,
urutannya R1 → SW1 → SW2 → SW3, lalu set tiap PC ke DHCP. Konfigurasi di repo
sudah dinormalisasi (Packet Tracer mencetak daftar VLAN terpotong per baris) dan
hash password dihapus.

Password lab (jangan dipakai di luar lab):

```
enable secret  : Class12345
user lokal     : admin / Admin12345
```

## Struktur repo

```
.
├── README.md
├── docs/
│   ├── 01-requirements.md      kebutuhan dan batasan klien
│   ├── 02-addressing-plan.md   tabel alamat, peta port, DHCP, NAT
│   ├── 03-design-decisions.md  alasan tiap keputusan + trade-off
│   ├── 04-test-plan.md         18 tes, hasil, dan bug yang ditemukan
│   └── 05-limitations.md       apa yang tidak bisa dipercaya dari simulasi
├── configs/                    running-config yang sudah dirapikan
├── diagrams/topology.png
├── evidence/verification.md    keluaran mentah show/ping
└── packet-tracer/*.pkt
```

## Batasan

Ini simulasi. Throughput, waktu konvergensi, dan ketahanan perangkat tidak
terwakili. Beberapa perintah IOS tidak ada di Packet Tracer, dan Wi-Fi tidak bisa
memakai WPA lewat API. Daftar lengkap beserta bedanya dengan perangkat asli ada
di [`docs/05-limitations.md`](docs/05-limitations.md).

## Catatan

Desain ini sengaja menyertakan kesalahan yang terjadi saat pembangunan (wildcard
ACL yang terlalu lebar sampai memblokir gateway) di
[`docs/04-test-plan.md`](docs/04-test-plan.md). Membaca ulang aturan ACL dan
memeriksa penghitung `match` setelah dipasang adalah kebiasaan yang saya bawa
dari situ.
