---
jenis: penyelesaian
topik: rangkaian, WiFi, Windows
dicipta: 2026-11-16
up: "[[PowerShell dan Windows]]"
---
# Internet hotspot WiFi perlahan - diagnosis dari laptop Windows

## Masalah
Internet laptop terasa sangat perlahan walaupun isyarat WiFi kuat (sekitar 90%). Laman web lambat nak mula dibuka, dan `ping google.com` gagal sebab nama domain tak dapat dicari.

Bacaan semasa masalah berlaku (sambungan ke hotspot telefon, 2.4 GHz, 802.11n):
- Ping ke 1.1.1.1: purata ~1200 ms (paling tinggi ~2200 ms)
- Cari DNS: 10–12 saat untuk setiap domain
- Trafik laptop sendiri cuma ~0.85 Mbps, jadi laptop bukan punca kesesakan

## Punca
Kesesakan berlaku di antara hotspot dan internet, bukan di antara laptop dan hotspot. Sambungan laptop ke hotspot kuat dan laju, tapi sambungan hotspot ke internet sangat perlahan. Kemungkinan puncanya isyarat data mudah alih, had kuota (FUP) atau rangkaian telco yang sesak.

Petua: kalau isyarat WiFi kuat tapi ping ke internet tinggi, masalahnya ada pada hotspot atau ISP, bukan pada laptop.

Petua tambahan (2026-11-30): ping juga **gateway** (router). Kalau ping ke gateway pun melonjak (contohnya 1000–2000 ms) walaupun isyarat kuat dan trafik laptop hampir sifar, kesesakan ada pada router atau rangkaian WiFi itu sendiri (ramai pengguna atau router terlebih beban), bukan pada laptop atau ISP sahaja. Kes ini berlaku pada WiFi kongsi 5 GHz: gateway 4 ms → 2119 ms, 1.1.1.1 purata 1381 ms dengan 30% packet loss, muat turun 0.08 Mbps.

~~~text
$gw = (Get-NetRoute -DestinationPrefix '0.0.0.0/0' | Sort-Object RouteMetric | Select-Object -First 1).NextHop; ping -n 10 $gw
~~~

Nota: status `Caching` dalam `Get-DeliveryOptimizationStatus` bermaksud fail dah siap dimuat turun dan disimpan, bukan sedang dimuat turun.

## Penyelesaian
1. Tukar hotspot ke **5 GHz** dan Wi-Fi 6 (802.11ax). Menukar tetapan ini juga menghidupkan semula hotspot.
2. Selepas itu: kadar pautan naik dari 144 ke 1201 Mbps, ping turun ke purata ~94 ms, dan DNS jadi ~100–360 ms.
3. Sebelum menyalahkan talian, semak dulu aplikasi yang guna data. Contohnya, video YouTube di Chrome guna ~5 Mbps secara berterusan melalui QUIC/UDP, jadi ia tak muncul dalam senarai sambungan TCP.
4. Semak juga muat turun di latar belakang seperti kemas kini Office atau Windows (Delivery Optimization).

## Arahan yang berjaya
~~~text
# Butiran WiFi (band, saluran, isyarat, kadar pautan)
netsh wlan show interfaces

# Latency dan masa cari DNS
ping -n 10 1.1.1.1
Clear-DnsClientCache; Measure-Command { Resolve-DnsName youtube.com -QuickTimeout }

# Trafik semasa adapter (10 saat)
$a = Get-NetAdapterStatistics -Name 'Wi-Fi'; Start-Sleep 10; $b = Get-NetAdapterStatistics -Name 'Wi-Fi'
(($b.ReceivedBytes-$a.ReceivedBytes)*8)/10/1e6   # Mbps

# Ujian laju muat turun (had 30 s)
curl.exe -s -o NUL --max-time 30 -w "%{speed_download} bait/s`n" "https://speed.cloudflare.com/__down?bytes=10000000"

# Muat turun latar belakang Windows/Office
Get-DeliveryOptimizationStatus
~~~

## Berkaitan
- Hab: [[PowerShell dan Windows]]
- Lihat juga: [[Android dan Telefon]]
- Nota harian: [[2026-11-16]]
