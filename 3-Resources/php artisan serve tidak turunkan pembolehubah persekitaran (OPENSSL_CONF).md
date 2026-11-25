---
jenis: penyelesaian
topik: Laravel, Windows
dicipta: 2026-10-27
up: "[[Laravel]]"
---
# php artisan serve tidak turunkan pembolehubah persekitaran (OPENSSL_CONF)

## Masalah
Selepas `OPENSSL_CONF` ditetapkan dengan `setx` dan pelayan dimulakan semula, notifikasi Web Push yang dihantar dari **arahan konsol** berjaya, tetapi notifikasi yang dicetuskan oleh **tindakan dalam pelayar** (contoh: pegawai meluluskan permohonan) gagal secara senyap. Tiada ralat dipaparkan kepada pengguna.

Sambungan kepada [[Web Push Laravel di Windows (OPENSSL_CONF)]].

## Punca
`php artisan serve` tidak melayan permintaan sendiri. Ia memulakan proses anak `php -S`, dan hanya pembolehubah persekitaran dalam senarai putih (`ServeCommand::$passthroughVariables`) diturunkan kepada proses itu. `OPENSSL_CONF` tiada dalam senarai, jadi PHP yang melayan permintaan web tidak tahu lokasi `openssl.cnf`, dan penyulitan mesej push (kunci EC) gagal.

## Penyelesaian
1. Tambah `OPENSSL_CONF` ke senarai putih dalam `AppServiceProvider::boot()`, hanya bila berjalan dari konsol.
2. Mulakan semula `php artisan serve` supaya berkesan.
3. Pelayan sebenar (nginx/Herd, Apache) tidak terlibat; isu ini hanya untuk `artisan serve`.

## Arahan yang berjaya
~~~text
// app/Providers/AppServiceProvider.php
use Illuminate\Foundation\Console\ServeCommand;

if ($this->app->runningInConsole()) {
    ServeCommand::$passthroughVariables[] = 'OPENSSL_CONF';
}
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-27]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Lihat juga: [[php artisan serve tidak meneruskan pemboleh ubah DB ke pelayan]]
