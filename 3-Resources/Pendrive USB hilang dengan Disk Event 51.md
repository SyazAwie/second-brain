---
jenis: penyelesaian
topik: Windows, USB, pendrive, Event Viewer
dicipta: 2026-11-29
up: "[[PowerShell dan Windows]]"
---
# Pendrive USB hilang dengan Disk Event 51

## Masalah
Pendrive USB dikesan sebagai D:, kemudian hilang kira-kira 45 saat kemudian. `Get-Disk` hanya menunjukkan disk dalaman. Log System ada beberapa amaran:

~~~text
disk  Event 51  Warning
An error was detected on device \Device\Harddisk1\DR1 during a paging operation.
~~~

## Punca
Event 51 bermaksud Windows gagal membaca atau menulis ke disk itu. Kemungkinan biasa: sambungan longgar atau pendrive tercabut, bekalan kuasa USB tidak stabil (hub atau port depan), atau cip flash mula rosak. Dalam kes ini puncanya sambungan, kerana ralat tidak berulang selepas pendrive disambung semula.

## Penyelesaian
1. Semak sama ada Windows masih nampak peranti: `Get-PnpDevice` dengan `USBSTOR*`. Jika `Present: False`, peranti sudah terputus.
2. Semak log System untuk penyedia `disk` bagi melihat bila ralat berlaku.
3. Cabut dan sambung semula pendrive terus ke port laptop, bukan melalui hub. Jangan buka drive itu atau tekan "Format" jika Windows memintanya.
4. Uji bacaan dengan fail besar yang mempunyai checksum rasmi (contohnya `live/filesystem.squashfs` dibandingkan dengan `sha256sum.txt`), kemudian semak log semula. Jika tiada Event 51 baharu dan hash sepadan, pendrive masih sihat.

## Arahan yang berjaya
~~~text
# Peranti USB storage yang pernah atau sedang disambung
Get-PnpDevice | Where-Object InstanceId -like 'USBSTOR*' | Format-Table Status,Present,FriendlyName

# Ralat disk dalam 3 jam terakhir
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='disk'; StartTime=(Get-Date).AddHours(-3)}

# Ujian bacaan + integriti
(Get-FileHash D:\live\filesystem.squashfs -Algorithm SHA256).Hash.ToLower()
Select-String -Path D:\sha256sum.txt -Pattern 'live/filesystem.squashfs' -SimpleMatch
~~~

Berkaitan: [[Padam selamat dan format pendrive dengan diskpart clean all]]

## Pautan berkaitan
- Indeks: [[PowerShell dan Windows]]
- Nota harian: [[2026-11-29]]
- Berkait: [[SHA256SUMS dengan CRLF gagal disemak sha256sum di Linux]] (semakan checksum)
