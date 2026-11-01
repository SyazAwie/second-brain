---
jenis: penyelesaian
topik: Laravel, Web Push, Windows
dicipta: 2026-10-27
up: "[[Laravel]]"
---
# Web Push Laravel di Windows (OPENSSL_CONF)

## Masalah
Menambah notifikasi peranti (Web Push) dalam Laravel dengan pakej `laravel-notification-channels/webpush`:

~~~text
php artisan webpush:vapid
RuntimeException: Unable to create the key
(openssl_pkey_new: error:80000003:system library::No such process)
~~~

Selepas itu dibaiki, langganan pertama tidak tersimpan. Bila dihantar, perkhidmatan push (FCM) melaporkan **berjaya**, tetapi tiada notifikasi muncul di Windows.

## Punca
1. PHP (Herd) di Windows tidak tahu lokasi `openssl.cnf`, jadi `openssl_pkey_new()` untuk kunci EC gagal. Ini diperlukan untuk menjana kunci VAPID **dan** untuk menyulitkan setiap mesej push. PHP membaca `OPENSSL_CONF` semasa proses bermula, jadi ia tidak boleh ditetapkan dari dalam kod (`putenv` sudah terlambat).
2. Pelayan `php artisan serve` dan terminal lama dimulakan sebelum `setx`, jadi mereka tidak nampak pemboleh ubah baharu.
3. Notifikasi Google Chrome dimatikan dalam tetapan Windows, jadi notifikasi diterima tetapi tidak dipaparkan.

## Penyelesaian
1. Tetapkan `OPENSSL_CONF` kekal untuk akaun Windows dengan `setx`, kemudian **mulakan semula pelayan dalam terminal baharu**.
2. Untuk arahan yang dijalankan dari proses lama: tetapkan `$env:OPENSSL_CONF` dalam sesi itu sahaja.
3. Hidupkan notifikasi Chrome: Settings → System → Notifications → Google Chrome (On + "Show notification banners"). Semak juga Jangan Ganggu (Windows + N).
4. Skrip pelayar mesti menyemak respons pelayan semasa menyimpan langganan; jangan papar "dihidupkan" berdasarkan langganan pelayar sahaja.
5. Keselamatan: hadkan endpoint langganan kepada perkhidmatan push yang dikenali (FCM, Mozilla, WNS, Apple) dan matikan redirect klien HTTP, untuk mengelakkan SSRF.

## Arahan yang berjaya
~~~text
# Uji punca
php -r "var_dump((bool) openssl_pkey_new(['curve_name'=>'prime256v1','private_key_type'=>OPENSSL_KEYTYPE_EC]));"

# Tetapkan kekal (akaun Windows, tanpa admin)
setx OPENSSL_CONF "C:\Users\NAMA\.config\herd\bin\php83\extras\ssl\openssl.cnf"

# Dalam terminal BAHARU
echo $env:OPENSSL_CONF
php artisan webpush:vapid
php artisan serve

# Semak tarikh mula proses pelayan (mesti selepas setx)
Get-CimInstance Win32_Process -Filter "Name='php.exe'" | Select ProcessId, CreationDate, CommandLine
~~~

Berkaitan: [[DMS PKINK - Sistem Arkib Digital]], [[Task Scheduler Laravel dari Claude Code (Git Bash)]]

## Pautan berkaitan
- Nota harian: [[2026-10-27]]
- Berkait: [[php artisan serve tidak turunkan pembolehubah persekitaran (OPENSSL_CONF)]], [[Favicon dan ikon PWA daripada satu logo dengan PHP GD]]
