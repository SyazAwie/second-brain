---
jenis: penyelesaian
topik: PHPUnit, Laravel, ujian
dicipta: 2026-12-07
up: "[[Laravel]]"
---
# Baca mesej ujian incomplete PHPUnit bila output diringkaskan

## Masalah
Ujian yang ditanda `markTestIncomplete('Finding K-xx: ...')` lulus, tetapi mesejnya tidak kelihatan. Dalam projek DMS PKINK, `php artisan test` dan `vendor/bin/phpunit` hanya mencetak satu baris JSON ringkasan (`{"tool":"phpunit",...,"incomplete":10}`). `--display-incomplete` dan `--no-extensions` tidak mengubahnya. Log JUnit (`--log-junit`) pula hanya menyimpan tag `<skipped/>` kosong tanpa mesej.

## Punca
Projek ini memasang pencetak output ringkas (format JSON) untuk ujian, jadi mesej setiap ujian tidak dicetak. JUnit XML memang tidak menyimpan mesej bagi ujian incomplete.

## Penyelesaian
1. Jalankan PHPUnit dengan format TeamCity. Format ini mencetak satu baris `testIgnored` bagi setiap ujian incomplete, lengkap dengan mesejnya.
2. Tapis baris yang mengandungi mesej yang dicari.
3. Untuk senarai lulus/incomplete/gagal setiap ujian, gunakan `--log-junit` dan semak sama ada nod `skipped`, `failure` atau `error` wujud.

## Arahan yang berjaya
~~~powershell
php vendor\phpunit\phpunit\phpunit tests/Feature/KajianAliran --display-incomplete --teamcity |
  Select-String "testIgnored" | ForEach-Object {
    if ($_.Line -match "message='([^']*)'") { $matches[1].Replace('|n',' ') } }
~~~

## Berkaitan
- Hab: [[Laravel]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-12-07]]
