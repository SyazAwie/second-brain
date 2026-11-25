---
jenis: ringkasan-mingguan
minggu: 2026-W47
julat: 2026-11-17 hingga 2026-11-22
dicipta: 2026-11-25
up: "[[Indeks Nota Harian]]"
---
# Ringkasan Mingguan 2026-W47

Julat: Selasa 17 Nov hingga Ahad 22 Nov 2026. Nota [[2026-11-16]] (Isnin) jatuh dalam minggu ini tetapi sudah diringkaskan dalam [[Ringkasan Mingguan 2026-W46]], jadi tidak diulang di sini. Ada tiga nota harian: [[2026-11-17]], [[2026-11-18]] dan [[2026-11-19]]. Tiada nota untuk 20 hingga 22 Nov. Kerja 23 hingga 25 Nov akan diringkaskan dalam Ringkasan Mingguan 2026-W48.

## Apa yang saya kerjakan minggu ini

### [[DMS PKINK - Sistem Arkib Digital]]: Fasa 2 dan keluaran v1.1.0
- **Akses awam untuk ujian (17 Nov):** sistem sebenar dibuka kepada penguji luar melalui terowong Cloudflare (`demo:terowong --sebenar`) dengan pengadang: APP_DEBUG mati, wajib taip "SEBENAR", had masa 2 jam, Log Audit dan banner amaran. Ulasan penguji menghasilkan tiga pembaikan kecil ([[Polling fetch tanpa X-Requested-With merosakkan url previous Laravel]]).
- **Fasa 2 kawalan akses (17 Nov):** satu skop pusat "siapa boleh melihat dokumen", dan rekod tanpa akses memberi 404 ([[Laravel Policy denyAsNotFound (404 bukan 403)]]). Isi dikunci selepas dihantar, dan No. KP bertopeng dengan butang "Papar" yang direkod dalam Log Audit.
- **Aliran kelulusan boleh dikonfigurasi (17 hingga 18 Nov):** 7 templat borang sebenar PKINK dianalisis, kemudian pembina aliran berversi dan peranan baharu Pegawai Pelaksana dibina ([[Aliran kelulusan boleh dikonfigurasi berversi]]). Ujian hujung ke hujung pada klon DB menemui pepijat delegasi yang tidak dikesan ujian unit ([[Kekangan CHECK MySQL tidak dikesan ujian SQLite Laravel]]).
- **Pakej v1.1.0 dan dokumentasi (18 hingga 19 Nov):**
  - Manual Pengguna bab 5 ditulis semula, dengan 29 gambar baharu ([[Tangkapan skrin dokumentasi automatik dengan Chrome DevTools MCP]]);
  - 7 PDF dijana, dan 15 dapatan semakan PDF dibetulkan ([[Semakan lebar blok kod PDF dengan Chrome dump-dom]]);
  - ciri baharu Tarik Balik Arkib, dan akaun ujian dibenarkan dalam UAT `staging`;
  - Panduan Naik Taraf v1.0.1 → v1.1.0 dengan skrip SQL yang selamat dijalankan semula ([[Skrip SQL naik taraf idempotent untuk MySQL 8 dan MariaDB]]), diuji dengan naik taraf sebenar dan pelan pemulihan.
- **Keluaran (19 Nov):** cawangan digabung ke `main`, tag `v1.1.0` dicipta, dan PR #44 Merged. Bilangan ujian naik daripada 553 (17 Nov) kepada 573 (18 Nov) dan 594 (19 Nov).
- **Pelayan dan pentadbiran (19 Nov):**
  - ralat 500 pada v1.0.1 disiasat dari luar, dan langkah semakan log disediakan untuk pentadbir pelayan;
  - kajian IP pengguna di belakang Cloudflare ([[Laravel TrustProxies dan IP pelanggan sebenar di belakang Cloudflare]]);
  - soalan tentang cara Super Admin pertama dicipta dan 2FA wajib bagi pentadbir.

### Second Brain
- 19 Nov: 0-Inbox dikosongkan dan 17 nota dipindah ke 3-Resources. Hab Laravel, PowerShell dan Windows, Ujian Perisian, Keselamatan Web serta Android dan Telefon dikemas kini.

## Masalah yang diselesaikan
Ada 10 nota selesai masalah baharu, dikumpul mengikut hab:

### [[Laravel]] (4)
- [[Skop Eloquent bertembung nama dengan kaedah instance]]
- [[Polling fetch tanpa X-Requested-With merosakkan url previous Laravel]]
- [[FPDF Cell tidak memotong teks yang melimpah]]
- [[php artisan serve tidak meneruskan pemboleh ubah DB ke pelayan]] (juga PowerShell dan Windows)

### [[PowerShell dan Windows]] (4)
- [[Set-Content utf8 PowerShell 5.1 menambah BOM pada fail PHP]]
- [[artisan test filter dengan paip gagal dalam PowerShell (php bat Herd)]]
- [[Prompt tersembunyi artisan di Windows tidak boleh dipaip]]
- [[PowerShell 5.1 membuang argumen rentetan kosong kepada program luar]]

### [[Ujian Perisian]] (2)
- [[Fail keadaan sebenar bocor ke dalam ujian Laravel]]
- [[Kekangan CHECK MySQL tidak dikesan ujian SQLite Laravel]] (juga [[Pangkalan Data MySQL dan MariaDB]])

Setiap nota dikira sekali sahaja, di bawah hab `up:` masing-masing. Satu nota selesai masalah tercicir daripada W46, iaitu [[Internet hotspot WiFi perlahan - diagnosis dari laptop Windows]] (16 Nov, hab [[PowerShell dan Windows]]). Ia dipindah ke 3-Resources minggu ini, tetapi tidak dikira dalam jumlah 10 di atas.

Ada juga 7 nota sumber baharu:
- [[Aliran kelulusan boleh dikonfigurasi berversi]]
- [[Laravel Policy denyAsNotFound (404 bukan 403)]] (hab [[Keselamatan Web]])
- [[sapi_windows_set_ctrl_handler untuk Ctrl+C dalam PHP CLI Windows]]
- [[Tangkapan skrin dokumentasi automatik dengan Chrome DevTools MCP]]
- [[Semakan lebar blok kod PDF dengan Chrome dump-dom]]
- [[Skrip SQL naik taraf idempotent untuk MySQL 8 dan MariaDB]]
- [[Laravel TrustProxies dan IP pelanggan sebenar di belakang Cloudflare]]

## Pembelajaran utama
1. **Sistem yang "nampak jalan" boleh ada lubang akses yang besar.** Penyokong boleh melihat draf orang lain hanya kerana satu constant. Skop akses pusat dan 404 bagi rekod tanpa akses menutup kelas pepijat ini ([[2026-11-17]]).
2. **Aliran kelulusan mesti ikut borang sebenar, bukan andaian.** Borang ICT ada 3 peringkat merentas bahagian, dan kebanyakan borang BD tiada peringkat "lulus" langsung ([[2026-11-17]]).
3. **Ujian unit SQLite tidak menggantikan ujian hujung ke hujung pada MySQL.** Kekangan CHECK dan delegasi hanya gagal pada klon DB sebenar ([[Kekangan CHECK MySQL tidak dikesan ujian SQLite Laravel]]).
4. **Uji panduan secara literal.** Naik taraf diuji dengan arahan yang disalin terus daripada teks PDF, dan pemasangan bersih diuji daripada zip. Kedua-duanya menemui masalah yang tidak kelihatan dalam kod ([[2026-11-19]]).
5. **Ubah DB sebenar perlukan disiplin:** sandaran, uji dahulu, migrasi bila sedia, dan jangan tukar cawangan apabila kod dan DB sudah bergantung antara satu sama lain ([[2026-11-17]]).

## Perkara tergantung
Dipetik daripada nota. Status selepas tarikh nota tidak dicatat, kecuali yang disahkan oleh nota kemudian.
- **Cloudflare**, [[2026-11-19]]: "Keputusan sama ada v1.1.1 atau tetapan di pelayan belum dibuat." Pada [[2026-11-24]] masih "v1.1.1 menunggu jawapan berkenaan Cloudflare".
- **Ralat 500 pelayan v1.0.1**, [[2026-11-19]]: "langkah semakan log dan pangkalan data disediakan untuk pentadbir pelayan". Hasil semakan belum dicatat.
- **DMS PKINK**, nota projek (belum ditanda): "Fasa R", "Tindakan pengerasan pelayan (dibuat sendiri)", "Fasa TB baki: TB4 beza imej, TB7 manual", "Set ujian berlabel 30–50 dokumen untuk angka pembentangan PKINK", "Senarai semakan sebelum produksi", "Takrifkan Peringkat 2".
- **Selesai minggu ini:** PR #44 (dibuka 17 Nov, Merged 19 Nov) dan penyerahan pakej v1.1.0 yang menunggu semakan PDF (18 Nov, siap 19 Nov). Pembentangan FMLDS 2026 juga selesai pada 23 Nov (disahkan pengguna). Susulannya, sijil penyertaan dan DOI paper, dicatat dalam [[Pengajian UiTM]].
- **Dari W45/W46, tiada kemas kini minggu ini:**
  - perkara Lawatan LI yang perlu diisi sendiri;
  - baki media WhatsApp (~23 GB);
  - tugasan inventori projek dalam [[Senarai Projek - Laptop dan GitHub]];
  - entri Riot Vanguard.

## Statistik penyelenggaraan
Sesi penyelenggaraan 2026-11-25:
- **Nota baharu dalam julat W47:** 20, iaitu 3 nota harian, 10 nota selesai masalah dan 7 nota sumber. Sesi ini mencipta **3** lagi: hab [[Pangkalan Data MySQL dan MariaDB]], hab [[Video Tutorial dan Rakaman Pelayar]] dan ringkasan ini.
- **Fail dipadam:** 0
- **Fail dipindah:** 13. Ada 12 nota dari 0-Inbox ke 3-Resources (nota 23 hingga 25 Nov), dan [[FYP - Ramalan Beban Elektrik (FMLDS 2026)]] dari 1-Projects ke 4-Archives. Inbox kini kosong.
- **Pautan rosak dibaiki:** 4, iaitu `[[Ringkasan Mingguan 2026-W47]]` dalam [[2026-11-16]], [[2026-11-17]], [[2026-11-18]] dan [[2026-11-19]].
- **Pautan sengaja dibiarkan rosak:** 3, iaitu `[[Ringkasan Mingguan 2026-W48]]` dalam [[2026-11-23]], [[2026-11-24]] dan [[2026-11-25]]. Ia akan dibaiki dalam penyelenggaraan hujung minggu.
- **Frontmatter dilengkapkan:** 18 nota. `up:` ditambah pada 12 nota, dan `topik:` pada 4 nota bekas Inbox serta 6 nota dalam 3-Resources.
- **Templat:** `Templates/Selesai Masalah.md` kini ada medan `topik:` dan `up:`.
- **MOC, hab dan area dikemas kini:** 9 nota, iaitu Laman Utama, Indeks Nota Harian, Laravel, Keselamatan Web, Ujian Perisian, PowerShell dan Windows, Rajah dan ERD, DMS PKINK dan Pengajian UiTM. Pautan hab atau pautan silang juga ditambah pada 5 nota sedia ada.
- **Nota yatim yang tinggal:** 0
