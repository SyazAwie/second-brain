---
jenis: sumber
topik: ujian, pelayar, Chrome DevTools MCP, aliran kelulusan
dicipta: 2026-11-03
up: "[[Ujian Perisian]]"
---
# Uji aliran berbilang pengguna guna konteks pelayar terasing

## Ringkasan dalam 3 ayat
Aliran kelulusan (pemohon → penyokong → pelulus) memerlukan beberapa pengguna log masuk serentak. Dalam Chrome DevTools MCP, `new_page` dengan `isolatedContext` yang berbeza memberi setiap tab kuki dan sesi sendiri, jadi tiga peranan boleh diuji tanpa log keluar atau tetingkap inkognito. Borang diisi dan dihantar terus dengan `evaluate_script`, kemudian hasilnya disahkan dalam pangkalan data.

## Perkara penting
- Satu konteks bagi setiap peranan: `new_page(url, isolatedContext: "staf")`, `"penyokong"`, `"pelulus"`. Tab dalam konteks sama berkongsi kuki.
- Senaraikan borang dan medan dahulu: `[...document.forms].map(f => f.action + ' | ' + [...f.elements].map(e => e.name))`. Ini lebih cepat daripada snapshot penuh.
- Isi dan hantar: set `f.elements[nama].value`, kemudian `f.submit()` atau klik butang `submit` tertentu (contohnya `button[value=hantar]`) supaya nilai butang ikut dihantar.
- Butang dengan `formaction` (contohnya Tolak) berkongsi borang yang sama: pilih butang tanpa `formaction` untuk tindakan utama.
- Muat turun PDF diuji dengan `fetch()` dalam halaman: semak status, `content-type` dan saiz, tanpa membuka fail.
- Halaman awam diuji tanpa sesi: `fetch(url, {credentials: 'omit'})`.
- Selepas aliran: semak jadual (status, sejarah, notifikasi, log audit) dan fail log aplikasi untuk ralat tersembunyi.
- Tutup semua tab dan hentikan pelayan ujian selepas selesai.

## Hubungan
- [[Ujian Perisian]]
- [[Pakej pemasangan Laravel yang bersih untuk pelanggan]]
- [[2026-11-03]]

## Sumber asal
- Ujian pakej DMS PKINK v1.0.1 dari zip, 2026-11-03
