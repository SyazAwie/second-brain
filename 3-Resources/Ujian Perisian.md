---
jenis: sumber
topik: ujian perisian
dicipta: 2026-10-25
up: "[[Laman Utama]]"
---
# Ujian Perisian

## Ringkasan dalam 3 ayat
Ujian automatik memastikan sesuatu pembaikan benar-benar berfungsi dan tidak rosak semula kemudian. Ujian yang baik mesti gagal bila pepijat wujud, bukan sekadar lulus. Nota ini ialah indeks kepada teknik dan perangkap ujian yang pernah ditemui.

## Perkara penting
- **Teknik**
  - [[Ujian mutasi manual]]: rosakkan kod dengan sengaja dan pastikan ada ujian yang gagal.
  - [[Uji paparan responsif guna iframe bila tetingkap tidak boleh diubah saiz]]: semak paparan telefon/tablet dalam satu tab.
  - [[Uji aliran berbilang pengguna guna konteks pelayar terasing]]: satu konteks pelayar bagi setiap peranan dalam aliran kelulusan.
  - [[Streamlit AppTest]]: uji setiap mod papan pemuka Streamlit tanpa pelayar.
  - [[Tangkap skrin Streamlit dengan Chrome headless]]: tunggu aplikasi siap dimuat sebelum tangkapan skrin automatik.
  - Ukur ketepatan OCR/AI dengan set dokumen yang sama sebelum & selepas setiap perubahan (lihat [[Laluan OCR hibrid Tesseract dan model penglihatan]]).
- **Perangkap yang pernah ditemui**
  - [[Ujian cuba semula Laravel tidak kesan fail yatim kerana hashName dicache]]: simulasi yang tidak meniru keadaan sebenar.
  - [[Laravel assertSessionHasErrors hilangkan ralat untuk permintaan seterusnya]]: artifak ujian, bukan pepijat aplikasi.
  - [[PHPUnit 12 dataProvider docblock tidak berfungsi]]: anotasi lama tidak lagi disokong.
  - [[PowerShell env kosong membuang pemboleh ubah dan withServerVariables kekal dalam ujian Laravel]]: `withServerVariables()` kekal untuk semua permintaan seterusnya dalam ujian yang sama.
  - [[MySQL TIMESTAMP gagal untuk tarikh selepas 2038]]: lulus ujian SQLite tidak menjamin lulus di MySQL.
  - [[Laravel di belakang cloudflared - URL permintaan guna Host yang ditulis semula]]: ujian dengan laluan relatif tidak meniru Host sebenar; dikesan oleh ujian mutasi.
- **Teknik khusus**
  - [[Emel Laravel berjenama dengan logo dibenam (CID)]]: uji emel tanpa menghantar (mailer `array`).
- **Ujian PDF dan pemasangan (2026-11-02)**
  - [[Ujian PDF FPDF gagal rawak kerana regex stream]]
  - [[Pakej pemasangan Laravel yang bersih untuk pelanggan]]: uji pemasangan baharu ikut panduan secara literal.
- **Ujian Fasa 2 dan pakej (2026-11-17 hingga 19)**
  - [[Fail keadaan sebenar bocor ke dalam ujian Laravel]]
  - [[Kekangan CHECK MySQL tidak dikesan ujian SQLite Laravel]]
  - [[artisan test filter dengan paip gagal dalam PowerShell (php bat Herd)]]
  - [[Tangkapan skrin dokumentasi automatik dengan Chrome DevTools MCP]]
- **Ujian pada persekitaran sebenar (2026-11-23 hingga 25)**
  - [[Uji import SQL pada versi MariaDB tepat dengan Docker]]: uji pada versi TEPAT pelayan sasaran.
  - [[Import phpMyAdmin melalui curl gagal senyap di Git Bash]]: automasi import melalui phpMyAdmin sebenar.
  - [[Ujian antivirus dengan fail EICAR]]: uji fail dijangkiti, fail bersih dan pengimbas mati.
  - [[Rakam video tutorial pelayar dengan Playwright dan CDP screencast]]: raptai automatik menemui data rekaan yang salah.
- **Matriks dua pelayan v1.2.0 (2026-12-06)**
  - [[Ujian Laravel gagal dengan .env produksi]]: suite ujian tidak lagi bergantung pada `.env`.
  - [[Laravel abaikan deprecation semasa ujian]]
  - [[Ujian Laravel dalam mod production gagal 419 CSRF]]
  - [[LIKE escape garis bawah berbeza antara SQLite dan MySQL]]: satu lagi beza SQLite dan MySQL.
- Lihat juga: [[Laravel]], [[CSS dan UI Web]], [[Pangkalan Data MySQL dan MariaDB]], [[Video Tutorial dan Rakaman Pelayar]]

## Sumber asal
- https://docs.phpunit.de
- https://laravel.com/docs/testing
