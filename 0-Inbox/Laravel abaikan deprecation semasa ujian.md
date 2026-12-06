---
jenis: penyelesaian
topik: Laravel, PHP 8.4, ujian perisian
dicipta: 2026-12-06
up: "[[Ujian Perisian]]"
---
# Laravel abaikan deprecation semasa ujian

## Masalah
Semasa menyemak keserasian PHP 8.4, suite ujian dijalankan dengan `error_reporting=-1` dan saluran log deprecation, tetapi log sentiasa kosong. Output PHPUnit pula diringkaskan menjadi JSON satu baris, jadi amaran tidak kelihatan langsung.

## Punca
1. `Illuminate\Foundation\Bootstrap\HandleExceptions::shouldIgnoreDeprecationErrors()` mengabaikan semua deprecation bila `runningUnitTests()` benar, kecuali `LOG_DEPRECATIONS_WHILE_TESTING` dihidupkan.
2. Pakej `laravel/pao` mengesan ejen AI (contohnya pemboleh ubah `CLAUDECODE`) dan memampatkan output PHPUnit.

## Penyelesaian
1. Tetapkan `LOG_DEPRECATIONS_CHANNEL=single` dan `LOG_DEPRECATIONS_WHILE_TESTING=true`.
2. Matikan pemampatan dengan `PAO_DISABLE=1`.
3. Buktikan saluran berfungsi dengan kawalan positif: ujian sementara yang memanggil `trigger_error('... deprecated', E_USER_DEPRECATED)` mesti muncul dalam log.
4. Untuk kod yang tidak dilalui ujian, jalankan `php -l` dengan PHP 8.4 atas semua fail dan view Blade yang dikompil (`php artisan view:cache`); deprecation masa kompil (contohnya parameter nullable tersirat) dipaparkan di situ.

## Arahan yang berjaya
~~~text
$env:PAO_DISABLE='1'; $env:LOG_DEPRECATIONS_CHANNEL='single'
$env:LOG_DEPRECATIONS_WHILE_TESTING='true'
php -d error_reporting=-1 vendor/bin/phpunit --display-deprecations
~~~

## Pautan berkaitan
- Berkait: [[Composer config.platform untuk dua versi PHP pelayan]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-12-06]]
