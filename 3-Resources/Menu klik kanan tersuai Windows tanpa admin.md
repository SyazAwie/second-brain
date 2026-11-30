---
jenis: sumber
topik: Windows, registry, Explorer, FFmpeg, Tesseract
up: "[[PowerShell dan Windows]]"
dicipta: 2026-11-29
---
# Menu klik kanan tersuai Windows tanpa admin

## Ringkasan dalam 3 ayat
Menu klik kanan Explorer boleh ditambah untuk akaun sendiri sahaja melalui `HKCU\Software\Classes\SystemFileAssociations\<ext>\shell`, tanpa admin. Submenu bertingkat dibuat dengan `ExtendedSubCommandsKey` yang menunjuk ke kunci lain di bawah `HKCU\Software\Classes`. Pada Windows 11 menu ini muncul di bawah **Show more options** (atau Shift + klik kanan), kerana menu baharu memerlukan aplikasi berpakej.

## Perkara penting
- Struktur: `...\.png\shell\PembantuLaptop` dengan nilai `MUIVerb`, `Icon` dan `ExtendedSubCommandsKey=PembantuLaptop.Gambar`. Kemudian `HKCU\Software\Classes\PembantuLaptop.Gambar\shell\1ocr\command` berisi arahan dengan `"%1"`.
- Kunci submenu disusun ikut abjad, jadi letak nombor di depan (`1ocr`, `2kecil`, ...).
- Jalankan skrip tanpa tetingkap: `wscript.exe senyap.vbs skrip.ps1 tindakan "%1"`. Pelancar `.vbs` memanggil `powershell -WindowStyle Hidden` dengan `Run cmd, 0`.
- Bila beberapa fail dipilih, Explorer memanggil arahan sekali bagi setiap fail. Hadkan kerja FFmpeg serentak dengan `Semaphore` bernama.
- Notifikasi siap: `NotifyIcon.ShowBalloonTip`. Tunggu ~4.5 saat sebelum proses tamat supaya notifikasi sempat muncul.
- `Shell.Application ... Verbs()` tidak menyenaraikan submenu, jadi pengesahan perlu dibuat secara visual atau dengan menjalankan arahan registry secara terus.
- Tindakan yang dibuat: salin teks dari gambar (Tesseract), kecilkan gambar, tukar ke WebP/JPG/PNG, tukar video ke MP4 (NVENC, jatuh ke libx264 jika gagal), kecilkan video 720p, ekstrak/tukar MP3.
- Buang semua: `powershell -File C:\Users\syazw\Scripts\PembantuLaptop\pasang-menu.ps1 -Buang`

## Sumber asal
- Kod: `C:\Users\syazw\Scripts\PembantuLaptop\alat-fail.ps1`, `pasang-menu.ps1`, `senyap.vbs`
- Berkait: [[Tesseract gagal dalam skrip PowerShell 5.1 kerana stderr dianggap ralat]]
