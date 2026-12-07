---
jenis: sumber
topik: PHP, eksport, keselamatan web
dicipta: 2026-12-06
up: "[[Keselamatan Web]]"
---
# Laporan Excel selamat dengan PhpSpreadsheet

## Ringkasan dalam 3 ayat
Laporan `.xlsx` daripada data pengguna boleh membawa suntikan formula (contohnya `=HYPERLINK(...)`). Dalam CSV, nilai yang bermula dengan `= + - @` atau tab/CR diberi awalan `'`. Dalam Excel melalui PhpSpreadsheet, cara yang lebih bersih ialah menulis setiap sel sebagai teks eksplisit, supaya nilai tidak pernah ditafsir sebagai formula.

## Perkara penting
- `$helaian->getCell([lajur, baris])->setValueExplicit($nilai, DataType::TYPE_STRING)`; ujian membaca semula fail dan menyemak `getDataType() === 's'`.
- Kepala laporan dalam baris atas: tajuk, siapa menjana, bila, penapis yang digunakan, bilangan rekod.
- PhpSpreadsheet 5.12 menyokong PHP 8.2+ dan memerlukan gd, zip, xml, xmlwriter, xmlreader, simplexml, dom, mbstring, iconv, zlib, fileinfo, ctype.
- Laporan PDF dengan FPDF: teks UTF-8 ditukar ke Windows-1252 (`iconv ... //TRANSLIT`), dan teks sel dipotong mengikut `GetStringWidth()` kerana `Cell()` tidak memotong teks.
- Setiap laporan dan muat turun direkod dalam log audit (format, lajur, penapis, bilangan), dan dihadkan kadar bagi setiap pengguna.

## Sumber asal
- Kerja v1.2.0 Phase 5 [[DMS PKINK - Sistem Arkib Digital]], 2026-12-06.
- Berkait: [[FPDF Cell tidak memotong teks yang melimpah]], [[Tera Air PDF Laravel dengan GD dan FPDF (Windows)]]
- Nota harian: [[2026-12-06]]
