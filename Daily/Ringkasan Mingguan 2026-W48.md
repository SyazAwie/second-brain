---
jenis: ringkasan-mingguan
minggu: 2026-W48
julat: 2026-11-23 hingga 2026-11-29
dicipta: 2026-11-29
up: "[[Indeks Nota Harian]]"
---
# Ringkasan Mingguan 2026-W48

Julat: Isnin 23 Nov hingga Ahad 29 Nov 2026. Ada empat nota harian: [[2026-11-23]], [[2026-11-24]], [[2026-11-25]] dan [[2026-11-29]]. Tiada nota untuk 26 hingga 28 Nov. Nota 23 hingga 25 Nov sudah disusun dalam sesi penyelenggaraan 25 Nov, tetapi kerjanya diringkaskan di sini seperti yang dirancang dalam [[Ringkasan Mingguan 2026-W47]].

## Apa yang saya kerjakan minggu ini

### [[DMS PKINK - Sistem Arkib Digital]]: hotfix v1.1.0 dan persediaan v1.1.1
- **Import gagal di pelayan PKINK (23 Nov):** ralat #1901 kerana MariaDB 10.11 dan 12.x menolak CHECK dan lajur janaan yang merujuk lajur kunci asing CASCADE, sedangkan XAMPP pembangunan (10.4) menerimanya ([[MariaDB 10.5+ tolak CHECK pada lajur kunci asing CASCADE (ralat 1901)]]).
  - DB pembangunan disandarkan dua cara sebelum pembetulan. Tiga kunci asing ditukar kepada RESTRICT dan CHECK dikekalkan.
  - Penjana dump dan skrip binaan pakej kini gagal jika corak ini muncul semula.
- **Ujian pada versi tepat pelayan (23 hingga 24 Nov):** dump diuji pada MariaDB 10.11.14, 12.3.2 (termasuk `lower_case_table_names=1`), 10.4 dan MySQL 8.4 dengan Docker. Naik taraf pelayan 10.4 ke 10.11 / 12.3 juga disimulasikan ([[Uji import SQL pada versi MariaDB tepat dengan Docker]]). Skrip naik taraf `03` dalam zip v1.1.0 asal didapati gagal dengan ralat yang sama, dan versi yang dibaiki lulus.
- **Fail SQL yang menyemak dirinya sendiri (24 Nov):** `dms_pkink.sql` kini ada pengadang di awal dan semakan di hujung ([[Ralat tersuai dalam fail SQL tanpa prosedur melalui sql_mode]]).
  - 10 senario lulus pada 5 pelayan, dan cap jari DB tidak berubah setiap kali import dibatalkan.
  - Import melalui phpMyAdmin sebenar juga diuji ([[Import phpMyAdmin melalui curl gagal senyap di Git Bash]]).
- **Keluaran hotfix (24 Nov):**
  - folder Pembetulan v1.1.0 diringkaskan kepada ARAHAN.pdf 1 halaman, `dms_pkink.sql` dan SHA256SUMS.txt, dan kotak Amaran ditulis semula supaya tepat;
  - cawangan hotfix digabung ke `main` dan ditolak ke GitHub tanpa tag baharu;
  - v1.1.0 + Pembetulan_v1.1.0 diserahkan kepada penyelia.
- **Pembetulan UI untuk v1.1.1 (24 Nov):** teks model aliran lama dibetulkan, dan pepijat label peranan delegasi dibaiki. Bilangan ujian naik daripada 594 kepada 598.
- **Video tutorial staf (24 Nov):** pelan 10 video dan prinsip gaya diluluskan. Narasi menggunakan suara Azure Osman ([[Narasi TTS Bahasa Melayu dengan Azure AI Speech]]). Video perintis 04 "Imbas dan Hantar" (2 min 10 s) dirakam pada pangkalan data rekaan ([[Rakam video tutorial pelayar dengan Playwright dan CDP screencast]], [[ffmpeg concat demuxer memanjangkan video daripada bingkai berkadar berubah]]).
- **Imbasan virus gagal di pelayan Linux (25 Nov):**
  - puncanya clamdscan tanpa `--fdpass`, disahkan dalam Docker Ubuntu 24.04 ([[ClamAV clamdscan Access denied untuk fail upload PHP (--fdpass)]]);
  - pelayan produksi disemak dari luar, baca sahaja;
  - PDF "Panduan Pembetulan Server" (18 halaman) disediakan untuk pentadbir pelayan, dengan semua arahan diuji dalam Docker dahulu ([[Semak SSL certificate setiap vhost Apache dengan openssl s_client]], [[Ujian antivirus dengan fail EICAR]], [[Chrome headless print-to-pdf untuk dokumen bercetak]]).

### [[Video Pembentangan ABP 2027 - PPD Pontian]] (25 Nov, siap dan diarkib)
- 12 slaid HTML dan skrip suara latar ditukar kepada MP4 1080p (3 min 56 s) dengan Remotion, dalam 6 fasa ([[Video slaid HTML ke MP4 dengan Remotion]]).
- Suara `ms-MY-OsmanNeural` melalui edge-tts, dengan masa setiap perkataan untuk menyerlahkan kad dan baris jadual ([[Sync animasi video dengan masa perkataan edge-tts]]).
- Audio dinormalkan ke -16 LUFS, kemudian disemak dengan silencedetect dan imej himpunan bingkai ([[Normalkan loudness video ke -16 LUFS dengan ffmpeg loudnorm]]).

### Laptop dan persekitaran pembangunan (29 Nov)
- **Pendrive peribadi:** pendrive terputus dengan Disk Event 51. Ia sihat selepas disambung semula ([[Pendrive USB hilang dengan Disk Event 51]]). Kemudian ia dipadam selamat dan diformat exFAT ([[Padam selamat dan format pendrive dengan diskpart clean all]]).
- **PATH dibaiki:**
  - `python`, `python3` dan `pip` kini Python 3.10 ([[Python MSYS2 tiada pip - guna py launcher]]);
  - JDK 23 kini satu-satunya Java, dan Java 8 serta sisa NetBeans dibuang ([[Java 8 kekal default walaupun JDK 23 dipasang]]);
  - teknik ubah suai yang selamat dicatat dalam [[Ubah PATH Windows dengan selamat melalui registry]].
- **Profil perkakasan:** disimpan dalam [[Spesifikasi laptop Lenovo LOQ 15IAX9]].

### Second Brain
- 25 Nov: penyelenggaraan W47. Inbox dikosongkan, dan hab [[Pangkalan Data MySQL dan MariaDB]] serta [[Video Tutorial dan Rakaman Pelayar]] dicipta.
- 29 Nov: penyelenggaraan W48 (nota ini).

## Masalah yang diselesaikan
Ada 8 nota selesai masalah baharu, dikumpul mengikut hab:

### [[Pangkalan Data MySQL dan MariaDB]] (3)
- [[XAMPP MariaDB gagal start kerana jadual sistem mysql.db rosak]]
- [[MariaDB 10.5+ tolak CHECK pada lajur kunci asing CASCADE (ralat 1901)]]
- [[Import phpMyAdmin melalui curl gagal senyap di Git Bash]]

### [[PowerShell dan Windows]] (3)
- [[Python MSYS2 tiada pip - guna py launcher]] (dikemas kini 29 Nov dengan punca sebenar dalam Machine PATH)
- [[Java 8 kekal default walaupun JDK 23 dipasang]]
- [[Pendrive USB hilang dengan Disk Event 51]]

### [[Keselamatan Web]] (1)
- [[ClamAV clamdscan Access denied untuk fail upload PHP (--fdpass)]]

### [[Video Tutorial dan Rakaman Pelayar]] (1)
- [[ffmpeg concat demuxer memanjangkan video daripada bingkai berkadar berubah]]

Setiap nota dikira sekali sahaja, di bawah hab `up:` masing-masing.

Ada juga 12 nota sumber baharu:
- **[[Video Tutorial dan Rakaman Pelayar]] (5):**
  - [[Rakam video tutorial pelayar dengan Playwright dan CDP screencast]]
  - [[Narasi TTS Bahasa Melayu dengan Azure AI Speech]]
  - [[Video slaid HTML ke MP4 dengan Remotion]]
  - [[Sync animasi video dengan masa perkataan edge-tts]]
  - [[Normalkan loudness video ke -16 LUFS dengan ffmpeg loudnorm]]
- **[[PowerShell dan Windows]] (3):**
  - [[Ubah PATH Windows dengan selamat melalui registry]]
  - [[Padam selamat dan format pendrive dengan diskpart clean all]]
  - [[Spesifikasi laptop Lenovo LOQ 15IAX9]]
- **[[Pangkalan Data MySQL dan MariaDB]] (2):**
  - [[Uji import SQL pada versi MariaDB tepat dengan Docker]]
  - [[Ralat tersuai dalam fail SQL tanpa prosedur melalui sql_mode]]
- **[[Keselamatan Web]] (2):**
  - [[Semak SSL certificate setiap vhost Apache dengan openssl s_client]]
  - [[Ujian antivirus dengan fail EICAR]]

## Pembelajaran utama
1. **Uji pada versi pangkalan data yang sama dengan pelayan.** XAMPP 10.4 menerima skema yang ditolak oleh MariaDB 10.11 dan 12.x. Docker dengan versi tepat menemui dua objek terjejas, bukan satu, dan juga menemui bahawa skrip naik taraf asal gagal ([[Uji import SQL pada versi MariaDB tepat dengan Docker]]).
2. **Fail yang diserahkan kepada orang lain patut menyemak dirinya sendiri.** Pengadang di awal `dms_pkink.sql` membatalkan import tanpa mengubah apa-apa, dan semakan di hujung melaporkan GAGAL SEMAKAN. Ini lebih selamat daripada bergantung pada penyelia membaca arahan ([[Ralat tersuai dalam fail SQL tanpa prosedur melalui sql_mode]]).
3. **Arahan mesti sepadan dengan tingkah laku sebenar.** Kotak Amaran ARAHAN.pdf ditulis semula kerana pengadang hanya menolak DB yang mengandungi data pengguna. Semua arahan Panduan Pembetulan Server diuji dalam Docker `ubuntu:24.04` sebelum diserahkan ([[2026-11-24]], [[2026-11-25]]).
4. **Video boleh disemak secara automatik.** silencedetect, imej himpunan bingkai dan render still menemui masalah tanpa perlu menonton video penuh, dan raptai menemui data rekaan yang salah sebelum rakaman ([[Normalkan loudness video ke -16 LUFS dengan ffmpeg loudnorm]], [[2026-11-24]]).
5. **System PATH sentiasa menang atas User PATH.** Baca nilai mentah, sandarkan dahulu, kekalkan REG_EXPAND_SZ, dan sahkan dalam proses baharu. Proses yang sudah terbuka masih memegang PATH lama ([[Ubah PATH Windows dengan selamat melalui registry]]).

## Perkara tergantung
Dipetik daripada nota. Status selepas tarikh nota tidak dicatat.
- **v1.1.1**, [[2026-11-24]]: "v1.1.1 menunggu jawapan berkenaan Cloudflare". Keputusan ini sudah tergantung sejak [[2026-11-19]].
- **Panduan Naik Taraf v1.1.1**, [[2026-11-23]]: "Panduan Naik Taraf perlu meliputi v1.0.1 → v1.1.1 dan v1.1.0 (+Pembetulan) → v1.1.1."
- **Pemasangan v1.0.1 di pelayan Windows**, [[2026-11-23]]: "pemasangan v1.0.1 sedia ada di pelayan Windows mungkin tidak lengkap". Hasil semakan belum dicatat. Ralat 500 v1.0.1 dari W47 juga belum ada kemas kini.
- **Video perintis 04**, [[2026-11-24]]: "menunggu semakan penyelia".
- **Panduan Pembetulan Server**, [[2026-11-25]]: "Commit `30f12c2` di cawangan `panduan-server-ddms2` (belum push)". Pembetulan di pelayan oleh pentadbir belum dicatat.
- **DMS PKINK**, nota projek (belum ditanda): "Fasa R", "Tindakan pengerasan pelayan (dibuat sendiri)", "Fasa TB baki: TB4 beza imej, TB7 manual", "Set ujian berlabel 30–50 dokumen untuk angka pembentangan PKINK", "Senarai semakan sebelum produksi", "Takrifkan Peringkat 2". Sasaran siap projek ialah 2026-12-11.
- **[[Pengajian UiTM]]:** "Susulan FMLDS 2026: sijil penyertaan dan DOI paper belum diterima".
- **Dari W45 hingga W47, tiada kemas kini minggu ini:**
  - tugasan inventori projek dalam [[Senarai Projek - Laptop dan GitHub]];
  - perkara Lawatan LI;
  - baki media WhatsApp;
  - entri Riot Vanguard.

## Statistik penyelenggaraan
Sesi penyelenggaraan 2026-11-29:
- **Nota baharu dalam julat W48:** 25, iaitu 4 nota harian, 8 nota selesai masalah, 12 nota sumber dan 1 nota projek ([[Video Pembentangan ABP 2027 - PPD Pontian]]). Sesi ini mencipta **1** lagi, iaitu ringkasan ini. Dua hab dan [[Ringkasan Mingguan 2026-W47]] yang dicipta pada 25 Nov sudah dikira dalam W47.
- **Fail dipadam:** 0
- **Fail dipindah:** 9, semuanya dari 0-Inbox ke 3-Resources (nota 25 dan 29 Nov). Inbox kini kosong. Ada 12 nota lain dari 23 hingga 25 Nov yang dipindah dalam sesi 25 Nov dan dikira dalam W47.
- **Pautan rosak dibaiki:** 4, iaitu `[[Ringkasan Mingguan 2026-W48]]` dalam [[2026-11-23]], [[2026-11-24]], [[2026-11-25]] dan [[2026-11-29]]. Ia dibaiki dengan mencipta nota ini.
- **Frontmatter dibaiki:** 3 nota.
  - `up:` diisi pada [[Python MSYS2 tiada pip - guna py launcher]].
  - `up:` ditukar daripada nota harian kepada hab pada [[Pendrive USB hilang dengan Disk Event 51]] dan [[Padam selamat dan format pendrive dengan diskpart clean all]].
- **MOC dikemas kini:** 2.
  - [[Indeks Nota Harian]]: [[2026-11-29]] dan ringkasan ini ditambah.
  - [[Laman Utama]]: projek ABP ditambah di bawah Projek selesai.
- **Nota yatim yang tinggal:** 0
