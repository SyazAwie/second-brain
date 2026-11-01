---
jenis: penyelesaian
topik: Laravel, Herd, nginx
dicipta: 2026-10-28
up: "[[Laravel]]"
---
# Herd nginx 504 selepas 60 saat untuk permintaan PHP yang lama

## Masalah
Selepas aplikasi Laravel dipindah dari `php artisan serve` ke Laravel Herd (nginx + PHP-CGI), permintaan yang berjalan lama (OCR + AI segerak, atau permintaan yang menunggu giliran kunci) berisiko gagal dengan **504 Gateway Timeout** selepas 60 saat. `set_time_limit()` dalam PHP tidak membantu kerana yang memutuskan sambungan ialah nginx, bukan PHP.

Berkait: [[Laravel OCR AI segerak gagal Maximum execution time 30 saat]].

## Punca
Konfigurasi nginx Herd (`herd.conf`) tidak menetapkan `fastcgi_read_timeout`, jadi nilai lalai nginx **60 s** digunakan. Fail `herd.conf` bertanda "do not change" dan boleh dijana semula oleh Herd.

## Penyelesaian
1. `nginx.conf` Herd memuatkan `include ".../config/valet/Nginx/*.conf";` di dalam blok `http`. Tambah fail sendiri di folder itu: arahan pada tahap `http` diwarisi oleh semua laman.
2. Isi fail dengan `fastcgi_read_timeout 300s;`.
3. `herd restart`. Fail tambahan kekal selepas restart (diuji).
4. Sahkan dengan permintaan sebenar yang melebihi 60 s. Fail `.php` berasingan dalam `public/` tidak dijalankan oleh Herd (semua dihala ke `index.php` Laravel), jadi uji melalui laluan aplikasi.

## Arahan yang berjaya
~~~text
# %USERPROFILE%\.config\herd\config\valet\Nginx\nama-projek-masa-tamat.conf
fastcgi_read_timeout 300s;

herd restart
# Ujian: 3 permintaan berat serentak (dikunci satu demi satu) siap 28 / 57 / 84 s, semua 200, tiada 504
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-28]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Mod demo Laravel dengan fail penanda dan pangkalan data salinan]], [[Laravel di belakang cloudflared - URL permintaan guna Host yang ditulis semula]]
