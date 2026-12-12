# Praktikum Final Jaringan Komputer

**Prefix kelompok: `192.198.0.0/22` | RouterOS v7 | GNS3 dan RouterBOARD fisik**

Panduan belajar dan implementasi berdasarkan Praktikum Final (hlm. 2–7) dan Pra-Praktikum Modul 5 (hlm. 3–23). Gunakan sesuai izin asdos; dokumen final sendiri mencantumkan larangan LLM untuk menjawab soal. Konfigurasi di bawah merupakan rancangan yang perlu diuji, bukan hasil pengujian aktual.

> **Penting:** `192.198.0.0/22` bukan blok private RFC 1918. Gunakan hanya pada topologi praktikum sesuai penugasan, jangan mengiklankannya ke jaringan luar. Akses ke alamat publik yang bertabrakan dengan blok internal dapat terganggu. WAN tetap memakai alamat yang diterima dari DHCP ITS.

## 1. Urutan pengerjaan

1. Buat topologi GNS3 dan hitung VLSM.
2. Reset router, beri identitas dan IP interface, termasuk backbone.
3. Konfigurasi DHCP server LAN dan static lease Yan.
4. Konfigurasi OSPF, uji semua client saling ping.
5. Konfigurasi DHCP client WAN, NAT masquerade, dan default route OSPF.
6. Konfigurasi BIND dan NGINX, distribusikan DNS lewat DHCP.
7. Terapkan firewall dan uji policy.
8. Backup dan export konfigurasi.
9. Pindahkan ke RouterBOARD, setup Windows/WinBox dan VM Ubuntu bridged, sesuaikan MAC, uji ulang.

## 2. Topologi dan kabel

```text
                   RhodesIsland          Laterano
                        |                   |
                      ether1              ether4
NAT1 / WAN ITS -- e4 -- R1 -- e3/e3 ------- R3 -- e1 -- SRV-Yan
                        |  \               / |
                        |   e2           e2  |
                        |     \         /    |
                        |      e2 R2 e3      |
                        |         |          |
                        |        e4          |
                        |       Ursus        |
                        e5       e5         e5
                         \        |        /
                          +-- SW-Backbone -+
                                    |
                         Laptop 1 (WinBox, fisik)
```

Gunakan tabel port berikut sebagai acuan utama (gambar di atas hanya skematis).

| Link | Ujung pertama | Ujung kedua |
|---|---|---|
| RhodesIsland | R1 ether1 | PC RhodesIsland |
| R1–R2 | R1 ether2 | R2 ether2 |
| R1–R3 | R1 ether3 | R3 ether3 |
| R2–R3 | R2 ether3 | R3 ether2 |
| Ursus | R2 ether4 | PC Ursus |
| Yan | R3 ether1 | SRV-Yan / Ethernet laptop 2 |
| Laterano | R3 ether4 | PC Laterano |
| Backbone | R1, R2, R3 ether5 | Switch Mercusys (port bebas) |
| Manajemen fisik | Ethernet laptop 1 | Switch Mercusys |
| WAN | R1 ether4 | NAT1 (GNS3) atau WAN ITS (fisik) |

GNS3: tambah tiga MikroTik CHR (minimal 5 adapter), empat netics-pc, satu Ethernet switch, dan NAT1. R2 ether1 tidak digunakan. Jangan menyalin pemetaan port pra-praktikum, karena topologinya berbeda.

## 3. VLSM

Network induk `192.198.0.0/22` (mask `255.255.252.0`), rentang `192.198.0.0`–`192.198.3.255`, 1024 alamat.

- Usable IP subnet biasa: `2^h - 2`, dengan `h = 32 - prefix`.
- Kapasitas LAN untuk komputer setelah satu gateway: `2^h - 3`.
- Gateway adalah IP interface router, bukan network address.
- Backbone membutuhkan minimal `2^(3+1) = 16` usable interface. /28 hanya punya 14 usable IP, sehingga gunakan /27 (30 usable IP).
- Link PTP memakai /30 (2 usable IP).

### Tabel alokasi

| Segmen | Kebutuhan | Prefix | Network | Broadcast | Pool DHCP | Jumlah pool |
|---|---:|---|---|---|---|---:|
| RhodesIsland | 220 + 1 GW | /24 | 192.198.0.0 | 192.198.0.255 | 192.198.0.10–192.198.0.254 | 245 |
| Ursus | 150 + 1 GW | /24 | 192.198.1.0 | 192.198.1.255 | 192.198.1.10–192.198.1.254 | 245 |
| Laterano | 75 + 1 GW | /25 | 192.198.2.0 | 192.198.2.127 | 192.198.2.10–192.198.2.126 | 117 |
| Yan | 20 + 1 GW | /27 | 192.198.2.128 | 192.198.2.159 | 192.198.2.134–192.198.2.158 | 25 |
| Backbone | ≥16 interface | /27 | 192.198.2.160 | 192.198.2.191 | - | - |
| R1–R2 | 2 | /30 | 192.198.2.192 | 192.198.2.195 | - | - |
| R1–R3 | 2 | /30 | 192.198.2.196 | 192.198.2.199 | - | - |
| R2–R3 | 2 | /30 | 192.198.2.200 | 192.198.2.203 | - | - |

SRV-Yan: **192.198.2.130/27**, gateway **192.198.2.129**. IP .130 berada di luar pool, tetapi masih dalam subnet Yan. Alokasi memakai 716 alamat dari 1024; sisa 308 alamat mulai 192.198.2.204 hingga 192.198.3.255 (belum dialokasikan, bukan satu subnet tersendiri).

| Prefix | Subnet mask | Usable IP |
|---|---|---:|
| /22 | 255.255.252.0 | 1022 |
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /27 | 255.255.255.224 | 30 |
| /30 | 255.255.255.252 | 2 |

### IP setiap interface

| Interface | R1 | R2 | R3 |
|---|---|---|---|
| ether1 | 192.198.0.1/24 | - | 192.198.2.129/27 |
| ether2 | 192.198.2.193/30 | 192.198.2.194/30 | 192.198.2.202/30 |
| ether3 | 192.198.2.197/30 | 192.198.2.201/30 | 192.198.2.198/30 |
| ether4 | DHCP client WAN | 192.198.1.1/24 | 192.198.2.1/25 |
| ether5 | 192.198.2.161/27 | 192.198.2.162/27 | 192.198.2.163/27 |

Laptop manajemen: `192.198.2.164/27` (mask `255.255.255.224`), tanpa gateway/DNS jika hanya untuk manajemen lokal.

## 4. Reset dan bridge bawaan MikroTik

Pada perangkat yang memang diizinkan untuk di-reset, lakukan satu per satu sebelum seluruh kabel dipasang. Bridge bawaan dapat menggabungkan beberapa ether menjadi satu LAN; praktikum membutuhkan interface routing yang terpisah.

WinBox: **System → Reset Configuration → No Default Configuration → Reset Configuration**. Atau terminal:

```routeros
/system reset-configuration no-defaults=yes
```

Router reboot. Masuk kembali via console GNS3 atau MAC WinBox (jika tersedia). Jangan menjalankan reset pada router produksi. Jika MAC WinBox tidak muncul, cek koneksi langsung dan prosedur akses yang disediakan asdos.

```routeros
/interface print
/interface bridge print
/interface bridge port print
/ip address print
```

Jika reset tanpa default berhasil, tidak perlu menghapus bridge lagi. Bila terpaksa membersihkan konfigurasi lama secara manual, periksa dan lepaskan port dari bridge dahulu (contoh untuk bridge bernama `bridge`):

```routeros
/interface bridge port remove [find where bridge=bridge]
/interface bridge remove [find where name=bridge]
```

Hanya lakukan pada perangkat lab setelah memastikan tidak ada konfigurasi penting; penghapusan bridge dapat memutus sesi WinBox dan tidak otomatis membersihkan semua DHCP/IP/firewall lama. Lebih disarankan reset bersih. **Bridge MikroTik berbeda dari bridged adapter VirtualBox, yang justru harus diaktifkan.**

## 5. Identitas, backbone dan akses Windows

R1:

```routeros
/system identity set name=R1
/ip address add address=192.198.2.161/27 interface=ether5 comment="Backbone"
```

R2:

```routeros
/system identity set name=R2
/ip address add address=192.198.2.162/27 interface=ether5 comment="Backbone"
```

R3:

```routeros
/system identity set name=R3
/ip address add address=192.198.2.163/27 interface=ether5 comment="Backbone"
```

Hubungkan ketiga ether5 ke switch. Di fisik, hubungkan Ethernet laptop 1 ke port switch keempat. Switch unmanaged tidak perlu dikonfigurasi.

### Setting Windows (laptop WinBox)

1. Tekan `Win + R`, ketik `ncpa.cpl`.
2. Klik kanan adapter **Ethernet fisik → Properties → Internet Protocol Version 4 (TCP/IPv4) → Properties**.
3. Pilih **Use the following IP address**.
4. IP `192.198.2.164`, subnet mask `255.255.255.224`, gateway dan DNS kosong.
5. Klik OK. Pastikan adapter Ethernet aktif; bila ada konflik rute, periksa VPN/Wi-Fi.

Tidak perlu membuat Network Bridge di Windows untuk laptop manajemen. Setelah praktikum kembalikan pengaturan Ethernet ke automatic DHCP jika sebelumnya demikian.

Uji pada Windows CMD:

```cmd
ipconfig
ping 192.198.2.161
ping 192.198.2.162
ping 192.198.2.163
```

Uji dari R1:

```routeros
/ping 192.198.2.162 src-address=192.198.2.161 count=3
/ping 192.198.2.163 src-address=192.198.2.161 count=3
```

Buka WinBox dan koneksikan ke tiga IP backbone. Backbone adalah jaringan manajemen bersama, bukan OSPF Area 0; koneksi ini tidak membutuhkan OSPF atau DHCP.

## 6. IP interface selain backbone

Jalankan hanya sekali pada masing-masing router (IP ether5 sudah dibuat).

### R1

```routeros
/ip address
add address=192.198.0.1/24 interface=ether1 comment="RhodesIsland"
add address=192.198.2.193/30 interface=ether2 comment="R1-R2"
add address=192.198.2.197/30 interface=ether3 comment="R1-R3"
```

### R2

```routeros
/ip address
add address=192.198.2.194/30 interface=ether2 comment="R2-R1"
add address=192.198.2.201/30 interface=ether3 comment="R2-R3"
add address=192.198.1.1/24 interface=ether4 comment="Ursus"
```

### R3

```routeros
/ip address
add address=192.198.2.129/27 interface=ether1 comment="Yan"
add address=192.198.2.202/30 interface=ether2 comment="R3-R2"
add address=192.198.2.198/30 interface=ether3 comment="R3-R1"
add address=192.198.2.1/25 interface=ether4 comment="Laterano"
```

Cek `/ip address print`, `/ip route print`, `/interface print`. Connected route dibuat otomatis jika interface aktif. Uji R1 ke `192.198.2.194` dan `192.198.2.198`; R2 ke `192.198.2.202`. WAN R1 ether4 belum diberi IP manual.

## 7. DHCP Server

DHCP Server berjalan di MikroTik. Pool = stok IP; server = interface pembagi; network = informasi subnet, gateway, DNS. Empat DHCP server untuk empat LAN. Untuk sementara DNS belum ditetapkan sampai BIND siap.

### R1: RhodesIsland

```routeros
/ip pool add name=pool-rhodes ranges=192.198.0.10-192.198.0.254
/ip dhcp-server add name=dhcp-rhodes interface=ether1 address-pool=pool-rhodes lease-time=1h disabled=no
/ip dhcp-server network add address=192.198.0.0/24 gateway=192.198.0.1
```

### R2: Ursus

```routeros
/ip pool add name=pool-ursus ranges=192.198.1.10-192.198.1.254
/ip dhcp-server add name=dhcp-ursus interface=ether4 address-pool=pool-ursus lease-time=1h disabled=no
/ip dhcp-server network add address=192.198.1.0/24 gateway=192.198.1.1
```

### R3: Yan dan Laterano

```routeros
/ip pool add name=pool-yan ranges=192.198.2.134-192.198.2.158
/ip pool add name=pool-laterano ranges=192.198.2.10-192.198.2.126
/ip dhcp-server add name=dhcp-yan interface=ether1 address-pool=pool-yan lease-time=1h disabled=no
/ip dhcp-server add name=dhcp-laterano interface=ether4 address-pool=pool-laterano lease-time=1h disabled=no
/ip dhcp-server network add address=192.198.2.128/27 gateway=192.198.2.129
/ip dhcp-server network add address=192.198.2.0/25 gateway=192.198.2.1
```

### Static lease SRV-Yan

Di terminal netics-pc (GNS3) atau VM Ubuntu (fisik):

```bash
ip link
ip -br addr
```

Catat MAC interface yang benar (bukan MAC laptop Windows). Ganti `AA:BB:CC:DD:EE:FF` dengan MAC tersebut pada R3:

```routeros
/ip dhcp-server lease add address=192.198.2.130 mac-address=AA:BB:CC:DD:EE:FF server=dhcp-yan comment="SRV-Yan"
```

Jika Yan sudah memperoleh dynamic lease, hapus lease lama yang sesuai atau ubah menjadi static dan atur alamat .130, jangan buat dua lease yang konflik. Pastikan client memperbarui DHCP.

Di netics-pc GNS3 (sesuaikan `eth0` dengan `ip -br link`):

```sh
ip addr flush dev eth0
udhcpc -i eth0 -q
ip -br addr
ip route
```

Di Windows client: IPv4 automatic IP/DNS, kemudian `ipconfig /release`, `ipconfig /renew`, `ipconfig /all`. Di Ubuntu lihat bagian VM di bawah. Jangan jalankan flush pada interface manajemen jarak jauh yang sedang dipakai.

Cek setiap router:

```routeros
/ip pool print
/ip dhcp-server print
/ip dhcp-server network print
/ip dhcp-server lease print
```

Pastikan setiap client mendapat IP dari subnet yang benar, gateway benar, dan SRV-Yan selalu .130 dengan lease `bound`. Ping gateway masing-masing. Belum semua subnet saling terjangkau sebelum OSPF.

## 8. Routing table dan OSPF

Router tahu subnet yang terhubung langsung dari IP/prefix interface (connected route). OSPF menyebarkan informasi network/prefix dan topologi, menghitung rute terbaik berdasarkan cost, lalu memasukkannya ke routing table. Tidak perlu static route antar-router.

### R1

```routeros
/routing ospf instance add name=ospf1 version=2 router-id=1.1.1.1
/routing ospf area add name=backbone area-id=0.0.0.0 instance=ospf1
/routing ospf interface-template
add area=backbone interfaces=ether2 type=ptp
add area=backbone interfaces=ether3 type=ptp
add area=backbone interfaces=ether1 passive
add area=backbone interfaces=ether5 passive
```

### R2

```routeros
/routing ospf instance add name=ospf1 version=2 router-id=2.2.2.2
/routing ospf area add name=backbone area-id=0.0.0.0 instance=ospf1
/routing ospf interface-template
add area=backbone interfaces=ether2 type=ptp
add area=backbone interfaces=ether3 type=ptp
add area=backbone interfaces=ether4 passive
add area=backbone interfaces=ether5 passive
```

### R3

```routeros
/routing ospf instance add name=ospf1 version=2 router-id=3.3.3.3
/routing ospf area add name=backbone area-id=0.0.0.0 instance=ospf1
/routing ospf interface-template
add area=backbone interfaces=ether2 type=ptp
add area=backbone interfaces=ether3 type=ptp
add area=backbone interfaces=ether1 passive
add area=backbone interfaces=ether4 passive
add area=backbone interfaces=ether5 passive
```

Router ID hanyalah identitas OSPF, tidak perlu menjadi IP interface. PTP membentuk neighbor; passive tetap mengiklankan subnet tanpa OSPF Hello pada port tersebut. R1 ether4 (WAN) tidak dimasukkan ke OSPF.

### Verifikasi

```routeros
/routing ospf neighbor print
/routing ospf interface print
/ip route print
/ip route print where ospf
```

Setiap router idealnya memiliki dua neighbor `Full`. Pastikan tidak ada static route antar-router. Ping seluruh pasangan client sebelum firewall (gunakan IP lease aktual). Untuk menguji redundansi, putuskan satu link PTP dalam simulasi, tunggu konvergensi, uji kembali, lalu sambungkan. Jangan memutus WAN atau backbone tanpa alasan.

## 9. WAN, default route, dan NAT (R1 saja)

GNS3: sambungkan NAT1 ke R1 ether4. Fisik: sambungkan kabel WAN ITS ke R1 ether4.

```routeros
/ip dhcp-client add interface=ether4 disabled=no add-default-route=yes
/ip firewall nat add chain=srcnat out-interface=ether4 action=masquerade comment="NAT WAN"
/routing ospf instance set [find where name=ospf1] originate-default=if-installed
```

- DHCP client meminta IP dan gateway WAN.
- Default route `0.0.0.0/0` digunakan jika tidak ada route lebih spesifik.
- Masquerade menerjemahkan source IP paket yang keluar ether4 menjadi IP WAN R1. Connection tracking menangani translasi paket balasan.
- `originate-default=if-installed` mengumumkan default route ke R2/R3 ketika tersedia.

```routeros
/ip dhcp-client print
/ip route print where dst-address=0.0.0.0/0
/ip firewall nat print stats
/ping 8.8.8.8 count=3
```

Pada R2/R3: `/ip route print where dst-address=0.0.0.0/0`. Uji client sebelum firewall dengan `ping -c 3 8.8.8.8` (Linux) atau `ping 8.8.8.8` (Windows). Ping bisa diblokir oleh jaringan upstream, jadi gunakan pengujian layanan lain bila perlu. Pastikan DHCP WAN benar-benar bound dan tidak bertabrakan dengan subnet internal.

## 10. Setup SRV-Yan: Ubuntu bridged di laptop kedua

### Sebelum berangkat

Install Ubuntu di VirtualBox. Saat masih menggunakan NAT VirtualBox, install paket:

```bash
sudo apt update
sudo apt install -y bind9 bind9-utils nginx dnsutils openssh-server
```

### Saat praktikum

1. Sambungkan **Ethernet laptop 2 langsung ke R3 ether1**, bukan switch backbone.
2. Matikan VM. VirtualBox → pilih Ubuntu → Settings → Network → Adapter 1.
3. Centang Enable Network Adapter. Attached to: **Bridged Adapter** (nama dapat berbeda menurut versi).
4. Name: pilih Ethernet fisik yang terhubung ke R3, misalnya Realtek PCIe GbE atau USB Ethernet. Jangan pilih Wi-Fi.
5. Advanced: Cable Connected aktif; MAC address jangan diacak setelah static lease dibuat. Promiscuous Mode dapat dibiarkan default (Deny).
6. Nonaktifkan adapter NAT VM tambahan jika tidak diperlukan agar default route tidak salah.
7. Jalankan VM. Ubuntu Desktop: Settings → Network → Wired → IPv4 → Automatic (DHCP). Ubuntu Server: pastikan interface yang benar memakai `dhcp4: true` di konfigurasi Netplan yang sudah ada, lalu `sudo netplan apply`.

Contoh potongan Netplan (sesuaikan nama interface, jangan membuat konfigurasi ganda):

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

Di Windows tidak perlu membuat Network Bridge manual; VirtualBox yang melakukan bridging. Bila Ethernet tidak muncul, periksa adapter fisik dan VirtualBox NDIS Bridged Networking Driver di Ethernet Properties. Jangan mencabut binding IPv4 atau driver tanpa kebutuhan.

```bash
ip -br link
ip link
ip -br addr
ip route
```

Perbarui MAC static lease R3 dari GNS3 menjadi MAC VM fisik. Jika sudah ada lease dengan komentar `SRV-Yan`:

```routeros
/ip dhcp-server lease set [find where comment="SRV-Yan"] mac-address=AA:BB:CC:DD:EE:FF
```

Ganti MAC placeholder dengan MAC VM aktual. Periksa hanya satu lease yang cocok. Renew DHCP melalui UI Wired off/on atau `sudo nmcli device disconnect enp0s3` lalu `sudo nmcli device connect enp0s3` jika menggunakan NetworkManager. Untuk Netplan/systemd-networkd gunakan `sudo networkctl renew enp0s3` jika didukung. Lakukan dari console VM.

Expected: `192.198.2.130/27`, gateway `192.198.2.129`. Uji:

```bash
ping -c 3 192.198.2.129
ping -c 3 192.198.0.1
ping -c 3 8.8.8.8
```

## 11. DNS BIND9 (Ubuntu SRV-Yan)

DNS server authoritative untuk zona `netics.org`; `ns1.netics.org` dan `www.netics.org` menunjuk ke 192.198.2.130. Forwarder untuk domain luar. Batasi recursion ke jaringan internal.

### /etc/bind/named.conf.local

```bash
sudo nano /etc/bind/named.conf.local
```

Tambahkan:

```bind
zone "netics.org" {
    type master;
    file "/etc/bind/db.netics.org";
};
```

### /etc/bind/db.netics.org

```bash
sudo nano /etc/bind/db.netics.org
```

```bind
$TTL 86400
@ IN SOA ns1.netics.org. admin.netics.org. (
    1       ; serial, naikkan jika zona diubah
    3600    ; refresh
    1800    ; retry
    604800  ; expire
    86400   ; negative cache TTL
)
@   IN NS ns1.netics.org.
ns1 IN A  192.198.2.130
www IN A  192.198.2.130
```

### /etc/bind/named.conf.options

```bash
sudo nano /etc/bind/named.conf.options
```

Sesuaikan blok `options` yang sudah ada (jangan menduplikasi blok):

```bind
options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.198.2.130; };
    listen-on-v6 { none; };
    allow-query { localhost; 192.198.0.0/22; };
    recursion yes;
    allow-recursion { localhost; 192.198.0.0/22; };
    allow-query-cache { localhost; 192.198.0.0/22; };
    allow-transfer { none; };
    forwarders { 1.1.1.1; 8.8.8.8; };
    dnssec-validation auto;
};
```

Pastikan IP static lease sudah aktif sebelum menjalankan BIND. SOA = metadata zona, NS = nameserver, A = pemetaan nama ke IPv4, TTL = waktu cache.

```bash
sudo named-checkconf
sudo named-checkzone netics.org /etc/bind/db.netics.org
sudo systemctl enable --now bind9
sudo systemctl restart bind9
sudo systemctl status bind9 --no-pager
nslookup www.netics.org 192.198.2.130
nslookup ns1.netics.org 192.198.2.130
nslookup example.com 192.198.2.130
```

Jika service `bind9` tidak ditemukan, gunakan `named` (cek `systemctl list-unit-files | grep -E 'bind9|named'`). Untuk uji DNS gunakan juga `dig @192.198.2.130 www.netics.org`.

### Catatan GNS3 (netics-pc berbasis Alpine, mengikuti pra-praktikum)

Jika node memakai Alpine dan bukan Ubuntu, gunakan `apk add bind bind-tools nginx openssh` sesuai paket yang tersedia, bukan `apt`/`systemctl`. Pra-praktikum memakai konfigurasi `/root/named.conf` dengan deklarasi zona dan `options` dalam satu file, serta `/root/db.netics.org`. Gunakan record dan forwarder yang sama, sesuaikan `directory` dan path file zona ke `/root`, serta `pid-file "/root/named.pid";` bila mengikuti modul. Jalankan `named-checkconf /root/named.conf`, `named-checkzone netics.org /root/db.netics.org`, dan `named -c /root/named.conf`. Jika named tidak bisa membaca `/root` karena hak akses, gunakan direktori konfigurasi bawaan paket yang dapat dibaca service. Pada implementasi fisik gunakan tiga file Ubuntu yang diwajibkan soal.

## 12. HTTP NGINX dan SSH (Ubuntu SRV-Yan)

Salin file `index.html` resmi yang ditautkan pada soal final ke `/var/www/html/index.html`. Isi resmi tidak disertakan dalam PDF; contoh berikut hanya untuk tes sementara:

```html
<!doctype html>
<html><head><title>www.netics.org</title></head>
<body><h1>Selamat datang di www.netics.org</h1>
<p>Dilayani oleh SRV-Yan (192.198.2.130).</p></body></html>
```

```bash
sudo nano /var/www/html/index.html
sudo nano /etc/nginx/sites-available/default
```

Contoh server block (ganti block default lama, jangan tambahkan default server kedua yang konflik):

```nginx
server {
    listen 80 default_server;
    server_name www.netics.org;
    root /var/www/html;
    index index.html;
}
```

```bash
sudo nginx -t
sudo systemctl enable --now nginx
sudo systemctl restart nginx
curl http://192.198.2.130
curl -H 'Host: www.netics.org' http://192.198.2.130
sudo systemctl enable --now ssh
sudo ss -lntup
```

Gunakan user Ubuntu biasa yang sudah disiapkan untuk SSH, bukan mengaktifkan root/password lemah. Untuk SSH test, prompt login/host key cukup menunjukkan port dapat dicapai, sesuai metode pra-praktikum. Jika UFW aktif, pastikan DNS UDP/TCP 53, HTTP TCP 80, serta SSH TCP 22 dari RhodesIsland diperbolehkan. Jangan menonaktifkan firewall host secara sembarangan.

Contoh aturan UFW **jika UFW sudah digunakan**:

```bash
sudo ufw allow from 192.198.0.0/22 to any port 53 proto udp
sudo ufw allow from 192.198.0.0/22 to any port 53 proto tcp
sudo ufw allow from 192.198.0.0/22 to any port 80 proto tcp
sudo ufw allow from 192.198.0.0/24 to any port 22 proto tcp
sudo ufw status
```

Untuk netics-pc Alpine GNS3, pra-praktikum memakai `nginx -c /root/nginx.conf -g 'daemon off;'` melalui tmux. Konfigurasi minimal `/root/nginx.conf`:

```nginx
worker_processes 1;
pid /root/nginx.pid;
error_log /root/error.log;
events { worker_connections 1024; }
http {
    default_type text/html;
    access_log /root/access.log;
    server {
        listen 80;
        server_name www.netics.org;
        root /root;
        index index.html;
    }
}
```

Letakkan HTML di `/root/index.html` jika mengikuti modul; pastikan worker NGINX dapat membaca file. Jika muncul 403, gunakan direktori web yang dapat diakses service (misalnya `/var/www/html`) dan ubah `root`. Jalankan `nginx -t -c /root/nginx.conf` dahulu. SSH di Alpine mengikuti mekanisme service yang tersedia pada appliance; buat host key dan akun uji biasa, pastikan port 22 listening.

## 13. Distribusi DNS lewat DHCP

Jalankan pada router masing-masing, setelah BIND siap.

R1:

```routeros
/ip dhcp-server network set [find where address=192.198.0.0/24] dns-server=192.198.2.130
```

R2:

```routeros
/ip dhcp-server network set [find where address=192.198.1.0/24] dns-server=192.198.2.130
```

R3:

```routeros
/ip dhcp-server network set [find where address=192.198.2.128/27] dns-server=192.198.2.130
/ip dhcp-server network set [find where address=192.198.2.0/25] dns-server=192.198.2.130
```

Renew lease seluruh client. Uji `nslookup www.netics.org`, `curl http://www.netics.org`, atau buka URL HTTP tersebut di browser. Jika browser menggunakan DNS-over-HTTPS, pastikan pengujian menggunakan resolver jaringan lab; `nslookup` lebih langsung. DNS menyediakan IP, NGINX menyediakan halaman HTML. Pada Ubuntu `resolvectl status` menunjukkan DNS aktual walaupun `/etc/resolv.conf` menunjuk stub resolver lokal.

## 14. Firewall stateful

Terapkan setelah konektivitas dan semua layanan terbukti bekerja. `input` = ke router, `output` = dari router, `forward` = melintasi router. Soal meminta `forward`. First match: accept/drop pertama yang cocok menentukan hasil. `established,related` mengizinkan balasan koneksi yang sudah diizinkan; `invalid` dibuang.

### Policy

| Sumber | Tujuan | Layanan | Aksi |
|---|---|---|---|
| Semua ruangan | SRV-Yan | DNS UDP/TCP 53, HTTP TCP 80, ICMP | Accept |
| RhodesIsland | SRV-Yan | SSH TCP 22 | Accept |
| Ruang lain | SRV-Yan | Layanan selain yang diizinkan | Drop |
| Ursus | Semua selain SRV-Yan | Semua | Drop |
| RhodesIsland, Laterano | Ursus | Semua | Accept |

R2 membatasi sumber Ursus, R3 melindungi tujuan SRV-Yan. R1 tidak perlu rule pembatasan khusus untuk policy ini. Asumsi forward filter bersih, trafik yang tidak diatur tetap diteruskan, dan jalur balik melewati router yang menerapkan policy. Rule drop SRV-Yan di bawah mengikuti pra-praktikum: semua layanan yang tidak disebutkan juga ditolak untuk RhodesIsland, yaitu interpretasi allowlist yang lebih ketat. Konfirmasikan jika asdos menginginkan RhodesIsland bebas semua layanan. Tidak menggunakan global drop-all karena bisa memblokir trafik lain yang tidak ditentukan.

### R3 (destination-side)

```routeros
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="F: established related"
add chain=forward connection-state=invalid action=drop comment="F: invalid"
add chain=forward dst-address=192.198.2.130 protocol=udp dst-port=53 action=accept comment="F: Yan DNS UDP"
add chain=forward dst-address=192.198.2.130 protocol=tcp dst-port=53,80 action=accept comment="F: Yan DNS TCP HTTP"
add chain=forward dst-address=192.198.2.130 protocol=icmp action=accept comment="F: Yan ICMP"
add chain=forward src-address=192.198.0.0/24 dst-address=192.198.2.130 protocol=tcp dst-port=22 action=accept comment="F: Rhodes SSH"
add chain=forward dst-address=192.198.2.130 action=drop log=yes log-prefix="DROP-SRVYAN" comment="F: Yan other access"
```

### R2 (source-side)

```routeros
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="F: established related"
add chain=forward connection-state=invalid action=drop comment="F: invalid"
add chain=forward in-interface=ether4 dst-address=192.198.2.130 protocol=udp dst-port=53 action=accept comment="F: Ursus DNS UDP"
add chain=forward in-interface=ether4 dst-address=192.198.2.130 protocol=tcp dst-port=53,80 action=accept comment="F: Ursus DNS TCP HTTP"
add chain=forward in-interface=ether4 dst-address=192.198.2.130 protocol=icmp action=accept comment="F: Ursus ping Yan"
add chain=forward src-address=192.198.0.0/24 out-interface=ether4 action=accept comment="F: Rhodes to Ursus"
add chain=forward src-address=192.198.2.0/25 out-interface=ether4 action=accept comment="F: Laterano to Ursus"
add chain=forward in-interface=ether4 action=drop log=yes log-prefix="DROP-URSUS" comment="F: Ursus other access"
```

Urusan penting: Ursus boleh membalas ping dari RhodesIsland atau Laterano karena reply cocok dengan established, tetapi tidak boleh memulai ping baru ke keduanya. Ping ke gateway sendiri tidak diproses oleh chain forward. DNS Ursus ke Yan tetap boleh; DNS eksternal bisa di-resolve melalui forwarder Yan, tetapi Ursus tetap tidak dapat mengakses langsung website eksternal.

### Pengujian akhir

Ganti IP client dalam pengujian dengan IP DHCP lease aktual. Hentikan koneksi uji sebelumnya atau mulai koneksi baru setelah menerapkan rule, sebab sesi established yang lama dapat tetap diizinkan. Cek firewall OS client juga (terutama Windows ICMP inbound).

| Dari | Uji | Ekspektasi |
|---|---|---|
| Semua client | `nslookup www.netics.org` | IP .130 |
| Semua client | `curl http://www.netics.org` | Berhasil |
| Semua client | `ping 192.198.2.130` | Berhasil |
| RhodesIsland | `ssh USER@192.198.2.130` | Berhasil mencapai SSH |
| Laterano, Ursus | `ssh USER@192.198.2.130` | Diblokir |
| Ursus | `ping IP_RHODES` atau `ping IP_LATERANO` | Diblokir |
| Ursus | `ping 8.8.8.8` | Diblokir |
| Ursus | `ping 192.198.1.1` | Berhasil jika input tidak diblokir |
| RhodesIsland, Laterano | `ping IP_URSUS` | Berhasil termasuk reply |
| RhodesIsland, Laterano, SRV-Yan | Uji internet | Berhasil jika WAN tersedia |

```routeros
/ip firewall filter print stats
/log print where message~"DROP-URSUS"
/log print where message~"DROP-SRVYAN"
```

Periksa counter/log di router yang sesuai. Rule final ini hanya mencakup forwarded IPv4 traffic; akses ke router sendiri atau komunikasi dalam satu LAN tidak tercakup oleh chain forward. Jangan menambah rule input global saat praktik tanpa memahami efeknya pada WinBox, DHCP, OSPF.

## 15. Backup, export, dan import

Pada R1:

```routeros
/system backup save name=R1
/export file=R1
/file print
```

Pada R2 dan R3 ganti nama menjadi R2 dan R3. Unduh keenam file melalui WinBox Files. `.backup` adalah binary backup (utamanya untuk pemulihan perangkat yang sama), `.rsc` adalah script teks yang bisa diperiksa dan dipindahkan. Simpan backup secara aman karena bisa memuat konfigurasi sensitif.

### Pindah dari GNS3 ke RouterBOARD fisik

- Reset fisik tanpa konfigurasi default, beri identity dan IP backbone seperti bagian 4–5.
- Di laptop, buat salinan export `.rsc` untuk tiap router. Hapus/skip baris yang sudah dilakukan (identity dan IP backbone) serta konfigurasi CHR yang tidak cocok dengan perangkat fisik. Cek nama interface, versi RouterOS, MAC Yan, dan rule lain.
- Jika script berisi static lease MAC GNS3, ubah menjadi MAC VM Ubuntu aktual sebelum import. Pastikan WAN ada di R1 ether4.
- Upload melalui WinBox → Files, lalu import per router. Contoh:

```routeros
/import file-name=R1-physical.rsc
```

Nama file sesuai yang di-upload. Jangan meng-import export penuh pada router yang sudah dikonfigurasi lengkap. Import menjalankan command, bukan otomatis menggantikan semua konfigurasi. Jangan menjalankan reset lewat script import yang sedang memakai backbone. Jika import error, cek baris yang gagal dan konfigurasi yang sudah terpasang sebelum melanjutkan, bukan langsung mengulang seluruh import.

Lebih mudah menyiapkan script bertahap: backbone, IP+DHCP, OSPF, WAN, DNS distribution, firewall. Ini memungkinkan pengujian per tahap dan mencegah firewall mengganggu setup awal. BIND/NGINX harus dipindahkan terpisah karena tidak ikut export MikroTik.

## 16. Checklist praktikum fisik (2 jam)

- [ ] Bawa tabel VLSM, file .rsc, .backup, WinBox, VM Ubuntu, konfigurasi DNS, index.html resmi.
- [ ] Reset satu per satu tanpa default config, set nama router.
- [ ] Hubungkan 3 ether5 ke switch; laptop WinBox ke switch; IPv4 manual .164/27.
- [ ] Pasang kabel antar-router dan LAN sesuai tabel port, WAN ke R1 ether4.
- [ ] VM Ubuntu bridged ke Ethernet laptop 2 yang tersambung R3 ether1.
- [ ] IP interface, DHCP, dan static lease memakai MAC VM fisik benar.
- [ ] OSPF neighbor Full, semua client saling ping sebelum firewall.
- [ ] DHCP client WAN bound, default route OSPF dan NAT berfungsi.
- [ ] BIND, NGINX, SSH aktif; DNS dan HTTP berfungsi dari seluruh ruangan.
- [ ] Firewall sesuai policy, log dan counter bisa ditunjukkan.
- [ ] Backup/export konfigurasi akhir; catat hasil pengujian aktual untuk penilaian.

Usulan waktu (bukan ketentuan asdos): 25 menit reset, kabel, backbone; 25 menit IP/DHCP/OSPF; 10 menit WAN; 20 menit VM/DNS/HTTP; 15 menit firewall; 25 menit pengujian dan backup. Penilaian 30 menit setelah sesi pengerjaan sesuai PDF final.

## 17. Cheatsheet troubleshooting

| Gejala | Periksa |
|---|---|
| Tidak bisa WinBox | Kabel, MAC WinBox, IP Ethernet Windows, subnet backbone, bridge bawaan |
| DHCP server invalid | IP interface, interface running, apakah ether masih anggota bridge |
| PC tidak mendapat IP | Pool, DHCP server, cable connected, DHCP client, lease |
| Yan mendapat 10.0.2.15 | VM masih NAT VirtualBox atau ada adapter NAT tambahan |
| Yan bukan .130 | MAC VM, static lease, renew DHCP, pool |
| Tidak bisa ping gateway | IP, prefix, ARP, kabel, input firewall |
| Neighbor OSPF tidak Full | IP /30 satu subnet, port benar, area/router ID, template PTP, firewall input |
| Tidak bisa ping LAN lain sebelum firewall | Routing table, OSPF, gateway, return path, firewall OS |
| Internet gagal | DHCP WAN bound, default route, NAT, OSPF originate-default |
| DNS gagal | `named-checkconf`, `named-checkzone`, DNS DHCP, port 53, forwarder |
| HTTP lewat IP berhasil, domain gagal | DNS/resolver client |
| DNS benar, HTTP gagal | `nginx -t`, file HTML, port 80, firewall |
| Ursus bisa akses internet | Rule drop R2, in-interface, urutan, connection tracking |
| RhodesIsland tidak bisa ping Ursus | Established/related, firewall PC, jalur balik |
| Import error | Versi RouterOS, port, duplikasi konfigurasi, baris error |

```routeros
/interface print
/ip address print
/ip arp print
/ip route print
/ip dhcp-client print
/ip dhcp-server lease print
/routing ospf neighbor print
/routing ospf interface print
/ip route print where ospf
/ip firewall nat print stats
/ip firewall filter print stats
/log print
```

```bash
ip -br addr
ip link
ip route
ping -c 3 192.198.2.130
traceroute -n 192.198.2.130
nslookup www.netics.org 192.198.2.130
curl http://www.netics.org
sudo named-checkconf
sudo named-checkzone netics.org /etc/bind/db.netics.org
sudo nginx -t
sudo ss -lntup
```

Windows: `ipconfig /all`, `ping`, `tracert -d`, `nslookup`, `curl.exe`.

## 18. Ringkasan konsep untuk menjawab asdos

| Istilah | Jawaban singkat |
|---|---|
| LAN | Jaringan lokal; dalam rancangan ini satu LAN diberi satu subnet |
| Subnet | Pembagian blok IP menurut network address dan prefix |
| Gateway | IP router yang digunakan host untuk mencapai jaringan lain |
| VLSM | Membagi blok induk menjadi subnet dengan ukuran berbeda |
| DHCP server | Memberikan IP, subnet mask, gateway, DNS kepada client |
| Static lease | DHCP mencadangkan IP tetap untuk identitas/MAC client |
| Connected route | Route otomatis untuk jaringan langsung terhubung |
| OSPF | Menyebarkan informasi topologi/prefix dan menghitung jalur otomatis |
| Passive interface | Subnet tetap diumumkan, tanpa membentuk neighbor melalui interface |
| Backbone | Subnet manajemen bersama untuk ketiga router dan laptop WinBox |
| Default route | Jalur jika tidak ada route lebih spesifik |
| NAT masquerade | Source NAT menggunakan IP interface keluar |
| BIND | DNS authoritative zona lokal dan forwarding query eksternal |
| NGINX | HTTP server yang menyediakan index.html |
| Stateful firewall | Menggunakan status koneksi untuk membedakan request baru dan balasan |
| First match | Rule accept/drop pertama yang cocok menentukan hasil |
| VM bridged | VM menjadi peserta langsung jaringan Ethernet fisik |
| .rsc | Export script teks konfigurasi RouterOS |

**Rujukan utama:** Praktikum Final Jaringan Komputer, halaman 2–7; Pra-Praktikum Modul 5, halaman 3–23. Pengaturan Windows/VirtualBox, contoh alokasi IP, pilihan allowlist, dan beberapa konfigurasi Ubuntu di atas merupakan penerapan tambahan dari konsep modul. Alamat MAC aktual, file HTML resmi, versi RouterOS, dan hasil pengujian perangkat belum tersedia saat README disusun.
