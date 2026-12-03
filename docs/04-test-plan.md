# Rencana dan Hasil Pengujian

Semua pengujian dijalankan pada **Cisco Packet Tracer 9.0.1** (Linux), topologi
`packet-tracer/sinar-andalas-network.pkt`, tanggal 3 Desember 2026.

Status **LULUS** berarti hasil sesuai harapan desain. Tes yang memang harus gagal
(pembuktian ACL) tetap ditandai LULUS — karena yang diuji adalah penolakannya.

## Hasil

| # | Yang diuji | Cara | Hasil | Status |
|---|---|---|---|---|
| 1 | DHCP VLAN 10 | PC Keuangan minta alamat | 3 lease: .100, .101, .102 | LULUS |
| 2 | DHCP VLAN 20 | PC Operasional minta alamat | 3 lease: .101, .103, .105 | LULUS |
| 3 | DHCP VLAN 99 lewat Wi-Fi | 2 smartphone tamu | lease .100 dan .101 | LULUS |
| 4 | Gateway terjangkau | PC-KEU1 → 192.168.10.1 | 4/4 balasan, 0% loss | LULUS |
| 5 | Antar-VLAN | PC-KEU1 → PC-OPS1 (.20.101) | 4/4 balasan, 0% loss | LULUS |
| 6 | Antar-VLAN arah balik | PC-OPS1 → PC-KEU2 (.10.100) | 4/4 balasan, 0% loss | LULUS |
| 7 | Keuangan → server bersama | PC-KEU1 → SRV1 (.30.10) | 4/4 balasan, TTL 127 | LULUS |
| 8 | Keuangan → server aplikasi, ICMP | PC-KEU1 → SRV2 (.30.11) | 0/4, 100% loss | LULUS (diblokir sesuai desain) |
| 9 | Keuangan → server aplikasi, HTTPS | browser PC-KEU1 → `https://192.168.30.11` | halaman "Aplikasi Keuangan" terbuka | LULUS |
| 10 | Internet + NAT | PC-KEU1 → 203.0.113.1 | 3/4 balasan (paket pertama untuk ARP), entri NAT muncul | LULUS |
| 11 | Isolasi tamu | GT1 → 192.168.10.100 | 0/4, tidak terjangkau | LULUS (diblokir) |
| 12 | Tamu → server internal | GT1 → 192.168.30.10 (ICMP) | 0/4, tidak terjangkau | LULUS (diblokir) |
| 13 | Tamu → internet | GT1 → 203.0.113.1 | terjangkau | LULUS |
| 14 | DNS untuk tamu | GT1 `nslookup intranet.sinar-andalas.local` | 192.168.30.10 | LULUS |
| 15 | Root bridge STP | `show spanning-tree vlan 10` di SW1 | "This bridge is the root", prioritas 24586 | LULUS |
| 16 | SSH aktif | `show ip ssh` di R1 | SSH v2.0 enabled | LULUS |
| 17 | Port-security | `show port-security` di SW2 | 3 port, 1 MAC per port, 0 pelanggaran | LULUS |
| 18 | Audit keamanan | `pt_audit_security` | 0 high, 4 medium, 2 low | CATATAN |

Butir 18: semua temuan berisi `enable secret` yang masih MD5 dan user lokal MD5.
Ini batas IOS 12.2/15.1 di Packet Tracer — `algorithm-type scrypt` tidak tersedia.
Di perangkat asli, dua baris itu yang saya ubah. Temuannya saya biarkan terlihat,
bukan disembunyikan.

## Bukti mentah

Ada di `evidence/verification.md`: keluaran `show ip nat translations`,
`show spanning-tree`, `show port-security`, `show ip ssh`, daftar lease DHCP, dan
hasil audit.

## Kesalahan yang ditemukan saat pembangunan

Bagian ini sengaja ditulis. Yang membuat desain ini bisa dipercaya bukan karena
sekali jadi, tetapi karena kesalahannya ditemukan dan diperbaiki.

### 1. Wildcard ACL terlalu lebar (bug nyata)

Aturan yang saya tulis awalnya:

```
deny ip 192.168.10.0 0.0.0.255 192.168.0.0 0.0.255.255
```

Maksudnya menolak Keuangan ke VLAN Server (`192.168.30.0/24`). Yang tertulis
justru menolak Keuangan ke **seluruh** `192.168.0.0/16` — termasuk gateway-nya
sendiri dan VLAN 20.

Gejalanya: ping ke gateway dijawab "Destination host unreachable", dan
`show ip access-lists` menunjukkan 28 paket kena aturan deny. Perbaikannya:

```
deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
```

Pelajaran: wildcard ACL dibaca sebagai kebalikan netmask. `0.0.255.255` berarti
/16, bukan /24. Selalu baca ulang aturan sebelum dipasang, dan periksa penghitung
match setelah dipasang.

### 2. `crypto key generate rsa modulus 1024` ditolak PT

Packet Tracer hanya menerima bentuk `crypto key generate rsa general-keys modulus
1024`, dan itu pun menuntut `ip domain-name` sudah diisi lebih dulu.

### 3. `no ip http server` tidak dikenal di 3560

Perintah ini ada di IOS asli tetapi tidak di model 3560 Packet Tracer. Tidak
berpengaruh ke desain, hanya tidak bisa didemokan.

### 4. `switchport trunk encapsulation dot1q` ditolak di 2960

Wajar: 2960 hanya mendukung dot1q, jadi perintahnya tidak ada. Di 3560 perintah
ini wajib sebelum `switchport mode trunk`.

### 5. Mengganti SSID memutus klien Wi-Fi

Setelah SSID diubah lewat API, kedua smartphone kehilangan asosiasi dan jatuh ke
alamat 169.254.x. SSID dikembalikan ke `Default` dan keduanya langsung mendapat
lease. Ini keterbatasan Packet Tracer, bukan desain — dicatat di
`05-limitations.md`.
