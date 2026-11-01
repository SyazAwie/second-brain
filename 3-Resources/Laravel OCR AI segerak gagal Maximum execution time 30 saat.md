---
jenis: penyelesaian
topik: Laravel, PHP, OCR
dicipta: 2026-10-25
up: "[[Laravel]]"
---
# Laravel OCR AI segerak gagal Maximum execution time 30 saat

## Masalah
Permintaan yang menjalankan OCR (Tesseract) dan AI tempatan (Ollama) secara segerak gagal dengan ralat 500:
`Symfony\Component\ErrorHandler\Error\FatalError: Maximum execution time of 30 seconds exceeded` (dalam Guzzle `CurlFactory.php`).
Borang yang ringkas berjaya; borang dengan banyak medan gagal. Fail sementara tertinggal tanpa metadata kerana proses dihentikan di tengah jalan.

## Punca
- `php.ini` (Herd) menetapkan `max_execution_time = 30`. PHP CLI sendiri `0`, jadi masalah tidak kelihatan dalam `php artisan tinker` atau ujian.
- Timeout klien HTTP (`Http::timeout(120)`) tidak membantu, kerana PHP dihentikan dahulu pada 30 saat.
- Prompt AI yang lebih panjang (banyak medan) membuat OCR + AI mengambil kira-kira 30 saat.
- Fatal error akibat had masa tidak boleh ditangkap dengan `try/catch`.

## Penyelesaian
1. Ukur masa sebenar, contohnya beza masa antara fail dimuat naik dan fail meta ditulis.
2. Naikkan had masa **hanya** pada tindakan berat, bukan seluruh aplikasi: `set_time_limit()` pada permulaan tindakan, dengan nilai daripada config/.env.
3. Penyelesaian jangka panjang: jalankan OCR/AI dalam queue (kerja latar belakang).

## Arahan yang berjaya
~~~text
// config/services.php
'ocr' => [ ..., 'had_masa' => (int) env('OCR_HAD_MASA', 300) ],

// dalam tindakan controller yang menjalankan OCR/AI
set_time_limit((int) config('services.ocr.had_masa', 300));
~~~

~~~text
php -r "echo php_ini_loaded_file(), ' ', ini_get('max_execution_time');"
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-25]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Ollama lambat kerana model separuh di CPU - num_gpu 99]], [[Herd nginx 504 selepas 60 saat untuk permintaan PHP yang lama]]
