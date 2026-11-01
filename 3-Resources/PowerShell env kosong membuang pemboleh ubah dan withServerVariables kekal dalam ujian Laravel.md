---
jenis: penyelesaian
topik: PowerShell, Laravel, ujian perisian
dicipta: 2026-10-28
up: "[[PowerShell dan Windows]]"
---
# PowerShell env kosong membuang pemboleh ubah, dan withServerVariables kekal dalam ujian Laravel

## Masalah
1. Untuk menguji arahan Laravel tanpa menyentuh tetapan sebenar, `$env:SANDARAN_SALINAN = ''` ditetapkan di PowerShell supaya salinan kedua tidak dibuat. Arahan tetap menyalin fail ke folder dalam `.env` (OneDrive).
2. Dalam ujian ciri Laravel, selepas satu permintaan dengan `withServerVariables(['REMOTE_ADDR' => 'IP-A'])` yang menyebabkan IP-A disekat, permintaan seterusnya (log keluar, buka sekatan) gagal dengan 403 walaupun tidak menetapkan IP.

## Punca
1. Di PowerShell, memberi nilai rentetan kosong kepada `$env:X` **membuang** pemboleh ubah itu. Laravel (Dotenv) kemudian membaca nilai daripada `.env`.
2. `withServerVariables()` disimpan pada objek ujian dan dipakai untuk **semua** permintaan seterusnya dalam ujian yang sama, bukan satu permintaan sahaja.

## Penyelesaian
1. Untuk mematikan tetapan sementara, guna nilai yang bermakna "tiada" dalam kod (cth. folder sementara yang lain), atau tetapkan konfigurasi dalam ujian/skrip PHP, bukan rentetan kosong. Selepas selesai: `Remove-Item Env:NAMA`. Semak destinasi sebenar dalam output arahan sebelum menganggap ia selamat.
2. Tetapkan semula `withServerVariables([...])` dengan IP lain pada setiap permintaan yang perlu IP berbeza.

## Arahan yang berjaya
~~~text
# PowerShell: SALAH (membuang pemboleh ubah)
$env:SANDARAN_SALINAN = ''
# Bersihkan selepas ujian
Remove-Item Env:SANDARAN_FOLDER, Env:SANDARAN_KATA_LALUAN

# Ujian Laravel: tetapkan IP semula bagi permintaan seterusnya
$this->withServerVariables(['REMOTE_ADDR' => '10.0.0.1'])->post(route('logout'));
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-28]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Laravel di belakang cloudflared - URL permintaan guna Host yang ditulis semula]]
