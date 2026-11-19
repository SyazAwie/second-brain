---
jenis: penyelesaian
topik: Laravel, ujian
dicipta: 2026-11-17
up: "[[Ujian Perisian]]"
---
# Fail keadaan sebenar bocor ke dalam ujian Laravel

## Masalah
1. Semua ujian papan pemuka tiba-tiba gagal dengan 302: setiap halaman dialihkan ke alamat `*.trycloudflare.com`. Ujian yang sama lulus sejam sebelumnya.
2. Satu ujian untuk arahan artisan yang memulakan proses luaran (`cloudflared`) dijalankan **sebelum** kod pengadang ditulis. Akibatnya ujian itu hampir membuka terowong sebenar ke Internet, dan larian terpaksa dihentikan.

## Punca
1. Kod membaca fail keadaan dalam `storage/app/...` (terowong sedang hidup pada mesin yang sama). Ujian menggunakan `storage_path()` sebenar, jadi keadaan mesin pembangunan "bocor" ke dalam ujian.
2. Laluan binari luaran dalam ujian masih menghala ke program sebenar.

## Penyelesaian
1. Jadikan lokasi fail keadaan satu tetapan config (contohnya `demo.folder`). Dalam `TestCase::setUp()`, arahkan ke folder sementara yang unik.
2. Dalam `TestCase::setUp()`, tetapkan laluan binari luaran kepada nama palsu yang tiada. Ujian yang memerlukan proses menggantikan kaedah `proses()` dalam subkelas arahan (contohnya `PHP_BINARY -r ...` yang mencetak output palsu).
3. Peraturan: jangan jalankan ujian "gagal dahulu" bagi arahan yang memulakan proses luaran sebelum pengadang atau suntikan proses wujud.

## Arahan yang berjaya
~~~text
config(['demo.folder' => sys_get_temp_dir().DIRECTORY_SEPARATOR.'dms_demo_'.uniqid()]);
config(['demo.cloudflared_bin' => 'tiada-cloudflared-ujian.exe']);
~~~

Berkait: [[Cloudflare Quick Tunnel untuk demo aplikasi dari komputer riba]]

## Berkaitan
- Hab: [[Ujian Perisian]]
- Lihat juga: [[Laravel]]
- Nota harian: [[2026-11-17]]
