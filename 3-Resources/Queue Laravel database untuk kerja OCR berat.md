---
jenis: sumber
topik: Laravel, queue, reka bentuk sistem
dicipta: 2026-11-01
up: "[[Laravel]]"
---
# Queue Laravel database untuk kerja OCR berat

## Ringkasan dalam 3 ayat
Kerja berat seperti OCR + AI (10–40 s) dipindah daripada permintaan HTTP ke queue Laravel dengan pemacu `database`, supaya pengguna tidak menunggu dengan skrin kosong. Satu worker sahaja memproses kerja satu demi satu kerana GPU hanya muat satu model, dan halaman menunggu menyemak status setiap beberapa saat. Jika worker tidak berjalan, sistem kembali kepada cara segerak supaya tiada apa yang rosak.

## Perkara penting
- Jadual `jobs` + `failed_jobs`; `QUEUE_CONNECTION=database`; `queue:work --queue=ocr`.
- Status kerja disimpan di tempat yang halaman boleh baca (fail meta token, lajur status), bukan hanya dalam queue.
- Kedudukan giliran = bilangan baris `jobs` dengan `id` lebih kecil pada queue yang sama.
- Degupan worker (fail JSON dengan masa, sibuk, PID) menentukan sama ada kerja dihantar ke queue atau dijalankan segerak.
- Tuntutan atomik (fail kunci berisi PID, kemas kini bersyarat `WHERE status = ...`) supaya satu kerja tidak diproses dua kali.
- `retry_after` mesti lebih lama daripada kerja paling lama; `tries=1` supaya kegagalan dipaparkan, bukan diulang.
- Selepas ubah kod: `php artisan queue:restart` (skrip `.cmd` berulang memulakan semula worker).
- Masalah Windows yang ditemui: [[Worker queue Laravel di Windows - tugas log masuk dan kunci tersangkut]]
- Digunakan dalam: [[DMS PKINK - Sistem Arkib Digital]] (Fasa T2)

## Sumber asal
- https://laravel.com/docs/queues
