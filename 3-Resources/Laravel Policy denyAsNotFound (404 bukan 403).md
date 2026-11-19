---
jenis: sumber
topik: Laravel, keselamatan
dicipta: 2026-11-17
up: "[[Keselamatan Web]]"
---
# Laravel Policy denyAsNotFound (404 bukan 403)

## Ringkasan dalam 3 ayat
Jika rekod yang wujud tetapi tidak dibenarkan memberi 403, sedangkan ID yang tiada memberi 404, penyerang boleh meneka ID mana yang wujud (enumerasi). Kaedah policy Laravel boleh memulangkan `Response::denyAsNotFound()` supaya kedua-dua kes memberi 404 yang sama. Gunakan bagi rekod yang pengguna tidak sepatutnya tahu kewujudannya, dan kekalkan 403 bagi tindakan yang dilarang pada rekod yang dibenarkan dilihat.

## Perkara penting
- `use Illuminate\Auth\Access\Response;` dan pulangkan `Response` daripada kaedah policy, bukan `bool`.
- `Gate::authorize('view', $model)` → pengecualian dengan status 404 bila `denyAsNotFound()`.
- Susunan semakan dalam tindakan: peranan (403, tidak bergantung pada ID) → rekod wujud & boleh dilihat (404) → peraturan tindakan (403/409).
- `@can()` dalam Blade masih berfungsi (`allowed()`).

## Sumber asal
- Dokumentasi Laravel: Authorization → Policy Responses.
- Digunakan dalam [[DMS PKINK - Sistem Arkib Digital]] (Fasa 2).

## Berkaitan
- Hab: [[Keselamatan Web]]
- Lihat juga: [[Laravel]]
- Nota harian: [[2026-11-17]]
