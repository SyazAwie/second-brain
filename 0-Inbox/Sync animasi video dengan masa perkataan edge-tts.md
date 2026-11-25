---
jenis: sumber
topik: edge-tts, teks-ke-suara, penyegerakan, Remotion
dicipta: 2026-11-25
up: "[[Video Tutorial dan Rakaman Pelayar]]"
---
# Sync animasi video dengan masa perkataan edge-tts

## Ringkasan dalam 3 ayat
edge-tts boleh memulangkan masa setiap perkataan (WordBoundary) semasa menjana MP3, jadi elemen video boleh muncul atau diserlah tepat ketika perkataan itu disebut. Masa perkataan disimpan dalam `manifest.json` bersama tempoh MP3 sebenar (dibaca dengan `mutagen`). Dalam video, frasa dicari mengikut turutan dalam senarai perkataan dan masanya menjadi titik mula animasi.

## Perkara penting
- **Minta WordBoundary:** `edge_tts.Communicate(text, voice, rate="-5%", boundary="WordBoundary")`. Lalai ialah SentenceBoundary.
- **Unit masa:** `offset` dan `duration` dalam unit 100 ns, jadi bahagi dengan 10,000,000 untuk saat.
- **Token bersih:** tanda baca sudah dibuang; perkataan bersempang ("Api-Api", "masing-masing") kekal satu token.
- **Cari mengikut turutan:** setiap frasa dicari selepas frasa sebelumnya, supaya frasa hampir sama ("Asrama SMK Benut" berbanding "Asrama SK Benut") tidak keliru. Jika frasa tiada, lemparkan ralat supaya render gagal dengan jelas, bukan tersalah masa secara senyap.
- **Kumpulan "masing-masing":** baris yang disebut bersama kekal diserlah sehingga kumpulan seterusnya disebut.
- **Serlahan tenang:** latar baris beralih ke `#eff6ff` dalam 0.35s dan turun dalam 0.45s, dengan garis kiri amber melalui `box-shadow: inset` (tidak mengubah reka letak). Elemen dimunculkan 0.1s lebih awal supaya gerakan bertemu suara.
- **Senyap terbina:** setiap MP3 edge-tts ada ~0.1s senyap di awal dan ~1s di hujung. Jika tempoh slaid dikira daripada panjang MP3, jeda sebenar antara slaid lebih panjang daripada jangkaan; kira daripada perkataan terakhir jika mahu jeda lebih pendek.
- **Suara Bahasa Melayu:** `ms-MY-OsmanNeural` (dipilih) dan `ms-MY-YasminNeural`. Guna versi edge-tts terkini (7.3.1 berfungsi). Lihat juga [[Narasi TTS Bahasa Melayu dengan Azure AI Speech]].

## Sumber asal
- Projek: [[Video Pembentangan ABP 2027 - PPD Pontian]], [[2026-11-25]]
- Berkaitan: [[Video slaid HTML ke MP4 dengan Remotion]]
