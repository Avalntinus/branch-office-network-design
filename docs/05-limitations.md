# Batasan

Dokumen ini mencatat apa yang **tidak** bisa dipercaya dari simulasi ini, supaya
pembaca tidak menyimpulkan lebih jauh dari yang sebenarnya dibuktikan.

## Batasan Packet Tracer

| Hal | Kenyataan di PT | Bedanya dengan perangkat asli |
|---|---|---|
| Throughput | Tidak ada trafik nyata; semua link terasa sama cepat | Di asli, trunk 100 Mbps di SW1 akan terasa, dan itulah alasan memakai Gigabit/EtherChannel |
| Waktu konvergensi | Bisa dipercepat lewat *Fast Forward* | Di asli, STP butuh 30–50 detik; perubahan itu terasa oleh pengguna |
| `show` command | Sebagian perintah tidak ada (`show spanning-tree root`, `no ip http server`) | IOS asli punya keduanya |
| Hash password | Hanya MD5 (`$1$`), `algorithm-type scrypt` tidak ada | IOS 15.x mendukung scrypt |
| Wi-Fi | WPA/WPA2 tidak bisa diatur lewat API; mengganti SSID memutus klien | Di asli, `wpa-psk` satu baris dan klien reconnect |
| Modul wireless di laptop | Tidak bisa dipasang lewat API (ditolak untuk semua slot) | Di asli, cukup pasang kartu |
| Kabel crossover | Digambar putus-putus di canvas | Hanya soal tampilan, bukan arti teknis |
| Server | Layanan HTTP/DNS disimulasikan, tanpa TLS sungguhan | Sertifikat, header, dan celah keamanan nyata tidak terwakili |

## Yang tidak dibangun

- **Redundansi perangkat.** Hanya ada satu router edge. Kalau R1 mati, internet
  mati untuk semua VLAN. Solusinya HSRP/VRRP dengan dua router — tidak dibangun
  karena menambah perangkat tanpa menambah pelajaran baru pada skala ini.
- **EtherChannel.** Link SW1–SW2 dan SW1–SW3 tunggal. Kalau salah satu putus,
  switch di bawahnya terputus total.
- **802.1X / RADIUS.** Port-security hanya mengunci MAC, bukan mengautentikasi
  pengguna. MAC bisa dipalsukan.
- **DHCP snooping dan Dynamic ARP Inspection.** Belum ada; di jaringan nyata ini
  yang mencegah rogue DHCP dan ARP spoofing.
- **IPv6.** Perangkat mengaktifkan link-local secara default, tetapi tidak ada
  skema alamat IPv6 yang dirancang.

## Yang perlu diverifikasi ulang sebelum dipakai sebagai acuan

- Nomor port dan nama interface mengikuti model di Packet Tracer; pada perangkat
  asli, `show ip interface brief` adalah sumber kebenaran, bukan dokumen ini.
- Alamat `203.0.113.0/30` adalah blok dokumentasi (RFC 5737). Jangan dipakai di
  jaringan sungguhan.
- Password lab ada di README dan **hanya untuk lab**. Jangan dipakai ulang.
