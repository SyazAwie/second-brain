---
jenis: penyelesaian
topik: Laravel, PowerShell
dicipta: 2026-10-26
up: "[[Laravel]]"
---
# php artisan tinker tergantung bila diberi fail skrip

## Masalah
Mahu jalankan skrip PHP pendek (pertanyaan DB baca sahaja) dalam konteks Laravel dari terminal. Arahan `php artisan tinker skrip.php` tidak keluar; ia tergantung sehingga tamat masa (120 saat).

Percubaan awal dengan `--execute` dan SQL panjang terus dalam baris arahan PowerShell gagal kerana petikan (`"`, `$`) bertembung.

## Punca
- `tinker` membuka shell interaktif PsySH; argumen fail tidak dijalankan lalu keluar seperti `php skrip.php`.
- Dalam PowerShell, `$` dan petikan berganda dalam `--execute="..."` perlu di-escape; SQL panjang mudah rosak.

## Penyelesaian
1. Tulis kod PHP dalam fail sementara (bermula `<?php`).
2. Jalankan dengan `--execute` yang hanya memanggil `require` fail itu.
3. Untuk pertanyaan ringkas, `--execute` terus pun boleh (contoh senarai lajur).

## Arahan yang berjaya
~~~text
php artisan tinker --execute="require 'C:/laluan/ke/skrip.php';"

php artisan tinker --execute="echo implode(', ', Schema::getColumnListing('users'));"
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-26]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Laravel tinker --execute tiada output dalam PowerShell]], [[php -r gagal dalam PowerShell 5.1 kerana petikan berganda dibuang]]
