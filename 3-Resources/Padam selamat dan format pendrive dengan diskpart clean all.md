---
jenis: sumber
topik: Windows, diskpart, pendrive, exFAT, padam data
dicipta: 2026-11-29
up: "[[PowerShell dan Windows]]"
---
# Padam selamat dan format pendrive dengan diskpart clean all

## Ringkasan dalam 3 ayat
`diskpart clean all` menulis sifar ke setiap sektor disk, jadi data lama tidak dapat dipulihkan, berbeza dengan format quick biasa. Ia mengambil masa ikut kelajuan tulis pendrive (32 GB pada kira-kira 27 MB/s mengambil 17.5 minit) dan memerlukan Administrator. Selepas itu, disk perlu dicipta semula: jadual partition, partition, format dan huruf drive.

## Perkara penting
- **Pilih disk ikut nombor, bukan huruf drive.** Sahkan dengan `Get-Disk`: model, saiz, `BusType = USB`, dan `IsBoot`/`IsSystem` mesti False. Semak semula sejurus sebelum menjalankan diskpart.
- Menyimpan langkah diskpart dalam fail skrip dan menjalankannya dengan `diskpart /s` lebih selamat dan boleh diulang. `detail disk` selepas `select disk` membantu mengesahkan disk yang dipilih dalam output.
- diskpart tidak menunjukkan kemajuan `clean all`. Pantau kelajuan tulis dengan pembilang `\PhysicalDisk(*)\Disk Write Bytes/sec`, kemudian anggarkan: saiz ÷ kelajuan.
- Selepas `clean all`, disk tiada jadual partition. Jalankan `convert mbr` (atau `convert gpt`) sebelum `create partition primary`.
- exFAT sesuai untuk pendrive yang digunakan pada Windows, Mac, Linux dan TV, dan menyokong fail lebih besar daripada 4 GB. FAT32 terhad kepada 4 GB setiap fail.
- Windows tidak dapat membaca partition ext4 (Linux). Membaca terus melalui `\\.\PhysicalDriveN` memerlukan Administrator; tanpanya, ralat "Access is denied" akan muncul.
- Selepas siap: sahkan dengan `Get-Disk`, `Get-Partition` dan `Get-Volume`, kemudian tulis, baca semula dan padam satu fail ujian kecil.

## Sumber asal
- Skrip yang digunakan (gantikan `1` dengan nombor disk yang disahkan):

~~~text
select disk 1
detail disk
clean all
convert mbr
create partition primary
format fs=exfat quick label=LABEL
assign
list volume
exit
~~~

- Dijalankan dengan: `diskpart /s wipe.txt` dalam PowerShell yang berjalan sebagai Administrator.
- Berkaitan: [[Pendrive USB hilang dengan Disk Event 51]]

## Pautan berkaitan
- Indeks: [[PowerShell dan Windows]]
- Nota harian: [[2026-11-29]]
- Berkait: [[Sandaran tahan ransomware (simpanan bertingkat dan luar talian)]] (pendrive sebagai simpanan luar talian), [[Audit dan pembersihan ruang cakera Windows]] (`Remove-Item` dan TRIM: data sukar dipulihkan), [[Android TV cipta folder telefon pada pendrive]] (folder yang muncul selepas pendrive ini dicucuk ke TV)
