---
jenis: ringkasan-mingguan
minggu: 2026-W45
julat: 2026-11-02 hingga 2026-11-09
dicipta: 2026-11-09
up: "[[Indeks Nota Harian]]"
---
# Ringkasan Mingguan 2026-W45

Julat: Isnin 2 Nov hingga Isnin 9 Nov 2026. Nota harian yang ada: [[2026-11-02]], [[2026-11-03]], [[2026-11-09]]. Tiada nota harian untuk 4 hingga 8 Nov. Nota 9 Nov (minggu W46) dimasukkan ke sini kerana penyelenggaraan dijalankan pada hari itu; ringkasan W46 boleh bermula dari 10 Nov.

## Apa yang saya kerjakan minggu ini

### [[DMS PKINK - Sistem Arkib Digital]] (PR #34 hingga #42)
- **2 Nov, UI dan borang:** halaman panjang guna bahagian berlipat dengan lencana status; Pusat Keselamatan di telefon ~3416px → 1134px (PR #34). TB6 borang siap untuk dimuat turun: templat kosong diisi nilai dokumen + cop status + QR, dengan editor Susun Kedudukan Medan dan Cadang Automatik (PR #35). Ketujuh-tujuh templat borang disusun, pilihan "Tanpa RM" (PR #36), dan `ai:panaskan` tidak lagi ranap bila Ollama mati (PR #37).
- **2 Nov, Fasa H (serahan):** pakej pemasangan UAT siap: zip bersih + pangkalan data + manual pengguna PDF (39 hlm) + panduan pemasangan Windows/Linux + pelan insiden, diuji dengan pemasangan baharu daripada zip (PR #41, tag `v1.0.0`). Panduan Ujian di Komputer Riba untuk SV (PR #42, tag `v1.0.1`). Rujuk [[Pakej pemasangan Laravel yang bersih untuk pelanggan]].
- **2 Nov, dokumentasi:** ERD dijana terus daripada skema sebenar dalam tiga bentuk (prompt Gemini, DBML, `.drawio`), kemudian PDF Carta Alir Sistem (14 rajah) dan PDF ERD penuh (27 jadual) untuk SV. Hab baharu: [[Rajah dan ERD]].
- **2 Nov, OCR:** bahasa Tesseract diukur: `eng` 45/52 lawan `msa+eng` 38/52, jadi lalai kekal `eng` ([[Ukur dahulu sebelum menukar bahasa Tesseract]]).
- **3 Nov:** semua fasa pembangunan siap; baki ialah persediaan demo, serahan pakej dan ujian di pelayan PKINK. DB mod demo dan percubaan dijana semula dengan 7 templat borang. Ulasan keselamatan `pengguna:set-semula-2fa`: tiada isu. Pakej v1.0.1 dipasang dari zip dan aliran kelulusan penuh (hantar → sokong → lulus → slip QR → pengesahan slip) lulus ([[Uji aliran berbilang pengguna guna konteks pelayar terasing]]).

### Baiki WhatsApp di telefon Android (3 Nov)
- WhatsApp tertutup sendiri kerana database chat rosak (`SQLITE_CORRUPT`), dikesan melalui ADB + logcat ([[WhatsApp Android auto tutup - database corrupt]], [[ADB - Android Debug Bridge]]).
- Sandaran penuh ke laptop dahulu (24.5 GB, 44,243 fail, disahkan sama) menggunakan tar kerana `adb pull` gagal pada nama fail panjang ([[Salin folder besar Android guna tar melalui adb]]).
- Sandaran 2 Nov juga rosak; sandaran 27 Okt berjaya dipulihkan. 18,788 fail media dipulangkan ke telefon. Hab baharu: [[Android dan Telefon]].

### Inventori projek dan idea (9 Nov)
- Inventori laptop dan GitHub: 12 repo di GitHub, 19 projek belum dimuat naik ([[Senarai Projek - Laptop dan GitHub]], [[Cari semua projek dalam laptop dengan find, git dan gh]]).
- Projek pembantu AI tempatan (J.A.R.V.I.S.) dirancang tetapi **dibatalkan** kerana terlalu berat sumber. Idea AI robot (reinforcement learning, sim-to-real) juga **dibatalkan**.

### Second Brain
- 3 Nov: templat Nota Harian kini ada `up`/`projek`/`minggu`; semua nota 3-Resources ada `up`.
- 9 Nov: nota [[Tahap effort Claude]]; penyelenggaraan mingguan ini (6 nota Inbox dipindah, hab [[Rajah dan ERD]] dicipta, tugasan DMS dikemas kini).

## Masalah yang diselesaikan
12 nota selesai masalah baharu minggu ini, dikumpul ikut hab:

### [[PowerShell dan Windows]] (6)
- [[PowerShell 5.1 merosakkan aksara UTF-8 (mojibake)]]
- [[Set-Location gagal senyap menyebabkan arahan berjalan dalam folder salah]]
- [[SHA256SUMS dengan CRLF gagal disemak sha256sum di Linux]]
- [[Windows Defender MpCmdRun gagal dari PHP sehingga semua fail dianggap virus]]
- [[PowerShell 5.1 ConvertFrom-Json papar System.Object[] untuk tatasusunan JSON]]
- [[XAMPP MariaDB tersangkut kerana multi-master.info rosak]]

### [[Laravel]] (2)
- [[Blade ParseError php sebaris bercampur blok php]]
- [[Blade ParseError tag komponen dalam komen CSS]]

### [[OCR dan AI Tempatan]] (1)
- [[Jajaran afin dipesongkan titik terpencil guna RANSAC]]

### [[Ujian Perisian]] (1)
- [[Ujian PDF FPDF gagal rawak kerana regex stream]]

### [[CSS dan UI Web]] / [[Rajah dan ERD]] (1)
- [[Mermaid dalam tag pre kehilangan baris baharu br]]

### [[Android dan Telefon]] (1)
- [[WhatsApp Android auto tutup - database corrupt]]

## Pembelajaran utama
1. **Ukur dahulu, jangan teka.** Menambah bahasa Melayu pada Tesseract kelihatan logik tetapi memburukkan hasil (45/52 → 38/52). Keputusan berdasarkan set ujian yang sama, bukan andaian.
2. **Sandaran sebelum membaiki.** Sandaran WhatsApp paling baharu juga rosak; hanya sandaran lebih lama yang berjaya. Salinan penuh ke laptop dibuat dan disahkan sebelum sebarang perubahan.
3. **Uji pakej seperti pelanggan.** Pakej `v1.0.1` dipasang dari zip ke folder dan DB berasingan, kemudian aliran berbilang pengguna diuji hujung ke hujung dengan konteks pelayar terasing.
4. **PowerShell 5.1 masih punca ralat utama:** UTF-8 tanpa BOM dibaca sebagai ANSI, `Set-Location` gagal senyap, dan `ConvertFrom-Json` tidak membuka tatasusunan. Guna `-ErrorAction Stop`, laluan penuh, dan biar alat asal (`gh --jq`) memformat output.
5. **Jana dokumentasi daripada sumber sebenar.** ERD dijana terus daripada `INFORMATION_SCHEMA` supaya sentiasa sepadan dengan pangkalan data.

## Perkara tergantung
Dipetik daripada nota; status selepas tarikh nota tidak dicatat.
- **DMS PKINK**, 2026-11-03: "baki ialah persediaan demo, serahan pakej dan ujian di pelayan PKINK."
- **DMS PKINK**, nota projek (belum ditanda): "Fasa R", "Tindakan pengerasan pelayan (dibuat sendiri)", "Fasa TB baki: TB4 beza imej, TB7 manual", "Set ujian berlabel 30–50 dokumen untuk angka pembentangan PKINK", "Senarai semakan sebelum produksi", "Takrifkan Peringkat 2".
- **WhatsApp**, 2026-11-03: "Baki gambar, video dan dokumen (~23 GB) masih dalam laptop untuk dipulangkan kemudian."
- **Inventori projek**, 2026-11-09: commit atau buang perubahan dalam `cybersec-toolkit` (9) dan `smart-lawn-mower` (6); tentukan salinan FYPManagement terkini; kenal pasti klon git sebenar `dms-pkink`; kemas kini remote MyPortfolio; muat naik projek FYP dan AI ke GitHub; pertimbang README profil GitHub.
- **Komputer**, dari W44 (2026-10-26): "entri Riot Vanguard dan servis vgc/vgk masih menunggu dibuang dengan PowerShell admin." Tiada kemas kini minggu ini.
- **Vault:** nama nota *PowerShell 5.1 ConvertFrom-Json papar System.Object[]…* mengandungi `[ ]`. Obsidian tidak menyokong aksara ini dalam pautan, jadi cadangan namakan semula menunggu kelulusan.

## Statistik penyelenggaraan
- Nota baharu minggu ini: **28** (3 nota harian, 12 nota selesai masalah, 13 nota sumber termasuk hab [[Android dan Telefon]]), ditambah **2** yang dicipta dalam sesi penyelenggaraan ini (hab [[Rajah dan ERD]] dan ringkasan ini).
- Fail dipadam: **0**
- Fail dipindah: **6** (0-Inbox → 3-Resources; Inbox kosong)
- Pautan rosak dibaiki: **2** (`[[Ringkasan Mingguan 2026-W45]]` dalam 2 nota harian). Tinggal 1 yang disengajakan: `[[Ringkasan Mingguan 2026-W46]]` dalam [[2026-11-09]].
- Pautan hab/MOC ditambah: **12**; frontmatter dilengkapkan: **7** nota; tugasan projek dikemas kini: **2**
- Nota yatim yang tinggal: **0**
