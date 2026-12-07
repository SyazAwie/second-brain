---
jenis: sumber
topik: Laravel, muat naik fail, keselamatan
dicipta: 2026-12-06
up: "[[Laravel]]"
---
# Amaran fail pendua dengan hash SHA-256 dan token pelayan

## Ringkasan dalam 3 ayat
Untuk memberi amaran "fail ini sudah wujud" sebelum menyimpan, kira hash SHA-256 setiap fail di pelayan (jangan percaya hash daripada pelayar) dan cari padanan dalam lajur hash yang diindeks. Jika ada padanan, tahan input dan fail di pelayan dengan token rawak yang terikat kepada pengguna dan bertempoh, supaya pengguna boleh memilih Teruskan atau Batal tanpa memuat naik semula. Amaran mesti mengikut skop akses: dokumen yang pengguna tidak boleh lihat hanya disebut dengan satu ayat umum, tanpa tajuk, pemilik, pautan atau bilangan.

## Perkara penting
- Pendua = fail sama tepat (hash sama), bukan padanan kabur/OCR; mudah diterangkan dan tiada positif palsu.
- Indeks pada lajur hash: pada 100,000 baris, carian 0.5–1.6 ms dengan indeks berbanding ~64 ms tanpa indeks (MariaDB 10.4).
- Token: `Str::random(40)`, folder `sementara/{token}/` + `meta.json` (user_id, masa, input, senarai fail, ID padanan). Baca semula: semak corak token, pemilik dan tempoh; 404 jika gagal (dan padam jika tamat).
- Teruskan: bina semula permintaan (`$request->merge($input)`, `$request->files->set('fail', [new UploadedFile($laluan, $nama, $mime, null, true)])`) dan panggil kaedah simpan yang sama, supaya validasi dan logik tidak berganda. Padam folder dalam `finally` (berjaya atau gagal).
- Tiada fail yatim: padam semasa Batal, ralat, token tamat dibuka, dan arahan pembersihan berjadual; kecualikan folder sementara daripada sandaran.
- Rekod "Simpan Walaupun Pendua" dalam log audit bersama ID padanan (termasuk yang pengguna tidak boleh lihat, kerana log hanya untuk pentadbir).
- Arahan isi semula hash yang tiada (`chunkById`, bar kemajuan, hanya baris `NULL`) supaya selamat diulang.

### Tambahan 2026-12-07: semua laluan muat naik
- Semakan mesti hidup di pelayan pada SETIAP laluan yang menyimpan fail (muat naik biasa, isi digital, kemaskini, imbas). Jangan bergantung pada medan borang seperti `semak_pendua`: pelanggan boleh membuangnya. Uji setiap laluan dengan POST tanpa sebarang bendera dan pastikan amaran tetap keluar.
- Satu-satunya cara melepasi amaran ialah token Teruskan yang dikeluarkan pelayan. Tanda "sudah disahkan" disimpan sebagai atribut permintaan (`$request->attributes`), bukan input, supaya tidak boleh dipalsukan.
- Token sekali guna: semasa Teruskan, namakan semula `meta.json` kepada `meta.dituntut.json` secara atomik (`Storage::move`). Klik dua kali atau dua tab: tuntutan kedua gagal dan menerima 404.
- Aliran imbas (OCR): kira hash bait asal sebaik sahaja fail diterima dan beri amaran SEBELUM OCR, supaya kerja berat tidak dibazirkan.
- Semakan kedua, "kandungan yang sama": cap SHA-256 daripada kategori + nilai medan pengenal yang dinormalkan (trim, rapatkan ruang, huruf kecil, tarikh `Y-m-d`, nombor tanpa format, senarai disusun). Medan pengenal dipilih pentadbir bagi setiap kategori. Jika semua medan pengenal kosong, cap = `NULL` supaya borang kosong tidak sepadan sesama sendiri. Simpan cap dalam lajur berindeks dan kira semula bila medan pengenal kategori berubah.
- Backfill lajur cap dalam MySQL/MariaDB: lihat [[Kemas kini lajur indeks mengubah updated_at (ON UPDATE CURRENT_TIMESTAMP)]].

## Sumber asal
- Dokumentasi Laravel: File Storage, Requests (`UploadedFile`)
- Corak token sedia ada Imbas & Arkib dalam projek DMS

## Berkaitan
- Hab: [[Laravel]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-12-06]]
- Nota harian: [[2026-12-07]]
