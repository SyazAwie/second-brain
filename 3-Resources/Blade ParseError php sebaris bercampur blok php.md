---
jenis: penyelesaian
topik: Laravel, Blade
dicipta: 2026-11-02
up: "[[Laravel]]"
---
# Blade ParseError php sebaris bercampur blok php

## Masalah
Selepas menambah satu baris `@php($x = ...)` dalam partial Blade, 28 ujian gagal dengan 500:

`ParseError: syntax error, unexpected token "default"` (dalam fail view yang dikompil)

## Punca
Fail partial yang sama sudah ada blok `@php ... @endphp` di bahagian lain. Kompiler Blade memadankan `@php(` sebaris itu dengan `@endphp` yang terkemudian, jadi kod di antaranya (termasuk `@switch`/`@case`/`@default`) dibaca sebagai PHP mentah.

## Penyelesaian
1. Jangan guna bentuk sebaris `@php(...)` dalam fail yang juga ada blok `@php ... @endphp`.
2. Guna bentuk blok pada satu baris: `@php $x = ...; @endphp`.
3. Kosongkan cache view, kemudian jalankan semula ujian.

## Arahan yang berjaya
~~~text
php artisan view:clear
php artisan test
~~~
