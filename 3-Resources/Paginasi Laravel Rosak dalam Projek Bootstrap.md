---
jenis: penyelesaian
topik: Laravel, Bootstrap
dicipta: 2026-10-27
up: "[[Laravel]]"
---
# Paginasi Laravel Rosak dalam Projek Bootstrap

## Masalah
Di bawah jadual senarai (contoh: Log Audit), `{{ $senarai->links() }}` memaparkan anak panah SVG bersaiz gergasi yang menutup separuh halaman, dan teks "Showing 1 to 25 of 125 results" tanpa gaya. Ia hanya muncul bila rekod melebihi satu halaman, jadi lama tidak disedari.

Masalah sampingan semasa menguji dalam pelayar dengan Claude in Chrome: tangkapan skrin tamat masa ("Page.captureScreenshot timed out") walaupun JavaScript pada halaman masih berjalan.

## Punca
- Laravel guna templat paginasi **Tailwind** secara lalai. Projek yang guna Bootstrap (dari CDN) tidak memuatkan CSS Tailwind, jadi SVG anak panah tiada saiz dan mengembang sepenuhnya.
- Tangkapan skrin gagal kerana tetingkap Chrome diminimumkan atau tersorok di belakang tetingkap lain.

## Penyelesaian
1. Dalam `AppServiceProvider::boot()`, tetapkan templat Bootstrap 5.
2. Laraskan warna paginasi melalui pemboleh ubah CSS Bootstrap (`--bs-pagination-*`).
3. Sembunyikan bekas paginasi bila hanya satu halaman: `@if($senarai->hasPages())`.
4. Untuk teks BM ("Memaparkan 1 hingga 25 daripada 125 rekod"), tambah `lang/ms.json` dengan kunci `Showing`, `to`, `of`, `results`, dan `lang/ms/pagination.php`.
5. Tangkapan skrin pelayar: bawa tetingkap Chrome ke hadapan (jangan minimumkan), kemudian cuba semula.

## Arahan yang berjaya
~~~text
// app/Providers/AppServiceProvider.php
use Illuminate\Pagination\Paginator;

public function boot(): void
{
    Paginator::useBootstrapFive();
}

/* CSS dalam layout */
.pagination { --bs-pagination-active-bg: var(--warna-utama); margin-bottom: 0; }
~~~

Berkaitan: [[DMS PKINK - Sistem Arkib Digital]], [[Latihan Industri PKINK]]

## Pautan berkaitan
- Nota harian: [[2026-10-27]]
- Berkait: [[Uji paparan responsif guna iframe bila tetingkap tidak boleh diubah saiz]], [[CSS position sticky tidak melekat kerana lebih tinggi daripada skrin]]
