---
jenis: penyelesaian
topik: Laravel, artisan serve, pemboleh ubah persekitaran
dicipta: 2026-11-19
up: "[[Laravel]]"
---
# php artisan serve tidak meneruskan pemboleh ubah DB ke pelayan

## Masalah
Untuk menghidangkan salinan Laravel pada pangkalan data lain tanpa mengubah `.env`, pemboleh ubah ditetapkan dalam terminal (`$env:DB_DATABASE='db_lain'; php artisan serve`). `php artisan tinker` menggunakan DB yang betul, tetapi permintaan web masih pergi ke DB dalam `.env`. Log masuk gagal tanpa mesej ralat yang jelas, dan rekod tertulis ke DB yang salah.

## Punca
`php artisan serve` memulakan proses `php -S` anak dengan senarai pemboleh ubah persekitaran yang ditapis (APP_ENV, PATH dan beberapa yang lain). Pemboleh ubah `DB_*` tidak diteruskan, jadi pelayan membaca nilai daripada `.env`.

Isu berkaitan: apabila tetapan di-cache (`php artisan optimize`), semua pemboleh ubah persekitaran `DB_*` diabaikan sepenuhnya, termasuk dalam arahan konsol. Jadi kaedah "tetapkan `DB_USERNAME` dalam terminal sebelum arahan" tidak berkesan di pelayan produksi.

## Penyelesaian
1. Jalankan pelayan PHP terbina dalam terus dari folder `public/`, supaya ia mewarisi persekitaran terminal.
2. Sahkan DB yang digunakan sebelum log masuk, contohnya dengan menyemak jadual `sessions` (driver database) DB mana yang menerima baris baharu.
3. Bagi arahan konsol yang memerlukan akaun DB lain semasa config di-cache, sediakan pilihan arahan (contohnya `--db-user` dengan kata laluan yang diminta), bukan pemboleh ubah persekitaran.

## Arahan yang berjaya
~~~powershell
$env:DB_DATABASE='db_lain'
$env:DEMO_DIBENARKAN='false'   # DMS PKINK: abaikan penanda terowong (lihat di bawah)
Set-Location <folder projek>\public
php -S 127.0.0.1:8010 ..\vendor\laravel\framework\src\Illuminate\Foundation\resources\server.php
~~~

## Kemas kini 2026-12-07
- `server.php` mesti dijalankan dari folder `public/`. Ia mencari `index.php` dalam folder semasa (`getcwd()`); jika dijalankan dari akar projek dengan `-t public`, setiap permintaan gagal dengan "Failed opening required ... index.php".
- DMS PKINK: jika terowong Cloudflare sedang hidup pada komputer yang sama, salinan pada port lain terus mengubah hala ke URL terowong (yang menghidangkan DB sebenar). Tetapkan `DEMO_DIBENARKAN=false` bagi proses salinan supaya penanda terowong diabaikan, dan sekat `trycloudflare.com` dalam skrip pelayar automatik sebagai langkah keselamatan tambahan.

## Berkaitan
- Hab: [[Laravel]]
- Lihat juga: [[php artisan serve tidak turunkan pembolehubah persekitaran (OPENSSL_CONF)]], [[PowerShell dan Windows]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-11-19]]
