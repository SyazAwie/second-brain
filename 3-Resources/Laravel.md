---
jenis: sumber
topik: Laravel
dicipta: 2026-10-25
up: "[[Laman Utama]]"
---
# Laravel

## Ringkasan dalam 3 ayat
Laravel ialah rangka kerja PHP yang digunakan untuk membina projek [[DMS PKINK - Sistem Arkib Digital]] (Laravel 13, PHP 8.3, MySQL). Nota ini ialah indeks kepada masalah dan teknik Laravel yang pernah diselesaikan. Tambah pautan baharu di bawah setiap kali nota Laravel baharu dicipta.

## Perkara penting
- **Persekitaran Windows (Herd/XAMPP)**
  - [[Laravel tinker --execute tiada output dalam PowerShell]]
  - [[php artisan tinker tergantung bila diberi fail skrip]]
  - [[Laravel OCR AI segerak gagal Maximum execution time 30 saat]]
  - [[Mesej git commit rosak dalam PowerShell 5.1]]
  - [[php artisan serve tidak turunkan pembolehubah persekitaran (OPENSSL_CONF)]]
  - [[Task Scheduler Laravel dari Claude Code (Git Bash)]]
  - [[Worker queue Laravel di Windows - tugas log masuk dan kunci tersangkut]]
  - [[XAMPP MariaDB tersangkut kerana multi-master.info rosak]]: laman Laravel 504 kerana sambungan DB tersangkut.
- **Queue**
  - [[Queue Laravel database untuk kerja OCR berat]]
- **PHP**
  - [[PHP arrow function tangkap pembolehubah ikut nilai - hasil tidak tersimpan]]
  - [[Tera Air PDF Laravel dengan GD dan FPDF (Windows)]]
  - [[Favicon dan ikon PWA daripada satu logo dengan PHP GD]]
  - [[Mengesan kotak tanda dan potongan pada borang imbasan dengan PHP GD]]
- **Pangkalan data**
  - [[MySQL TIMESTAMP gagal untuk tarikh selepas 2038]]
- **Ujian (PHPUnit)**
  - [[PHPUnit 12 dataProvider docblock tidak berfungsi]]
  - [[Laravel assertSessionHasErrors hilangkan ralat untuk permintaan seterusnya]]
  - [[Ujian cuba semula Laravel tidak kesan fail yatim kerana hashName dicache]]
  - [[PowerShell env kosong membuang pemboleh ubah dan withServerVariables kekal dalam ujian Laravel]]
- **Blade dan borang**
  - [[CSS has untuk paparan bersyarat tanpa JavaScript]]
  - [[CSS position sticky tidak melekat kerana lebih tinggi daripada skrin]]
  - [[Jadual responsif jadi senarai kad dengan data-label]]
  - [[Uji paparan responsif guna iframe bila tetingkap tidak boleh diubah saiz]]
  - [[Paginasi Laravel Rosak dalam Projek Bootstrap]]
- **Emel dan notifikasi**
  - [[Emel Laravel berjenama dengan logo dibenam (CID)]]
  - [[Web Push Laravel di Windows (OPENSSL_CONF)]]
- **Keselamatan**
  - [[Pengesahan dua faktor TOTP dalam Laravel]]
  - Teknik lain: lihat [[Keselamatan Web]]
- **Herd, demo dan terowong**
  - [[Mod demo Laravel dengan fail penanda dan pangkalan data salinan]]
  - [[Cloudflare Quick Tunnel untuk demo aplikasi dari komputer riba]]
  - [[Laravel di belakang cloudflared - URL permintaan guna Host yang ditulis semula]]
  - [[Herd nginx 504 selepas 60 saat untuk permintaan PHP yang lama]]
- **Pakej, dokumentasi dan pangkalan data (2026-11-02)**
  - [[Pakej pemasangan Laravel yang bersih untuk pelanggan]]
  - [[Chrome headless print-to-pdf untuk dokumen bercetak]]
  - [[DBML dan dbdiagram.io untuk ERD]], [[Jana fail draw.io ERD daripada skema MySQL]], [[Graphviz dalam pelayar dengan viz.js untuk ERD]] (hab: [[Rajah dan ERD]])
  - [[Blade ParseError php sebaris bercampur blok php]], [[Blade ParseError tag komponen dalam komen CSS]]
- **Fasa 2, keluaran v1.1.0 dan pangkalan data (2026-11-17 hingga 19)**
  - [[Aliran kelulusan boleh dikonfigurasi berversi]]
  - [[Skop Eloquent bertembung nama dengan kaedah instance]]
  - [[Polling fetch tanpa X-Requested-With merosakkan url previous Laravel]]
  - [[Laravel Policy denyAsNotFound (404 bukan 403)]]
  - [[Fail keadaan sebenar bocor ke dalam ujian Laravel]]
  - [[Kekangan CHECK MySQL tidak dikesan ujian SQLite Laravel]]
  - [[FPDF Cell tidak memotong teks yang melimpah]]
  - [[php artisan serve tidak meneruskan pemboleh ubah DB ke pelayan]]
  - [[Prompt tersembunyi artisan di Windows tidak boleh dipaip]]
  - [[Semakan lebar blok kod PDF dengan Chrome dump-dom]]
  - [[Skrip SQL naik taraf idempotent untuk MySQL 8 dan MariaDB]]
- **Hotfix v1.1.0 dan pelayan (2026-11-19 hingga 25)**
  - [[Laravel TrustProxies dan IP pelanggan sebenar di belakang Cloudflare]]
  - [[MariaDB 10.5+ tolak CHECK pada lajur kunci asing CASCADE (ralat 1901)]] (hab: [[Pangkalan Data MySQL dan MariaDB]])
  - [[ClamAV clamdscan Access denied untuk fail upload PHP (--fdpass)]] (hab: [[Keselamatan Web]])
- **v1.2.0: dua pelayan, UI dan ciri baharu (2026-12-01 hingga 06)**
  - [[Penomboran versi semantik MAJOR.MINOR.PATCH]]
  - [[Composer config.platform untuk dua versi PHP pelayan]]
  - [[Laravel 13.45 TextMessage memecahkan logo emel terbenam]]
  - [[Kemas kini masa nyata Laravel - polling, SSE atau Reverb]]
  - [[Amaran fail pendua dengan hash SHA-256 dan token pelayan]]
  - [[Butang utama tidak kelihatan kerana warna CSS hanya ditakrif per halaman]]
  - Ujian: [[Laravel abaikan deprecation semasa ujian]], [[Ujian Laravel gagal dengan .env produksi]], [[Ujian Laravel dalam mod production gagal 419 CSRF]] (hab: [[Ujian Perisian]])
  - Log masuk: [[Sekatan IP mengunci seluruh pejabat di sebalik NAT]], [[Smart lockout - had log masuk ikut akaun dan kuki peranti]] (hab: [[Keselamatan Web]])
  - Pangkalan data: [[LIKE escape garis bawah berbeza antara SQLite dan MySQL]], [[MariaDB 12 tiada mysqldump, guna mariadb-dump]] (hab: [[Pangkalan Data MySQL dan MariaDB]])
- Lihat juga: [[Ujian Perisian]], [[OCR dan AI Tempatan]], [[PowerShell dan Windows]], [[CSS dan UI Web]], [[Keselamatan Web]], [[Pangkalan Data MySQL dan MariaDB]]

## Sumber asal
- https://laravel.com/docs
