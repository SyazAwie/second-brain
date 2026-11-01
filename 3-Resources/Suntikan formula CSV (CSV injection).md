---
jenis: sumber
topik: keselamatan web, eksport data
dicipta: 2026-10-27
up: "[[Keselamatan Web]]"
---
# Suntikan formula CSV (CSV injection)

## Ringkasan dalam 3 ayat
Bila sistem mengeksport data pengguna ke CSV, sel yang bermula dengan `=`, `+`, `-` atau `@` akan ditafsir sebagai **formula** oleh Excel, bukan teks. Pengguna boleh menyimpan teks seperti formula dalam medan borang, dan formula itu dijalankan bila pentadbir membuka fail eksport. Cara biasa (amalan OWASP) ialah mengawalkan sel sebegitu dengan tanda petik tunggal `'` supaya Excel memaparkannya sebagai teks.

## Perkara penting
- Aksara bahaya di awal sel: `=` `+` `-` `@`, serta tab dan carriage return.
- Pembaikan dibuat di **satu tempat** (fungsi pembantu yang menulis setiap sel), bukan di setiap eksport.
- Tambah BOM UTF-8 di awal fail supaya Excel membaca huruf bukan ASCII dengan betul.
- Jangan masukkan lajur sensitif (kata laluan, token) dalam eksport log; tapis sebelum menulis.
- Digunakan pertama kali dalam eksport CSV senarai dokumen dan log audit, projek [[DMS PKINK - Sistem Arkib Digital]].

## Sumber asal
- OWASP: CSV Injection

## Pautan berkaitan
- Nota harian: [[2026-10-27]]
- Berkait: [[Subresource Integrity (SRI) untuk fail CDN]]
