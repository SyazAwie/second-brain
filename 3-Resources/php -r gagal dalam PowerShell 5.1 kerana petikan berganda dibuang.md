---
jenis: penyelesaian
topik: PowerShell, PHP
dicipta: 2026-10-28
up: "[[PowerShell dan Windows]]"
---
# php -r gagal dalam PowerShell 5.1 kerana petikan berganda dibuang

## Masalah
Mahu semak saiz dan ketelusan sebuah imej PNG dengan satu baris PHP dari PowerShell:

~~~text
php -r '$i=getimagesize("public/images/logo.png"); print_r($i);'
PHP Parse error:  syntax error, unexpected token "/", expecting ":" in Command line code on line 1
~~~

Kod PHP itu betul. Ia berjalan dengan baik bila disalin ke dalam fail.

Berkait: [[Mesej git commit rosak dalam PowerShell 5.1]], [[Laravel tinker --execute tiada output dalam PowerShell]].

## Punca
Windows PowerShell 5.1 membuang tanda petikan berganda (`"`) di dalam argumen yang dihantar kepada program luar (native) seperti `php.exe`. PHP menerima `getimagesize(public/images/logo.png)` tanpa petikan, jadi `/` dibaca sebagai operator bahagi. Punca ini sama dengan masalah mesej `git commit -m` dalam PowerShell 5.1.

## Penyelesaian
1. Jangan guna `php -r` untuk kod yang ada rentetan berpetikan berganda dalam PowerShell 5.1.
2. Tulis kod dalam fail skrip kecil di folder sementara (di luar projek) dan hantar laluan fail sebagai argumen (`$argv[1]`).
3. Jalankan dengan `php skrip.php <fail>`. Cara ini juga lebih mudah diulang dan dibaca.

## Arahan yang berjaya
~~~text
# semak_logo.php
<?php
$i = getimagesize($argv[1]);
echo "{$i[0]}x{$i[1]} {$i['mime']}\n";

# PowerShell
php C:\laluan\sementara\semak_logo.php public/images/logo.png
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-28]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[php artisan tinker tergantung bila diberi fail skrip]], [[Favicon dan ikon PWA daripada satu logo dengan PHP GD]]
