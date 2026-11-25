---
jenis: sumber
topik: teks-ke-suara, Azure, Bahasa Melayu, video tutorial
dicipta: 2026-11-24
up: "[[Video Tutorial dan Rakaman Pelayar]]"
---
# Narasi TTS Bahasa Melayu dengan Azure AI Speech

## Ringkasan dalam 3 ayat
Azure AI Speech menyediakan dua suara neural Bahasa Melayu (Malaysia): `ms-MY-YasminNeural` (perempuan) dan `ms-MY-OsmanNeural` (lelaki). Peringkat percuma F0 memberi 0.5 juta aksara neural sebulan, jauh melebihi keperluan satu siri video tutorial (sekitar 25,000 aksara bagi 10 video). Narasi dihantar sebagai SSML melalui REST API, dijana ayat demi ayat dan dicache mengikut cincangan teks, jadi hanya ayat yang berubah dijana semula.

## Perkara penting
- Akaun: Azure for Students membenarkan rantau terhad (contohnya `eastasia`, bukan `southeastasia`). Semak suara tersedia dengan `GET https://<rantau>.tts.speech.microsoft.com/cognitiveservices/voices/list`.
- Simpan kunci sebagai pemboleh ubah persekitaran PENGGUNA, bukan dalam fail projek atau chat. Proses yang sudah berjalan tidak nampak pemboleh ubah baharu; skrip boleh membacanya terus daripada `HKCU\Environment` tanpa mencetaknya. Semak selepas kerja bahawa kunci tidak tertulis dalam mana-mana fail.
- SSML: `<voice name="ms-MY-OsmanNeural"><prosody rate="-10%">...</prosody></voice>`; `<break>` untuk jeda; `<say-as interpret-as="characters">` untuk mengeja singkatan.
- Singkatan: Osman membaca DMS, PKINK, OCR dengan baik secara biasa. Singkatan lain lebih jelas ditulis penuh ("No. KP" → "nombor kad pengenalan", "&" → "dan"). Semakan automatik menolak huruf besar di luar senarai dibenarkan, "&", "@" dan digit.
- Sari kata = teks narasi. Masa setiap ayat diketahui daripada audio, jadi sari kata selari tepat.
- Kod etika Microsoft: maklumkan bahawa suara dijana komputer (kad penutup video).
- edge-tts (pakej tidak rasmi, guna perkhidmatan Baca Kuat Edge) sesuai untuk SAMPEL sahaja: versi lama ditolak dengan HTTP 403 dan hanya berfungsi selepas naik taraf pakej.
- Google Cloud TTS juga ada suara ms-MY, tetapi senarai suara dan had percuma sukar disahkan, dan pengebilan mesti diaktifkan.

## Sumber asal
- Video tutorial DMS PKINK, [[2026-11-24]]
- Berkaitan: [[Rakam video tutorial pelayar dengan Playwright dan CDP screencast]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]

## Berkaitan
- Hab: [[Video Tutorial dan Rakaman Pelayar]]
