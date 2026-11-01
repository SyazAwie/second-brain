---
jenis: sumber
topik: Laravel, emel, notifikasi
dicipta: 2026-10-28
up: "[[Laravel]]"
---
# Emel Laravel berjenama dengan logo dibenam (CID)

## Ringkasan dalam 3 ayat
Emel notifikasi Laravel (`MailMessage`) guna templat Markdown lalai yang boleh disesuaikan dengan `php artisan vendor:publish --tag=laravel-mail` dan `--tag=laravel-notifications`. Simpan **hanya fail yang diubah** dalam `resources/views/vendor/...`; fail lain dipadam dan Laravel kembali guna versi asal. Logo yang dipautkan melalui URL tidak kelihatan jika pelayan di `localhost`/rangkaian dalaman, jadi logo perlu **dibenam** (inline, CID) dengan `$message->embed()`.

## Perkara penting
- `$message` (objek `Illuminate\Mail\Message`) hanya wujud semasa emel sebenar dihantar, bukan dalam `->render()` (pratonton/ujian). Sediakan sandaran URL biasa: `$message ?? null`.
- Komponen tanpa nama (`<x-mail::header>`) tidak nampak pemboleh ubah templat induk, jadi hantar logo sebagai prop dari `notifications/email.blade.php` → `mail::message` → `mail::header`.
- **Perangkap:** templat dirender lebih daripada sekali bagi setiap emel (HTML + teks biasa). Tanpa cache, `embed()` melampirkan logo berulang kali (dalam ujian: 4 lampiran). Simpan CID dalam `WeakMap` dengan kunci objek Message.
- Data tambahan ke templat: `->markdown('notifications::email', ['peringatan' => '...'])`, kemudian `@if (! empty($peringatan))` dalam templat.
- Komponen baharu (cth. kotak peringatan) perlu dua versi: `vendor/mail/html/nama.blade.php` dan `vendor/mail/text/nama.blade.php`.
- Tema warna: edit `vendor/mail/html/themes/default.css`; CSS di-inline automatik (CssToInlineStyles).
- Uji tanpa menghantar emel: `config(['mail.default' => 'array'])`, kemudian `app('mailer')->getSymfonyTransport()->messages()` untuk semak lampiran dan badan HTML/teks.
- Teks biasa: inden dalam slot komponen kekal dalam emel teks, jadi tulis baris kaki emel rapat ke kiri.

## Sumber asal
- Kerja projek [[DMS PKINK - Sistem Arkib Digital]] (PR #27), 2026-10-28.
- Dokumentasi Laravel: Mail → Markdown Mailables, Inline Attachments.
- Berkait: [[Ujian mutasi manual]] (digunakan untuk sahkan ujian "logo sekali sahaja" benar-benar mengesan pepijat).

## Pautan berkaitan
- Nota harian: [[2026-10-28]]
- Berkait: [[Favicon dan ikon PWA daripada satu logo dengan PHP GD]], [[Pengesahan dua faktor TOTP dalam Laravel]]
