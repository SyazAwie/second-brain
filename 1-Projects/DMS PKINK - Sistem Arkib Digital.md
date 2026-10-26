---
jenis: projek
status: aktif
mula: 2026-10-07
sasaran_siap: 2026-12-11
---
# DMS PKINK - Sistem Arkib Digital

Sistem pengurusan dokumen (Laravel 13 / PHP 8.3 / MySQL) untuk Perbadanan Kemajuan Iktisad Negeri Kelantan, dibina semasa latihan industri di Bahagian Digital PKINK. Repo: `SyazAwie/dms-pkink` (GitHub). Folder kerja: `C:\UITM\DEGREE\SEM7\PKINK-Intership\project\System_eBorang_DMS`.

Sasaran siap ialah tarikh akhir latihan industri (11 Disember 2026); projek mungkin siap lebih awal.

## Matlamat
Apa yang dikira "siap"?
- Dokumen rasmi (borang, memo, surat, minit mesyuarat) boleh diarkibkan secara digital dengan kategori dan medan yang dibina sendiri oleh admin (EAV), tanpa kod baharu.
- OCR + AI tempatan membantu mengisi borang dalam 3 situasi: arkib borang yang sudah siap, isi borang secara digital, dan imbas borang fizikal untuk dihantar kelulusan.
- Aliran kelulusan Hantar → Sokong → Lulus berfungsi, dengan log audit.
- Senarai semakan sebelum produksi selesai dan README dikemas kini.

## Tugasan
- [x] Peringkat 1: pembaikan pantas + ciri pendaftaran staf dan profil (PR #1, 2026-10-25)
- [x] Peringkat 3: Imbas & Arkib berasaskan token pelayan (PR #2, 2026-10-25)
- [x] Medan EAV pelbagai: 16 jenis data, jadual, medan bersyarat, templat Memo/Surat/Minit (PR #3, 2026-10-25)
- [x] Daftar 7 borang Bahagian Digital + Memo, Surat Masuk, Surat Keluar, Minit sebagai kategori
- [x] OCR 3 Situasi, Fasa A: isi borang digital + auto-isi profil + Simpan & Hantar (PR #4, 2026-10-26)
- [x] OCR 3 Situasi, Fasa B: Imbas & Hantar dengan pengesahan staf (PR #4, 2026-10-26)
- [x] OCR 3 Situasi, Fasa C: profil jawatan/telefon, halaman "Isi Borang", seksyen pejabat, uji dengan borang yang sudah diisi (PR #5, 2026-10-26)
- [x] OCR Pantas & Tepat: AI penuh GPU, buang garisan kotak, Tarikh & Perkara oleh AI (PR #6, 2026-10-26)
- [x] Tulisan tangan: laluan hibrid Tesseract → GLM-OCR + butang "Baca semula" (PR #7, 2026-10-26)
- [x] Papan pemuka direka semula ikut peranan, responsif (PR #8, 2026-10-26)
- [ ] Templat zon setiap medan + pengesan kotak ✓ untuk borang BD
- [ ] Set ujian berlabel 30–50 dokumen untuk angka pembentangan PKINK
- [ ] Senarai semakan sebelum produksi (rujuk `PROGRESS.md` bahagian 0.3)
- [ ] Bahasa Melayu untuk mesej validasi dan halaman ralat
- [ ] Kemas kini README.md
- [ ] Takrifkan Peringkat 2

## Nota dan keputusan
- Skema pangkalan data diurus manual dalam HeidiSQL. Tiada Laravel migration; perubahan skema diberi sebagai skrip SQL.
- `PROGRESS.md` dalam folder projek ialah sumber utama status, nombor isu dan sejarah commit. Nota ini hanya ringkasan.
- Kerja dibuat dalam cawangan berasingan, satu commit bagi setiap langkah, kemudian PR dan merge ke `main`.
- Medan dokumen menggunakan reka bentuk EAV; tetapan setiap medan disimpan sebagai JSON dalam lajur `tetapan`.
- OCR dan AI berjalan segerak dalam permintaan; had masa dinaikkan hanya untuk tindakan OCR (lihat [[Laravel OCR AI segerak gagal Maximum execution time 30 saat]]).
- Semakan manusia sebelum simpan adalah wajib kerana AI tempatan boleh tersilap (lihat [[AI tempatan menyalin teks panduan prompt sebagai nilai medan]]).
- Ujian automatik: 140 ujian (2026-10-25), guna SQLite dalam memori; DB sebenar tidak disentuh oleh ujian.
- 2026-10-26: 209 ujian. OCR kini hibrid (lihat [[Laluan OCR hibrid Tesseract dan model penglihatan]]); ketepatan diukur dengan 7 dokumen ujian (data rekaan) dalam folder `Ujian_Borang_Diisi`.

## Pautan berkaitan
- Area: [[Latihan Industri PKINK]]
- Topik: [[Laravel]], [[Ujian Perisian]], [[OCR dan AI Tempatan]]
- Nota harian: [[2026-10-25]], [[2026-10-26]]
