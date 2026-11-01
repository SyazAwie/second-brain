---
jenis: ringkasan-mingguan
minggu: 2026-W44
julat: 2026-10-25 hingga 2026-11-01
dicipta: 2026-11-01
up: "[[Indeks Nota Harian]]"
---
# Ringkasan Mingguan 2026-W44

Julat: Ahad 25 Okt hingga Ahad 1 Nov 2026. Nota harian yang ada: [[2026-10-25]], [[2026-10-26]], [[2026-10-27]], [[2026-10-28]]. Tiada nota harian untuk 29 Okt hingga 1 Nov.

## Apa yang saya kerjakan minggu ini

### [[DMS PKINK - Sistem Arkib Digital]] (PR #1 hingga #28)
- **25 Okt:** pendaftaran staf + profil (PR #1), Imbas & Arkib berasaskan token pelayan (PR #2), medan EAV daripada 5 kepada 16 jenis + templat Memo/Surat/Minit (PR #3). 7 borang Bahagian Digital didaftarkan sebagai kategori. Ujian automatik bertambah daripada 41 kepada 140.
- **26 Okt:** OCR 3 Situasi siap (PR #4, #5), OCR lebih pantas & tepat: model penuh dalam GPU, buang garisan kotak 65% → 81% (PR #6), tulisan tangan melalui [[Laluan OCR hibrid Tesseract dan model penglihatan]] dengan [[GLM-OCR - model OCR penglihatan tempatan]] (PR #7), papan pemuka ikut peranan (PR #8). 209 ujian lulus.
- **27 Okt:** persediaan produksi: locale BM, SRI, semakan UI, README (PR #10 hingga #13). Fasa K, T, S: sandaran automatik, log audit, integriti fail SHA-256 (PR #14 hingga #16). Fasa P: tukar peranan, kamera, loceng notifikasi, Web Push (PR #17 hingga #20), Tong Sampah, Status Sistem, eksport CSV, carian teks OCR (PR #21).
- **28 Okt:** Fasa P siap sepenuhnya (PR #22, #23): tera air, slip ber-QR, delegasi, 2FA, few-shot. Fasa Keselamatan (PR #25). Sidebar + favicon (PR #26). Emel berjenama (PR #27). Fasa D: Mod Demo, Mod Percubaan, Cloudflare Quick Tunnel + kod akses (PR #28). 387 ujian lulus.
- Keputusan: kod 2FA melalui emel ditolak; kekal aplikasi authenticator + kod pemulihan ([[Pengesahan dua faktor TOTP dalam Laravel]]).

### [[DMS PKINK - Sistem Arkib Digital]] — 1 Nov (PR #29 hingga #33), ditambah selepas ringkasan ditulis
- D6 diuji di telefon sebenar (OK); T2 queue OCR/AI dengan satu worker; T6 tanda visual borang; Fasa TB templat borang kosong (cadangan saya). Ketepatan 4 borang BD 70% → 83%. Rujuk [[2026-11-01]].

### Penyelenggaraan komputer (26 Okt)
- Entri VALORANT "hantu" dalam Installed apps dibuang ([[App masih dalam senarai Installed apps walaupun fail sudah dipadam]]).
- Ruang kosong cakera C naik dari 60 GB ke 187.5 GB ([[Audit dan pembersihan ruang cakera Windows]]). Folder `results` terpadam sebelum arahan perlindungan diterima, dan tidak dapat dipulihkan.

### Semakan sistem kawan (27 Okt)
- Semakan laman Wedding Camera dari 4 sudut (keselamatan, kapasiti, aksesibiliti, responsif); laporan PDF disediakan. Rujuk [[Semakan Sistem Wedding Amir & Suhailah]].

### e-Aduan PPD Pontian (28 Okt, sistem kawan)
- Repo diselaraskan dengan GitHub, kemudian panduan dan skrip Cron Job disediakan untuk memindah sistem dari Netlify ke cPanel (`cf41584`). Rujuk [[Pindah laman Netlify dengan fungsi berjadual ke cPanel]]. Ditambah pada 2026-11-01 selepas ringkasan ini ditulis.

### Second Brain
- Vault mula disusun pada 25 Okt: nota projek, Areas ([[Latihan Industri PKINK]], [[Pengajian UiTM]]), hab Resources.
- 1 Nov: arahan `/mingguan` ditambah dan penyelenggaraan mingguan pertama dijalankan. Hab baharu dicipta: [[PowerShell dan Windows]], [[CSS dan UI Web]], [[Keselamatan Web]].

## Masalah yang diselesaikan
28 nota selesai masalah baharu minggu ini, dikumpul ikut hab:

### [[Laravel]] (11)
- [[Laravel OCR AI segerak gagal Maximum execution time 30 saat]]
- [[Laravel tinker --execute tiada output dalam PowerShell]]
- [[php artisan tinker tergantung bila diberi fail skrip]]
- [[PHP arrow function tangkap pembolehubah ikut nilai - hasil tidak tersimpan]]
- [[Paginasi Laravel Rosak dalam Projek Bootstrap]]
- [[Web Push Laravel di Windows (OPENSSL_CONF)]]
- [[php artisan serve tidak turunkan pembolehubah persekitaran (OPENSSL_CONF)]]
- [[Tera Air PDF Laravel dengan GD dan FPDF (Windows)]]
- [[Herd nginx 504 selepas 60 saat untuk permintaan PHP yang lama]]
- [[Laravel di belakang cloudflared - URL permintaan guna Host yang ditulis semula]]
- [[MySQL TIMESTAMP gagal untuk tarikh selepas 2038]]

### [[OCR dan AI Tempatan]] (5)
- [[Tesseract salah baca borang huruf dalam kotak - buang garisan dahulu]]
- [[Ollama lambat kerana model separuh di CPU - num_gpu 99]]
- [[AI tempatan menyalin teks panduan prompt sebagai nilai medan]]
- [[AI pengekstrakan borang salah tahun 2 digit dan tidak konsisten]]
- [[AI tempatan menyalin nilai contoh few-shot ke dokumen lain]]

### [[PowerShell dan Windows]] (7)
- [[Mesej git commit rosak dalam PowerShell 5.1]]
- [[php -r gagal dalam PowerShell 5.1 kerana petikan berganda dibuang]]
- [[PowerShell - fungsi Del ditindih alias terbina]]
- [[PowerShell env kosong membuang pemboleh ubah dan withServerVariables kekal dalam ujian Laravel]]
- [[Get-ItemProperty gagal Specified cast is not valid pada kunci Uninstall]]
- [[App masih dalam senarai Installed apps walaupun fail sudah dipadam]]
- [[Task Scheduler Laravel dari Claude Code (Git Bash)]]

### [[Ujian Perisian]] (3)
- [[PHPUnit 12 dataProvider docblock tidak berfungsi]]
- [[Laravel assertSessionHasErrors hilangkan ralat untuk permintaan seterusnya]]
- [[Ujian cuba semula Laravel tidak kesan fail yatim kerana hashName dicache]]

### [[CSS dan UI Web]] (2)
- [[CSS position sticky tidak melekat kerana lebih tinggi daripada skrin]]
- [[Uji paparan responsif guna iframe bila tetingkap tidak boleh diubah saiz]]

## Pembelajaran utama
1. **Ujian yang lulus belum tentu menguji apa-apa.** Ujian mutasi mendedahkan dua ujian yang lulus walaupun pembaikan dibuang ([[Ujian cuba semula Laravel tidak kesan fail yatim kerana hashName dicache]], [[Laravel di belakang cloudflared - URL permintaan guna Host yang ditulis semula]]). Lulus di SQLite pula tidak menjamin lulus di MySQL ([[MySQL TIMESTAMP gagal untuk tarikh selepas 2038]]).
2. **PowerShell 5.1 merosakkan petikan berganda yang dihantar kepada program luar.** Masalah ini berlaku tiga kali minggu ini (`git commit -m`, `php -r`, `tinker --execute`). Penyelesaian yang konsisten: tulis ke fail skrip atau guna `git commit -F`.
3. **Model AI tempatan yang kecil mengikut contoh dalam prompt secara harfiah.** Gunakan prompt berbentuk arahan, normalisasi deterministik dan suhu 0. Contoh few-shot hanya patut menyenaraikan nilai yang salah. Semakan manusia tetap wajib.
4. **Diagnosis OCR bermula di peringkat imej.** Jika teks OCR sudah rosak, prompt yang lebih baik tidak membantu. Membuang garisan kotak dan laluan hibrid Tesseract → GLM-OCR lebih berkesan, dan setiap perubahan diukur dengan set dokumen yang sama.
5. **Had masa dan persekitaran wujud di beberapa lapisan.** PHP (30 s), nginx Herd (60 s) dan klien HTTP masing-masing ada had sendiri. Pemboleh ubah persekitaran seperti `OPENSSL_CONF` hanya dibaca semasa proses bermula, dan `artisan serve` tidak menurunkannya kepada proses anak.

## Perkara tergantung
Dipetik daripada nota; status selepas tarikh nota tidak dicatat.
- **DMS PKINK**, 2026-10-28: "baki kerja: Fasa D (demo telefon), T2 queue, Fasa R, Fasa H serahan, dan tindakan pengerasan pelayan oleh saya sendiri."
- **DMS PKINK**, 2026-10-28: "Esok: uji di telefon sebenar (D6), kemudian T2 queue."
- **DMS PKINK**, 2026-10-26: "Seterusnya (cadangan): templat zon + pengesan kotak ✓ untuk borang BD; set ujian berlabel 30–50 dokumen untuk pembentangan PKINK."
- **DMS PKINK**, 2026-10-27: "Status Sistem mendedahkan pek bahasa Tesseract `msa` tiada."
- **DMS PKINK**, nota projek: "Senarai semakan sebelum produksi" dan "Takrifkan Peringkat 2" belum ditanda siap.
- **Komputer**, 2026-10-26: "entri Riot Vanguard dan servis vgc/vgk masih menunggu dibuang dengan PowerShell admin."
- **Vault:** 6 nota dalam `0-Inbox` dipindah ke `3-Resources` pada 2026-11-01 selepas ringkasan ini ditulis; Inbox kini kosong. `Templates/Nota Harian.md` belum ada `up: "[[Indeks Nota Harian]]"`, jadi nota harian baharu perlu ditambah sendiri atau templat dikemas kini.

- **Vault (1 Nov, sesi kedua):** 4 nota baharu dalam `0-Inbox` dipindah ke `3-Resources` dan dihubungkan ke hab; Inbox kosong semula.

## Statistik penyelenggaraan
- Nota baharu minggu ini: **58** (4 nota harian, 28 nota selesai masalah, 18 nota sumber, 3 hab, 2 Areas, 1 projek, 1 prompt, 1 arkib), ditambah **5** yang dicipta dalam sesi penyelenggaraan ini (3 hab, indeks nota harian, ringkasan ini).
- Fail dipadam: **0**
- Fail dipindah atau dinamakan semula: **0**
- Pautan rosak dibaiki: **0** (tiada ditemui)
- Frontmatter dilengkapkan: **53** nota (28 selesai masalah, 21 sumber/hab, 4 nota harian)
- Nota yatim yang tinggal: **0** (sebelum ini 2)
