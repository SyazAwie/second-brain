---
jenis: sumber
topik: web, JavaScript, kamera
dicipta: 2026-10-27
up: "[[CSS dan UI Web]]"
---
# Kamera pelayar dengan getUserMedia

## Ringkasan dalam 3 ayat
`navigator.mediaDevices.getUserMedia()` membuka kamera terus dalam halaman web: kamera belakang di telefon, webcam di laptop. Gambar diambil dengan melukis bingkai video ke `<canvas>`, kemudian ditukar kepada fail JPG dan dimasukkan ke medan `<input type="file">` biasa, jadi borang dan validasi pelayan tidak perlu diubah. API ini hanya berfungsi dalam **konteks selamat** (HTTPS atau localhost).

## Perkara penting
- Kamera belakang: `{ video: { facingMode: { ideal: 'environment' } } }`.
- Semak `window.isSecureContext` dan `navigator.mediaDevices?.getUserMedia` dahulu; jika tiada, sorok butang kamera atau beri mesej.
- Masukkan fail ke medan input dengan `DataTransfer` (`dt.items.add(fail); input.files = dt.files`), boleh untuk medan satu fail atau berbilang fail.
- Teknik yang sama berguna untuk ujian pelayar automatik (2026-12-06): `upload_file` Chrome DevTools MCP gagal pada input fail tersembunyi di sebalik butang "Pilih Fail". Ambil bait fail dengan `fetch(...).blob()`, bina `new File([...])`, masukkan melalui `DataTransfer`, dan **sahkan `input.files.length` sebelum menekan Simpan** (jika tidak, borang dihantar tanpa fail dan rekod sebenar tercipta).
- Tangani izin kamera **ditolak** dengan mesej yang jelas.
- Header `Permissions-Policy: camera=(self)` membenarkan kamera untuk laman sendiri sahaja.
- Telefon perlukan HTTPS, jadi untuk demo telefon perlu terowong HTTPS.
- Ujian automatik dalam Chrome boleh guna kamera palsu.
- Digunakan pertama kali untuk ambil gambar borang semasa muat naik, projek [[DMS PKINK - Sistem Arkib Digital]].

## Sumber asal
- MDN: MediaDevices.getUserMedia()

## Pautan berkaitan
- Nota harian: [[2026-10-27]]
- Berkait: [[Cloudflare Quick Tunnel untuk demo aplikasi dari komputer riba]]
