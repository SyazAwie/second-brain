---
jenis: penyelesaian
topik: PowerShell
dicipta: 2026-11-02
up: "[[PowerShell dan Windows]]"
---
# Set-Location gagal senyap menyebabkan arahan berjalan dalam folder salah

## Masalah
Dalam satu arahan PowerShell berantai, fail zip diekstrak (`Expand-Archive`), kemudian `Set-Location` ke folder hasil ekstrak, kemudian `php artisan key:generate --force`. Ekstrak gagal, `Set-Location` juga gagal, tetapi arahan seterusnya tetap berjalan, dalam folder projek pembangunan. Kunci aplikasi (`APP_KEY`) projek pembangunan ditulis ganti dan kunci lama hilang.

## Punca
1. `Expand-Archive` (Windows PowerShell 5.1) gagal kerana laluan melebihi had 260 aksara Windows: folder sasaran sudah panjang dan `vendor/` mempunyai laluan dalam.
2. Ralat cmdlet dalam PowerShell ialah ralat *tidak menamatkan*: rantaian dengan `;` terus ke arahan berikutnya dalam folder semasa.

## Penyelesaian
1. Ekstrak ke laluan pendek (contohnya `C:\nama_projek`).
2. Hentikan rantaian bila berlaku ralat: `$ErrorActionPreference = 'Stop'` atau `Set-Location -ErrorAction Stop`.
3. Untuk Laravel, jalankan artisan dengan laluan penuh supaya sasaran jelas: `php C:\folder\artisan ...`.
4. Selepas kunci aplikasi terganti tanpa salinan: data yang disulitkan dengan kunci lama (contohnya rahsia 2FA) mesti ditetapkan semula, dan kod HMAC lama menjadi tidak sah.

## Arahan yang berjaya
~~~text
$ErrorActionPreference = 'Stop'
Expand-Archive -Path pakej.zip -DestinationPath 'C:\uji_pakej'
if (-not (Test-Path 'C:\uji_pakej\app\artisan')) { throw 'artisan tiada' }
php 'C:\uji_pakej\app\artisan' key:generate --force
~~~

Berkaitan: [[PowerShell dan Windows]]
