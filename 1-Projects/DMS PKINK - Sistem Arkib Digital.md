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
- [x] Dokumentasi projek: README 5.2 & 5.11, CLAUDE.md (PR #9, 2026-10-26)
- [x] Persediaan produksi: pemohon tidak boleh sokong/lulus permohonan sendiri, locale BM + halaman ralat BM, SRI untuk CDN (PR #10, 2026-10-27)
- [x] Semakan UI penuh desktop & telefon, termasuk paginasi rosak (PR #11, 2026-10-27)
- [x] README ditulis semula & `.env.example` MySQL (PR #12, #13, 2026-10-27)
- [x] Fasa K, T, S: sandaran automatik DB + fail ke OneDrive, log audit lebih lengkap, semakan integriti fail SHA-256 (PR #14–#16, 2026-10-27)
- [x] Fasa P: tukar peranan aktif, kamera semasa muat naik, loceng notifikasi, Web Push (PR #17–#20, 2026-10-27)
- [x] Fasa P kumpulan 1: Tong Sampah, Status Sistem, notifikasi emel, penapis Kelulusan, eksport CSV, carian teks OCR (PR #21, 2026-10-27)
- [x] Fasa P kumpulan 2: pratonton + salinan bertera air, slip kelulusan ber-QR + halaman pengesahan awam (PR #22, 2026-10-28)
- [x] Fasa P baki: sejarah permohonan, delegasi kelulusan, tempoh simpanan & pelupusan, 2FA, `ocr:nilai`, rekod pembetulan AI + few-shot (PR #23, 2026-10-28)
- [x] Tukar peranan: satu peranan pada satu masa (PR #24, 2026-10-28)
- [x] Fasa Keselamatan: pemeriksaan fail muat naik, Pusat Keselamatan, butang kecemasan, sandaran tahan ransomware, Pelan Tindak Balas Insiden (PR #25, 2026-10-28)
- [x] Sidebar 4 kumpulan + favicon/ikon PWA logo PKINK (PR #26, 2026-10-28)
- [x] Emel sistem berjenama (PR #27, 2026-10-28)
- [x] Fasa D: Mod Demo, Mod Percubaan, Cloudflare Quick Tunnel + kod akses terowong (PR #28, 2026-10-28)
- [x] Uji demo di telefon sebenar melalui terowong (D6, 2026-11-01)
- [x] T2 queue: OCR/AI di latar, satu worker, halaman menunggu (PR #29, #30, 2026-11-01)
- [x] Fasa H (serahan): pakej pemasangan UAT, tag `v1.0.0` (PR #41) dan Panduan Ujian untuk SV, tag `v1.0.1` (PR #42), 2026-11-02
- [ ] Fasa R
- [ ] Tindakan pengerasan pelayan (dibuat sendiri)
- [x] Templat zon setiap medan + pengesan kotak ✓ untuk borang BD → dibuat secara generik sebagai T6 tanda visual (PR #31, 2026-11-01)
- [x] Fasa TB: templat borang kosong (folder `Templat/`), isian «…» untuk AI, cadangan kategori (PR #32, 2026-11-01)
- [x] TB6 borang siap untuk dimuat turun (templat asal diisi + cop + QR) (PR #35, 2026-11-02)
- [ ] Fasa TB baki: TB4 beza imej, TB7 manual
- [ ] Set ujian berlabel 30–50 dokumen untuk angka pembentangan PKINK
- [ ] Senarai semakan sebelum produksi (rujuk `PROGRESS.md` bahagian 0.3)
- [x] Bahasa Melayu untuk mesej validasi dan halaman ralat (PR #10, 2026-10-27)
- [x] Kemas kini README.md (PR #12, 2026-10-27)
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
- 2026-11-01: 439 ujian. OCR/AI kini di latar melalui queue (lihat [[Queue Laravel database untuk kerja OCR berat]]); ketepatan 4 borang BD 70% → 83% melalui tanda visual dan templat borang kosong (lihat [[Mengesan kotak tanda dan potongan pada borang imbasan dengan PHP GD]], [[Bezakan teks bercetak borang dengan isian menggunakan templat kosong]]). Penapis AI mesti sempit: membuang nilai sebenar lebih teruk daripada terlepas nilai rekaan.
- 2026-10-28: 387 ujian. Kod 2FA melalui emel ditolak; kekal aplikasi authenticator + kod pemulihan (lihat [[Pengesahan dua faktor TOTP dalam Laravel]]).

- 2026-11-02: **Fasa H siap**: pakej pemasangan UAT (zip + DB + manual pengguna PDF + panduan pemasangan Windows/Linux), PR #41 tag `v1.0.0`; Panduan Ujian di Komputer Riba untuk SV, PR #42 tag `v1.0.1`; PDF Carta Alir Sistem dan PDF ERD (27 jadual) untuk SV. 479 ujian. Bahasa OCR kekal `eng` selepas diukur. Lihat [[Pakej pemasangan Laravel yang bersih untuk pelanggan]], [[Ukur dahulu sebelum menukar bahasa Tesseract]], [[Windows Defender MpCmdRun gagal dari PHP sehingga semua fail dianggap virus]], [[Set-Location gagal senyap menyebabkan arahan berjalan dalam folder salah]], [[Graphviz dalam pelayar dengan viz.js untuk ERD]].
- 2026-11-17: **Fasa 2** kawalan akses (404 bagi rekod tanpa akses) dan aliran kelulusan boleh dikonfigurasi berversi. Lihat [[Aliran kelulusan boleh dikonfigurasi berversi]], [[Laravel Policy denyAsNotFound (404 bukan 403)]], [[Skop Eloquent bertembung nama dengan kaedah instance]], [[Polling fetch tanpa X-Requested-With merosakkan url previous Laravel]], [[Fail keadaan sebenar bocor ke dalam ujian Laravel]], [[sapi_windows_set_ctrl_handler untuk Ctrl+C dalam PHP CLI Windows]].
- 2026-11-18: persediaan dan ujian hujung ke hujung Fasa 2; pakej v1.1.0 dibina dan diuji pasang bersih. Lihat [[Kekangan CHECK MySQL tidak dikesan ujian SQLite Laravel]], [[Tangkapan skrin dokumentasi automatik dengan Chrome DevTools MCP]], [[FPDF Cell tidak memotong teks yang melimpah]], [[Prompt tersembunyi artisan di Windows tidak boleh dipaip]].
- 2026-11-19: semakan PDF, Tarik Balik Arkib, UAT staging dan Panduan Naik Taraf v1.0.1 → v1.1.0 (diuji naik taraf sebenar + rollback); **v1.1.0 dikeluarkan** (tag `v1.1.0`, PR #44 merged, 594 ujian). Lihat [[Semakan lebar blok kod PDF dengan Chrome dump-dom]], [[Skrip SQL naik taraf idempotent untuk MySQL 8 dan MariaDB]], [[php artisan serve tidak meneruskan pemboleh ubah DB ke pelayan]], [[PowerShell 5.1 membuang argumen rentetan kosong kepada program luar]], [[MySQL TIMESTAMP gagal untuk tarikh selepas 2038]].
- 2026-11-19: semakan IP pengguna di belakang Cloudflare; keputusan v1.1.1 atau tetapan pelayan belum dibuat. Lihat [[Laravel TrustProxies dan IP pelanggan sebenar di belakang Cloudflare]].
- 2026-11-23 hingga 24: **hotfix v1.1.0** kerana import gagal di pelayan PKINK (ralat #1901 pada MariaDB 10.11 / 12.x). Tindakan tiga kunci asing ditukar kepada RESTRICT, diuji pada versi tepat pelayan dengan Docker, dan `dms_pkink.sql` kini menyemak dirinya sendiri. Cawangan hotfix digabung ke `main` tanpa tag baharu; v1.1.0 + Pembetulan_v1.1.0 diserahkan kepada penyelia, dan v1.1.1 menunggu jawapan berkenaan Cloudflare. 598 ujian. Lihat [[MariaDB 10.5+ tolak CHECK pada lajur kunci asing CASCADE (ralat 1901)]], [[Uji import SQL pada versi MariaDB tepat dengan Docker]], [[Ralat tersuai dalam fail SQL tanpa prosedur melalui sql_mode]], [[Import phpMyAdmin melalui curl gagal senyap di Git Bash]], [[XAMPP MariaDB gagal start kerana jadual sistem mysql.db rosak]].
- 2026-11-24: perancangan siri 10 video tutorial staf dan video perintis 04 "Imbas dan Hantar" (menunggu semakan penyelia). Lihat [[Video Tutorial dan Rakaman Pelayar]].
- 2026-11-25: punca mesej "Fail tidak dapat diimbas untuk virus" di pelayan Linux (clamdscan tanpa `--fdpass`), dan PDF "Panduan Pembetulan Server" (18 halaman) untuk pentadbir pelayan, dalam cawangan `panduan-server-ddms2` (belum push). Lihat [[ClamAV clamdscan Access denied untuk fail upload PHP (--fdpass)]], [[Ujian antivirus dengan fail EICAR]], [[Semak SSL certificate setiap vhost Apache dengan openssl s_client]].
- 2026-12-01: semakan pautan baharu `ddms.pkink.gov.my` (di belakang Cloudflare): SSL dan header `Server` selesai; risiko IP sebenar hilang dicatat (PROGRESS #44). Keluaran seterusnya dinamakan **v1.2.0** (selepas maklum balas ujian staf; v1.1.1 untuk hotfix kecemasan). Versi sistem kini dipaparkan di halaman log masuk dan sidebar (`main` `6463dce`). Lihat [[Penomboran versi semantik MAJOR.MINOR.PATCH]], [[Laravel TrustProxies dan IP pelanggan sebenar di belakang Cloudflare]].
- 2026-12-06: **v1.2.0 Phase 0–5 siap** mengikut prompt penyelia (`Prompt_Claude_Code_DMS_v1.2.0.md`).
  - Phase 1 dua pelayan, PHP 8.3 Linux dan 8.4 Windows (PR #45).
  - Phase 2 kad kategori ikut bahagian pemilik, dengan SQL `jenis_dokumen.bahagian_id` (PR #46).
  - Phase 3 mod cerah/gelap dengan AA dalam kedua-dua mod (PR #47).
  - Senarai 10 setiap halaman dengan lajur Bil., dan warna status Selesai (PR #48).
  - Phase 4 kemas kini langsung, polling 20 s bersama Web Push (PR #49).
  - Phase 5 halaman Carian: carian langsung, penapis, laporan CSV/Excel/PDF, ZIP bertera air, dan dropdown boleh-taip.
  - Keputusan: FULLTEXT ditangguh selepas 10 Dis (LIKE ~0.5 s pada 10k dokumen, 1.2–5.5 s pada 50k).
  - 645 ujian.
  - Lihat [[Composer config.platform untuk dua versi PHP pelayan]], [[Laravel 13.45 TextMessage memecahkan logo emel terbenam]], [[Mod gelap Bootstrap 5.3 tanpa kelipan dan semakan kontras WCAG]], [[Kemas kini masa nyata Laravel - polling, SSE atau Reverb]], [[Laporan Excel selamat dengan PhpSpreadsheet]].
- 2026-12-06 (petang): Phase 7 dihentikan; update penuh menunggu ulasan SV. Semasa ujian staf, perlindungan log masuk ditukar kepada **berlapis** (had ikut No. KP, kuki peranti dipercayai, sekatan IP automatik hanya pada borang awam, had pendaftaran 60/jam + 300 menunggu), kerana seluruh pejabat berkongsi satu IP. Cawangan `ip-dikongsi`, 664 ujian, belum di-push. Lihat [[Smart lockout - had log masuk ikut akaun dan kuki peranti]], [[Sekatan IP mengunci seluruh pejabat di sebalik NAT]].
- 2026-12-06 (malam): helaian ujian SV "RALAT SISTEM DDMS" (5 isu) siap dalam `ralat-061226` (dari `ip-dikongsi`), **PR #51 dibuka, belum digabung**. Keputusan: semakan pendua tanpa Tong Sampah dan hanya pada Utama > Dokumen > Muat Naik; seksyen pejabat tanpa peringkat turut disembunyikan daripada pemohon. Skrip SQL baharu `database/sql/v120_02_indeks_hash_imbasan.sql` mesti dijalankan sebelum kod dipasang dan dimasukkan dalam naik taraf Phase 7. 701 ujian. Lihat [[Butang utama tidak kelihatan kerana warna CSS hanya ditakrif per halaman]], [[Amaran fail pendua dengan hash SHA-256 dan token pelayan]].
- 2026-12-07: **pakej v1.2.0 siap** (PR #51 hingga #56 digabung, tag `v1.2.0` di-push). `naik-taraf/` kini untuk v1.1.0 → v1.2.0 (00 kunci asing + v120_01 hingga 04). Dokumen baharu dalam BM harian (Arial 11 pt), carta alir dan ERD dijana semula dan masuk pakej (PR #57 digabung, `main` `125ce5a`; tag `v1.2.0` pada `e4d9de0`, commit binaan zip). Diuji: pasang bersih dari zip dan naik taraf daripada v1.1.0 menggunakan arahan teks PDF, pada PHP 8.3 + MariaDB 10.11 dan PHP 8.4 + MariaDB 12.3. 868 ujian. Lihat [[Uji arahan panduan naik taraf daripada teks PDF dalam Docker]], [[Python 3.10.11 tarfile extractall tiada parameter filter]].

## Pautan berkaitan
- Area: [[Latihan Industri PKINK]]
- Topik: [[Laravel]], [[Ujian Perisian]], [[OCR dan AI Tempatan]], [[Keselamatan Web]], [[CSS dan UI Web]], [[PowerShell dan Windows]], [[Pangkalan Data MySQL dan MariaDB]], [[Video Tutorial dan Rakaman Pelayar]]
- Nota harian: [[2026-10-25]], [[2026-10-26]], [[2026-10-27]], [[2026-10-28]], [[2026-11-01]], [[2026-11-02]], [[2026-11-03]], [[2026-11-16]], [[2026-11-17]], [[2026-11-18]], [[2026-11-19]], [[2026-11-23]], [[2026-11-24]], [[2026-11-25]], [[2026-12-01]], [[2026-12-03]], [[2026-12-06]]
