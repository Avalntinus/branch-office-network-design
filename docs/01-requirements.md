# Kebutuhan

## Profil klien

**PT Sinar Andalas** — perusahaan distribusi barang, satu kantor pusat dua lantai,
sekitar 40 staf. Belum punya tim IT; jaringan dikelola serabutan oleh staf
operasional. Jaringan lama: satu switch tanpa VLAN, satu SSID tanpa password,
semua orang bisa membuka file keuangan di komputer admin.

## Kebutuhan fungsional

| Kode | Kebutuhan |
|---|---|
| F-01 | Setiap departemen terpisah secara logis (broadcast domain sendiri) |
| F-02 | Semua departemen bisa saling berkomunikasi lewat router, bukan lewat switch |
| F-03 | Ada satu server bersama untuk DNS, halaman intranet, dan log perangkat |
| F-04 | Wi-Fi tamu tersedia, tetapi tidak bisa menyentuh jaringan internal |
| F-05 | Komputer mendapat alamat otomatis (tidak ada IP yang diketik manual di PC) |
| F-06 | Semua perangkat bisa keluar internet lewat satu alamat publik |
| F-07 | Departemen keuangan hanya boleh membuka aplikasi di server aplikasi (HTTPS); server lain tertutup |
| F-08 | Perangkat hanya bisa dikelola lewat SSH, bukan Telnet |

## Kebutuhan non-fungsional

| Kode | Kebutuhan |
|---|---|
| N-01 | Tersedia jalur cadangan bila satu switch akses mati (STP menentukan jalur) |
| N-02 | Port akses tidak boleh menerima lebih dari satu MAC address (mencegah PC liar) |
| N-03 | Konfigurasi harus bisa dibuka ulang oleh orang lain tanpa alat tambahan |
| N-04 | Waktu dan log terpusat, supaya kejadian bisa ditelusuri |

## Batasan

- Perangkat yang dipakai adalah **simulator Packet Tracer**, bukan perangkat fisik.
  Konsekuensi dan bedanya dengan perangkat asli dicatat di `05-limitations.md`.
- Anggaran tidak dibahas; fokus pada desain dan konfigurasi.
- Tidak ada koneksi ke internet sungguhan: ISP disimulasikan dengan satu server
  pada alamat dokumentasi `203.0.113.0/30` (RFC 5737).

## Di luar cakupan

- VPN kantor cabang.
- Redundansi perangkat (dua router edge) — dibahas sebagai rekomendasi, tidak dibangun.
- Manajemen identitas (RADIUS/TACACS+).
