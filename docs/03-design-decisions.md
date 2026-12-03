# Keputusan Desain

Bagian ini menjelaskan **kenapa**, bukan apa. Konfigurasi yang tidak punya alasan
di sini kemungkinan besar tidak perlu ada.

## 1. Inter-VLAN di switch layer-3, bukan router-on-a-stick

**Dipilih:** 3560 sebagai core layer-3, gateway tiap VLAN berupa SVI (`interface Vlan10`,
dst), `ip routing` aktif.

| Aspek | Router-on-a-stick | SVI di switch L3 (dipakai) |
|---|---|---|
| Jalur data antar-VLAN | naik ke router lewat satu link trunk, kembali lagi | switching di backplane, tidak naik |
| Beban link | semua trafik VLAN lewat satu kabel | hanya trafik keluar jaringan |
| Konfigurasi | subinterface di router | SVI di switch, router cukup 1 link routed |
| Biaya perangkat | router dengan port cukup | switch L3 (lebih mahal dari L2, lebih murah dari router) |
| Cocok untuk | jaringan kecil, perangkat terbatas | jaringan dengan banyak VLAN dan trafik antar-VLAN tinggi |

Alasannya sederhana: di kantor ini trafik antar-departemen (Keuangan ke server,
Operasional ke Keuangan) lebih ramai daripada trafik ke internet. Menaruhnya di
switch menghindari satu kabel menjadi bottleneck dan menghindari router mengerjakan
pekerjaan yang bisa dikerjakan switch.

Router-on-a-stick tetap pilihan yang benar kalau perangkatnya hanya router dan
switch layer-2 — bukan "salah", hanya kurang tepat untuk skala ini.

## 2. Link SW1–R1 berupa routed port, bukan trunk

`interface GigabitEthernet0/1` di SW1 memakai `no switchport` dan diberi
`10.0.0.0/30`; R1 memakai `10.0.0.2/30`.

Kalau link ini dibuat trunk, R1 harus punya subinterface untuk **setiap** VLAN,
dan setiap VLAN baru berarti konfigurasi baru di router. Dengan routed port, R1
hanya tahu satu subnet transit dan satu rute ringkas:

```
ip route 192.168.0.0 255.255.0.0 10.0.0.1
```

Konsekuensinya: NAT hanya melihat satu titik masuk/keluar, dan ACL internal tidak
perlu diduplikasi di router. Batas tanggung jawab jadi jelas — switch mengurus
VLAN, router mengurus keluar-masuk internet.

## 3. DHCP di R1, relay di switch

Server DHCP ada di R1; SVI di SW1 memakai `ip helper-address 10.0.0.2`.

Kenapa tidak DHCP di tiap switch: satu pool per switch berarti tiga tempat yang
harus diubah kalau DNS atau gateway berubah. Dengan relay, semua kebijakan
alamat ada di satu perangkat.

Kenapa tidak DHCP di SW1 (yang juga layer-3): bisa, tetapi R1 sudah menjadi
satu-satunya perangkat yang wajib hidup untuk internet. Menambah peran DHCP di
sana tidak menambah titik kegagalan baru. Kalau nanti R1 dibuat redundan (HSRP),
DHCP ikut pindah ke pasangan router itu.

## 4. VLAN 999 sebagai native VLAN

Frame yang tidak bertag tidak boleh masuk ke VLAN yang berisi pengguna. Kalau
native VLAN dibiarkan default (VLAN 1), siapa pun yang menancapkan kabel ke port
trunk bisa "menebak" VLAN 1. Dengan native VLAN 999 yang tidak punya host dan
tidak punya SVI aktif, frame tak bertag berakhir di VLAN kosong.

## 5. ACL dipasang di SVI sumber, bukan di router

`KEUANGAN-IN` dipasang inbound di `interface Vlan10`, `GUEST-IN` di `interface Vlan99`.

Alasannya: menolak sedekat mungkin dengan sumber menghemat jalur — paket yang
ditolak tidak pernah menyeberang ke switch lain atau ke router. Kalau dipasang
di R1, paket sudah menempuh seluruh jalur sebelum dibuang, dan aturannya harus
ditulis untuk semua VLAN sekaligus.

Efek samping yang perlu diingat: ACL inbound di SVI juga memeriksa trafik **ke**
switch itu sendiri. Ini yang sempat jadi bug saat pembuatan (lihat
`04-test-plan.md`, bagian "kesalahan yang ditemukan").

## 6. Port-security: `restrict`, bukan `shutdown`

`restrict` mencatat pelanggaran dan membuang paket dari MAC asing, tanpa
mematikan port. Untuk lab dan demo, `shutdown` terlalu mudah membuat port mati
permanen karena perangkat diganti atau kabel dipindah. Di produksi, `shutdown`
lebih aman — dan itu yang akan saya pilih kalau ini jaringan sungguhan, dengan
syarat ada prosedur `errdisable recovery`.

## 7. STP: SW1 root primer, SW2/SW3 sekunder

SW1 diberi prioritas 24576, kedua switch akses 28672. Dengan begitu root bridge
selalu SW1 (dekat dengan gateway), dan kalau SW1 mati, SW2 yang menggantikan
karena prioritasnya lebih rendah dari SW3.

Tanpa ini, root bridge ditentukan MAC address — hasilnya acak dan bisa berubah
kalau perangkat diganti.

## 8. Wi-Fi tamu di VLAN terpisah, bukan SSID terpisah di jaringan yang sama

SSID tamu masuk ke VLAN 99 dan langsung kena `GUEST-IN`: hanya DNS internal yang
diizinkan, sisanya hanya boleh keluar internet. Memisahkan SSID saja tanpa VLAN
tidak menambah keamanan apa pun — tamu tetap satu broadcast domain dengan staf.

## Yang akan saya ubah kalau ini jaringan sungguhan

| Sekarang | Untuk produksi |
|---|---|
| R1 tunggal | Pasangan router + HSRP/VRRP |
| Link tunggal SW1–SW2/SW3 | EtherChannel (LACP) dua link per switch |
| Port-security statis sticky | 802.1X dengan RADIUS |
| DHCP tanpa proteksi | DHCP snooping + Dynamic ARP Inspection |
| VLAN manajemen menyatu | VLAN manajemen terpisah + ACL khusus |
| `enable secret` MD5 | `enable algorithm-type scrypt secret` (butuh IOS lebih baru) |
| Satu area datar | OSPF kalau ada cabang |
