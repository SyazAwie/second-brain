---
jenis: sumber
topik: keselamatan web, muat naik fail
dicipta: 2026-10-28
up: "[[Keselamatan Web]]"
---
# Pemeriksaan fail muat naik (antivirus, bom fail, CSP sandbox)

## Ringkasan dalam 3 ayat
Fail yang dimuat naik pengguna boleh menyerang pelayan bukan sahaja melalui virus, tetapi juga sebagai "bom": PDF kecil beratus muka surat atau imej berpiksel gergasi yang mengembang menjadi gigabait semasa diproses (OCR, pratonton). Semak sebelum menyimpan: had muka surat (`pdfinfo`), had piksel (`getimagesize`), arahan PDF berbahaya, dan imbas dengan antivirus baris arahan. Hidang semula fail dengan header `Content-Security-Policy: sandbox` supaya kandungan aktif tidak berjalan dalam domain sistem.

## Perkara penting
- Windows Defender: `MpCmdRun.exe -Scan -ScanType 3 -File <fail> -DisableRemediation` (kod keluar 0 bersih, 2 ancaman; ~0.1 s). Linux: `clamdscan` (0 bersih, 1 dijangkiti).
- Tolak PDF dengan `/Launch` atau fail terbenam; nama PDF boleh dikod `#xx` (cth. `/L#61unch`), nyahkod dahulu. Nama dalam aliran objek termampat tidak kelihatan, jadi antivirus kekal lapisan seterusnya.
- Had kedua semasa pemprosesan: `pdftoppm -l 50`, dan semak ruang cakera sebelum merender.
- Pemapar PDF Chrome masih berfungsi di bawah CSP `sandbox`.
- Jika antivirus tiada: pilih "terima + amaran" semasa pembangunan, "tolak" (wajib) dalam produksi.
- Laksanakan sebagai satu peraturan validasi (ValidationRule) supaya semua borang muat naik dilindungi serentak.
- Digunakan pertama kali dalam [[DMS PKINK - Sistem Arkib Digital]].

## Sumber asal
- OWASP File Upload Cheat Sheet; dokumentasi MpCmdRun

## Pautan berkaitan
- Nota harian: [[2026-10-28]]
- Berkait: [[Tera Air PDF Laravel dengan GD dan FPDF (Windows)]], [[Sandaran tahan ransomware (simpanan bertingkat dan luar talian)]]
