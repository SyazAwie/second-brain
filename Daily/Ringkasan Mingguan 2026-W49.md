---
jenis: ringkasan-mingguan
minggu: 2026-W49
julat: 2026-11-30 hingga 2026-12-06
dicipta: 2026-12-07
up: "[[Indeks Nota Harian]]"
---
# Ringkasan Mingguan 2026-W49

Julat: Isnin 30 Nov hingga Ahad 6 Dis 2026. Ada lima nota harian: [[2026-11-30]], [[2026-12-01]], [[2026-12-02]], [[2026-12-03]] dan [[2026-12-06]]. Tiada nota untuk 4 dan 5 Dis.

## Apa yang saya kerjakan minggu ini

### [[DMS PKINK - Sistem Arkib Digital]]: dari semakan pelayan ke v1.2.0
- **Pelayan baharu di belakang Cloudflare (1 Dis):**
  - `ddms.pkink.gov.my` disemak dari luar. Masalah SSL dan header `Server` sudah selesai.
  - Risiko baharu dicatat: IP sebenar pengguna mungkin hilang ([[Laravel TrustProxies dan IP pelanggan sebenar di belakang Cloudflare]]).
- **Keputusan versi (1 Dis):** keluaran selepas ujian staf dinamakan **v1.2.0**, dan v1.1.1 disimpan untuk hotfix kecemasan ([[Penomboran versi semantik MAJOR.MINOR.PATCH]]). Versi sistem kini dipaparkan di footer dan sidebar. Cawangan `panduan-server-ddms2` di-push.
- **Demo melalui terowong dari laptop (3 dan 6 Dis):**
  - sleep dan hibernate dimatikan secara kekal semasa dicas ([[Elak laptop Windows sleep semasa hos sistem melalui terowong]]);
  - alamat tetap dinilai, dan keputusannya kekal dengan Quick Tunnel;
  - pilihan `--jam=0` ditambah pada `demo:terowong --sebenar` ([[Cloudflare Quick Tunnel untuk demo aplikasi dari komputer riba]]).
- **Ketepatan AI (3 Dis):** dalam 3 dokumen (22 medan), 82% medan diterima tanpa ubah. Kesan few-shot pembetulan belum boleh dinilai ([[AI tempatan menyalin nilai contoh few-shot ke dokumen lain]]).
- **v1.2.0 Phase 0 hingga 5 (6 Dis):**
  - Phase 0–1, dua pelayan (PR #45): lock Composer pada PHP 8.3.0, Laravel 13.45 (45 amaran menjadi 0), ClamAV `--fdpass` automatik, `mariadb-dump`, dan matriks Docker PHP 8.3/8.4 × MariaDB 10.11/12.3 ([[Composer config.platform untuk dua versi PHP pelayan]], [[Laravel 13.45 TextMessage memecahkan logo emel terbenam]], [[MariaDB 12 tiada mysqldump, guna mariadb-dump]]).
  - Phase 2–3 (PR #46, #47): kad kategori ikut bahagian, dan mod cerah/gelap dengan AA dalam kedua-dua mod ([[Mod gelap Bootstrap 5.3 tanpa kelipan dan semakan kontras WCAG]]).
  - PR #48: semua senarai kini 10 setiap halaman dengan lajur Bil. bersambung.
  - Phase 4 (PR #49): polling 20 s bersama Web Push ([[Kemas kini masa nyata Laravel - polling, SSE atau Reverb]]).
  - Phase 5: halaman Carian dengan laporan CSV/Excel/PDF dan ZIP bertera air. LIKE dikekalkan; FULLTEXT selepas 10 Dis ([[Laporan Excel selamat dengan PhpSpreadsheet]], [[Dropdown Tom Select terlindung di belakang panel backdrop-filter]]).
  - Phase 7 (pakej) dihentikan; Phase 6 + 7 menunggu ulasan SV.
- **Seluruh pejabat disekat semasa ujian staf (6 Dis):** semua staf berkongsi satu IP awam. Perlindungan log masuk ditukar kepada berlapis ([[Sekatan IP mengunci seluruh pejabat di sebalik NAT]], [[Smart lockout - had log masuk ikut akaun dan kuki peranti]]). 664 ujian lulus.
- **Helaian ujian SV "RALAT SISTEM DDMS" (6 Dis):** 5 isu siap dalam PR #51, termasuk butang yang tidak kelihatan dan amaran dokumen pendua ([[Butang utama tidak kelihatan kerana warna CSS hanya ditakrif per halaman]], [[Amaran fail pendua dengan hash SHA-256 dan token pelayan]]). 701 ujian lulus.

### Laptop dan peralatan (30 Nov hingga 3 Dis)
- **Upgrade storan:** PSREF mengesahkan ada slot M.2 2280 kedua yang kosong ([[Spesifikasi laptop Lenovo LOQ 15IAX9]], [[PSREF Lenovo tidak boleh dibaca WebFetch - ekstrak PDF dengan pdftotext]]).
- **Rangkaian:** internet perlahan berpunca daripada router WiFi kongsi, bukan laptop ([[Internet hotspot WiFi perlahan - diagnosis dari laptop Windows]]).
- **Pendrive:** 10 folder kosong yang dicipta oleh Android TV dibuang, dan pendrive disusun semula kepada 5 folder asas ([[Android TV cipta folder telefon pada pendrive]]).
- **Bateri:** Battery Conservation Mode dihidupkan (3 Dis).
- **Laman luar:** kesan "glitch" spideytracker.net ialah tema CRT yang disengajakan ([[Semak sama ada kesan glitch laman web disengajakan]]).

### Second Brain dan Claude Code (30 Nov, 7 Dis)
- Hook `UserPromptSubmit` dipasang supaya nota berkaitan dirujuk secara automatik ([[Hook UserPromptSubmit untuk carian Second Brain automatik]]). Peraturan CLAUDE.md global juga diluaskan.
- `codebase-memory-mcp` dinilai tetapi belum dipasang ([[codebase-memory-mcp - penilaian sebelum pasang]]).
- 7 Dis: penyelenggaraan W49 (nota ini). Hab baharu [[Claude Code dan Second Brain]] dicipta.

## Masalah yang diselesaikan
Ada 11 nota selesai masalah baharu, dikumpul mengikut hab `up:`:

### [[Ujian Perisian]] (3)
- [[Ujian Laravel gagal dengan .env produksi]]
- [[Laravel abaikan deprecation semasa ujian]]
- [[Ujian Laravel dalam mod production gagal 419 CSRF]]

### [[Laravel]] (2)
- [[Laravel 13.45 TextMessage memecahkan logo emel terbenam]]
- [[Butang utama tidak kelihatan kerana warna CSS hanya ditakrif per halaman]]

### [[Pangkalan Data MySQL dan MariaDB]] (2)
- [[MariaDB 12 tiada mysqldump, guna mariadb-dump]]
- [[LIKE escape garis bawah berbeza antara SQLite dan MySQL]]

### [[PowerShell dan Windows]] (1)
- [[PowerShell 5.1 merosakkan petikan dalam arahan docker exec]]

### [[CSS dan UI Web]] (1)
- [[Dropdown Tom Select terlindung di belakang panel backdrop-filter]]

### [[Keselamatan Web]] (1)
- [[Sekatan IP mengunci seluruh pejabat di sebalik NAT]]

### [[Claude Code dan Second Brain]] (1)
- [[PSREF Lenovo tidak boleh dibaca WebFetch - ekstrak PDF dengan pdftotext]]

Ada juga 12 nota sumber baharu:
- **[[Laravel]] (4):** [[Penomboran versi semantik MAJOR.MINOR.PATCH]], [[Composer config.platform untuk dua versi PHP pelayan]], [[Kemas kini masa nyata Laravel - polling, SSE atau Reverb]], [[Amaran fail pendua dengan hash SHA-256 dan token pelayan]]
- **[[PowerShell dan Windows]] (2):** [[Elak laptop Windows sleep semasa hos sistem melalui terowong]], [[Android TV cipta folder telefon pada pendrive]]
- **[[CSS dan UI Web]] (2):** [[Mod gelap Bootstrap 5.3 tanpa kelipan dan semakan kontras WCAG]], [[Semak sama ada kesan glitch laman web disengajakan]]
- **[[Keselamatan Web]] (2):** [[Smart lockout - had log masuk ikut akaun dan kuki peranti]], [[Laporan Excel selamat dengan PhpSpreadsheet]]
- **[[Claude Code dan Second Brain]] (2):** [[Hook UserPromptSubmit untuk carian Second Brain automatik]], [[codebase-memory-mcp - penilaian sebelum pasang]]

## Pembelajaran utama
1. **Had ikut IP tidak sesuai untuk pejabat di sebalik NAT.** Seluruh pejabat berkongsi satu IP awam, jadi sekatan IP mengunci semua orang sekali gus. Had perlu ikut akaun dan peranti, dan sekatan IP hanya untuk borang awam ([[Sekatan IP mengunci seluruh pejabat di sebalik NAT]], [[Smart lockout - had log masuk ikut akaun dan kuki peranti]]).
2. **Uji pada matriks pelayan sebenar, bukan satu persekitaran.** PHP 8.3/8.4 × MariaDB 10.11/12.3 dalam Docker menemui `mysqldump` yang hilang, amaran deprecation dan pergantungan pada `.env` ([[Composer config.platform untuk dua versi PHP pelayan]], [[MariaDB 12 tiada mysqldump, guna mariadb-dump]], [[Ujian Laravel gagal dengan .env produksi]]).
3. **Kemas kini keselamatan pakej boleh memecahkan ciri.** Laravel 13.45 memecahkan logo emel terbenam, dan ujian sedia ada yang mengesannya ([[Laravel 13.45 TextMessage memecahkan logo emel terbenam]]).
4. **Gaya yang ditakrif per halaman mudah tertinggal.** Butang utama tidak kelihatan pada halaman yang tidak menakrifkan warnanya. Takrif gaya bersama sekali sahaja ([[Butang utama tidak kelihatan kerana warna CSS hanya ditakrif per halaman]]).
5. **Kod baharu tidak menjejaskan proses yang sedang berjalan.** Terowong yang dibuka sebelum perubahan `--jam=0` tetap tamat mengikut had lama ([[2026-12-06]]).

## Perkara tergantung
Dipetik daripada nota. Status selepas tarikh nota tidak dicatat.
- **Cawangan belum di-push**, [[2026-12-06]]: `amaran-terowong-boleh-tutup` (`6ea323c`, "belum di-push") dan `ip-dikongsi` ("belum di-push"). Gabungan `versi-sistem` ke `main` (`6463dce`) juga "belum push `main`" ([[2026-12-01]]).
- **PR #51**, [[2026-12-06]]: "PR #51 dibuka (belum digabung)".
- **v1.2.0 Phase 6 + 7**, [[2026-12-06]]: "Update penuh (Phase 6 + 7) menunggu ulasan SV." `bina_pakej.py` juga perlu diselaraskan semasa v1.2.0 ([[2026-12-01]]).
- **FULLTEXT carian**, [[2026-12-06]]: "LIKE kekal untuk v1.2.0, FULLTEXT selepas 10 Dis."
- **Semakan pelayan selepas log masuk**, [[2026-12-01]]: "ClamAV dan akaun Super Admin perlu disemak selepas log masuk."
- **Ketepatan AI**, [[2026-12-03]]: "lebih banyak borang (5–10 bagi setiap kategori) akan diuji, kemudian analisis diulang".
- **RAM maksimum laptop**, [[Spesifikasi laptop Lenovo LOQ 15IAX9]]: "Angka 64 GB di atas belum disahkan dengan sumber rasmi" (PSREF menyatakan 32 GB).
- **codebase-memory-mcp**: "Belum dipasang setakat 30 Nov 2026" ([[codebase-memory-mcp - penilaian sebelum pasang]]).
- **DMS PKINK**, nota projek (belum ditanda): "Fasa R", "Tindakan pengerasan pelayan (dibuat sendiri)", "Fasa TB baki", "Set ujian berlabel 30–50 dokumen", "Senarai semakan sebelum produksi", "Takrifkan Peringkat 2". **Sasaran siap projek ialah 2026-12-11.**
- **[[Pengajian UiTM]]:** "Susulan FMLDS 2026: sijil penyertaan dan DOI paper belum diterima".
- **Dari W48, tiada kemas kini minggu ini:** video perintis 04 "menunggu semakan penyelia", Panduan Naik Taraf, pemasangan v1.0.1 di pelayan Windows, tugasan inventori dalam [[Senarai Projek - Laptop dan GitHub]].
- **Selesai sejak W48:** soalan v1.1.1 / Cloudflare dijawab dengan keputusan v1.2.0, dan cawangan `panduan-server-ddms2` di-push ([[2026-12-01]]).

## Statistik penyelenggaraan
Sesi penyelenggaraan 2026-12-07:
- **Nota baharu dalam julat W49:** 28, iaitu 5 nota harian, 11 nota selesai masalah dan 12 nota sumber. Sesi ini mencipta **2** lagi: hab [[Claude Code dan Second Brain]] dan ringkasan ini.
- **Fail dipadam:** 0
- **Fail dipindah:** 23, semuanya dari 0-Inbox ke 3-Resources. Inbox kini kosong.
- **Fail dinamakan semula:** 1. `Kawal tetapan Windows dari PowerShell melalui Add-Type C#` kini [[Kawal tetapan Windows dari PowerShell melalui Add-Type CSharp]], kerana `#` merosakkan pautan Obsidian.
- **Pautan rosak dibaiki:** 8.
  - 3 pautan ke nota `Add-Type C#`, dalam [[Ikon taskbar tersuai dengan PowerShell NotifyIcon]], [[PowerShell dan Windows]] dan [[2026-11-29]].
  - 5 pautan `[[Ringkasan Mingguan 2026-W49]]` dalam nota harian, dibaiki dengan mencipta nota ini.
- **Frontmatter dibaiki:** 5 nota.
  - `up:` diisi pada 3 nota.
  - `up:` ditukar ke hab baharu pada [[Hook UserPromptSubmit untuk carian Second Brain automatik]] dan [[PSREF Lenovo tidak boleh dibaca WebFetch - ekstrak PDF dengan pdftotext]].
- **MOC dikemas kini:** 9.
  - 6 hab topik.
  - [[Laman Utama]]: hab baharu ditambah.
  - [[Indeks Nota Harian]]: [[2026-12-03]], [[2026-12-06]] dan ringkasan ini ditambah.
  - [[DMS PKINK - Sistem Arkib Digital]]: [[2026-12-03]] ditambah dalam senarai nota harian.
- **Nota yatim yang tinggal:** 0
