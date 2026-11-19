---
jenis: sumber
topik: dokumentasi, ujian pelayar, Chrome DevTools MCP
dicipta: 2026-11-18
up: "[[Ujian Perisian]]"
---
# Tangkapan skrin dokumentasi automatik dengan Chrome DevTools MCP

## Ringkasan dalam 3 ayat
Gambar manual pengguna boleh ditangkap semula secara automatik daripada pemasangan ujian yang menggunakan pangkalan data REKAAN, supaya tiada data sebenar masuk ke dalam dokumen. Pelayar dikawal melalui Chrome DevTools MCP: tukar pengguna, buka halaman, tatal ke panel yang betul, kemudian simpan tangkapan terus ke fail. Gambar kemudian dikecilkan atau dipangkas dengan PHP GD supaya saiznya seragam dalam PDF.

## Perkara penting
- Gunakan konteks pelayar terasing (`isolatedContext`) supaya sesi tidak bercampur dengan pelayar peribadi; konteks berasingan lagi untuk halaman awam (contohnya pengesahan slip QR tanpa log masuk).
- Tukar pengguna tanpa klik borang: skrip JS yang `fetch` borang log keluar/log masuk sebenar (token CSRF diambil daripada borang).
- Sembunyikan elemen sementara (toast notifikasi) dengan `initScript` yang menyuntik CSS pada setiap navigasi.
- Tatal dengan `window.scrollTo({top, behavior: 'instant'})`; jika halaman guna `scroll-behavior: smooth`, menetapkan `scrollTop` terus kelihatan tidak berkesan.
- Saiz paparan dihadkan oleh skrin; untuk panel panjang, tatal supaya bahagian penting kelihatan dan pangkas kemudian.
- Muat turun PDF (slip, borang) dalam sesi pelayar: `fetch` → base64, simpan output skrip ke fail (`filePath`), nyahkod, kemudian `pdftoppm` untuk gambar PNG.
- Data rekaan diisi melalui laluan HTTP sebenar (bukan INSERT terus) supaya status, sejarah dan log sama seperti penggunaan sebenar.
- Tangkapan skrin juga menemui pepijat sebenar (menu yang hilang bagi peranan baharu, teks PDF melimpah): semak setiap gambar sebelum diterima.

## Sumber asal
- Kerja Fasa H pakej DMS PKINK v1.1.0 (2026-11-18); lihat [[FPDF Cell tidak memotong teks yang melimpah]].

## Berkaitan
- Hab: [[Ujian Perisian]]
- Lihat juga: [[Uji aliran berbilang pengguna guna konteks pelayar terasing]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-11-18]]
