---
jenis: sumber
topik: keselamatan web, kriptografi, PDF
dicipta: 2026-10-28
up: "[[Keselamatan Web]]"
---
# Kod pengesahan HMAC untuk dokumen bercetak ber-QR

## Ringkasan dalam 3 ayat
Untuk membuktikan slip atau sijil bercetak adalah tulen, cetak kod QR yang membuka halaman pengesahan awam dengan kod pendek. Kod itu ialah HMAC (contoh: 12 aksara pertama HMAC-SHA256 dengan kunci rahsia aplikasi) ke atas ID rekod dan tarikh kelulusan, jadi ia tidak boleh diteka walaupun ID berjujukan. Halaman pengesahan membaca status semasa daripada pangkalan data, jadi slip yang ditarik balik, dipadam atau diluluskan semula dipaparkan "tidak sah".

## Perkara penting
- Masukkan medan yang berubah (cth. tarikh kelulusan) dalam data HMAC: slip lama automatik tidak sah selepas dokumen diluluskan semula.
- Banding kod dengan `hash_equals` (masa tetap) dan hadkan kadar permintaan halaman awam.
- Paparkan maklumat minimum sahaja di halaman awam (tiada IC/emel).
- Menukar kunci rahsia aplikasi (`APP_KEY`) membatalkan semua slip lama.
- URL dalam QR ikut `APP_URL`: tetapkan alamat awam sebelum mencetak.
- Pemeriksaan: nyahkod QR yang dicetak (cth. jsQR dalam pelayar) untuk pastikan URL betul.
- Digunakan pertama kali dalam [[DMS PKINK - Sistem Arkib Digital]] bersama [[Tera Air PDF Laravel dengan GD dan FPDF (Windows)]].

## Sumber asal
- RFC 2104 (HMAC)

## Pautan berkaitan
- Nota harian: [[2026-10-28]]
- Berkait: [[Pengesahan dua faktor TOTP dalam Laravel]]
