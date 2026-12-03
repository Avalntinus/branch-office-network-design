# Bukti Pengujian (keluaran mentah)

Diambil dari perangkat yang hidup di Packet Tracer 9.0.1, 3 Desember 2026.

## DHCP leases (R1)

```
KEUANGAN      192.168.10.100   0060.5CA2.CAC3
KEUANGAN      192.168.10.101   00D0.FF37.114E
KEUANGAN      192.168.10.102   0001.42E3.ED81
OPERASIONAL   192.168.20.101   000C.8592.4663
OPERASIONAL   192.168.20.103   0060.3E39.E9D9
OPERASIONAL   192.168.20.105   000C.CF46.CA67
GUEST         192.168.99.100   0001.64B2.9522
GUEST         192.168.99.101   0060.3EB1.ADBA
```

## Ping antar-VLAN dan ke server

```
PC-KEU1 -> 192.168.10.1    4/4, 0% loss      (gateway)
PC-KEU1 -> 192.168.20.101  4/4, 0% loss      (antar-VLAN)
PC-OPS1 -> 192.168.10.100  4/4, 0% loss      (arah balik)
PC-KEU1 -> 192.168.30.10   4/4, 0% loss      (SRV1, TTL 127)
PC-KEU1 -> 192.168.30.11   0/4, 100% loss    (SRV2, ICMP diblokir ACL)
```

## HTTPS ke server aplikasi dari VLAN Keuangan

```
GET https://192.168.30.11
→ 200 OK
→ "Aplikasi Keuangan / HTTPS only"
```

ICMP diblokir, HTTPS tembus. Itu yang dimaksud aturan `permit tcp ... eq 443`
sebelum `deny ip`.

## Internet dan NAT (R1)

```
PC-KEU1 -> 203.0.113.1 : 3/4 balasan (paket pertama habis untuk ARP)

R1# show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 203.0.113.2:45    192.168.10.102:45  203.0.113.1:45     203.0.113.1:45
icmp 203.0.113.2:46    192.168.10.102:46  203.0.113.1:46     203.0.113.1:46
icmp 203.0.113.2:47    192.168.10.102:47  203.0.113.1:47     203.0.113.1:47
icmp 203.0.113.2:48    192.168.10.102:48  203.0.113.1:48     203.0.113.1:48
```

Empat host berbeda di empat VLAN keluar sebagai satu alamat: 203.0.113.2.

## Isolasi tamu (VLAN 99)

```
GT1 -> 192.168.10.100   0/4, tidak terjangkau
GT1 -> 192.168.30.10    0/4, tidak terjangkau (ICMP)
GT1 -> 203.0.113.1      terjangkau
GT1# nslookup intranet.sinar-andalas.local
   Server: 192.168.30.10
   Name:   intranet.sinar-andalas.local
   Address: 192.168.30.10
```

Tamu tetap bisa resolve DNS (UDP 53 diizinkan), tetapi tidak bisa menyentuh
jaringan internal.

## STP

```
SW1# show spanning-tree vlan 10
  Root ID    Priority 24586
             Address  00D0.BCD5.7A38
             This bridge is the root
  Fa0/23  Desg FWD
  Fa0/24  Desg FWD

SW2# show spanning-tree vlan 10
  Fa0/1   Desg FWD
  Fa0/2   Desg FWD
  Fa0/3   Desg FWD
  Fa0/24  Root FWD
```

## Port-security

```
SW2# show port-security
Secure Port  MaxSecureAddr  CurrentAddr  SecurityViolation  Security Action
             (Count)        (Count)      (Count)
Fa0/1        1              1            0                  Restrict
Fa0/2        1              1            0                  Restrict
Fa0/3        1              1            0                  Restrict
```

## SSH

```
R1# show ip ssh
SSH Enabled - version 2.0
Authentication timeout: 120 secs; Authentication retries: 3
```

## Audit keamanan

```
secure: false
devices_audited: 4
high: 0   medium: 4   low: 2

ENABLE_SECRET_WEAK_ALGO  (R1, SW1, SW2, SW3)  medium
  "enable secret uses MD5 (type 5), crackable offline"
USER_CREDENTIAL_WEAK_ALGO (R1, SW1)  low
  "local user 'admin' uses MD5 (type 5)"
```

Temuan ini tidak bisa diperbaiki di Packet Tracer karena `algorithm-type scrypt`
tidak tersedia. Di perangkat asli, dua baris itulah yang diganti.
