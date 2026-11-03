---
jenis: penyelesaian
topik: Laravel, Blade
dicipta: 2026-11-02
up: "[[Laravel]]"
---
# Blade ParseError tag komponen dalam komen CSS

## Masalah
Selepas menambah komponen Blade tanpa nama kelas (`resources/views/components/lipat.blade.php`), halaman papan pemuka memberi ralat 500:

~~~text
ParseError
resources\views\dashboard\partials\gaya.blade.php:132
syntax error, unexpected end of file, expecting "elseif" or "else" or "endif"
~~~

`php artisan view:cache` tetap berjaya, jadi ralat hanya muncul semasa halaman dibuka.

## Punca
Komen CSS biasa (`/* ... */`) mengandungi teks `<x-lipat>`. Blade mengkompil tag komponen `<x-...>` **sebelum** komen dibuang, dan ia tidak tahu tentang komen CSS/HTML. Tag pembuka tanpa tag penutup menghasilkan PHP yang tidak seimbang, lalu berlaku ParseError.

## Penyelesaian
1. Cari tag komponen dalam komen: `grep -rn "<x-" resources/views`.
2. Tulis semula komen tanpa kurungan sudut, cth. "komponen lipat" atau `components/lipat.blade.php`.
3. Dalam komen dokumentasi `{{-- --}}` juga elakkan tag `<x-...>` yang lengkap; terangkan dengan perkataan.
4. `php artisan view:clear`, kemudian buka semula halaman dan jalankan ujian.

## Arahan yang berjaya
~~~text
php artisan view:clear
php artisan test --compact
~~~

Berkaitan: projek DMS PKINK (Laravel 13).
