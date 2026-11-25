---
jenis: projek
status: siap
mula: 2026-11-25
sasaran_siap: 2026-11-25
siap: 2026-11-25
---
# Video Pembentangan ABP 2027 - PPD Pontian

## Matlamat
Tukar slaid HTML "Permohonan Peruntukan Penyelenggaraan ABP 2027" (12 slaid, 16:9) dan skrip suara latar kepada satu video MP4 1920×1080 dengan suara TTS Bahasa Melayu. Reka letak, warna, fon, data dan animasi mesti sama seperti slaid HTML, dan elemen diserlahkan ketika disebut.

## Tugasan
- [x] Fasa 1: persediaan (Node, Python 3.10 melalui `py`, Remotion, edge-tts, mutagen)
- [x] Fasa 2: suara, sampel Yasmin dan Osman, pilih **Osman**; 12 MP3 + `manifest.json` dengan masa perkataan
- [x] Fasa 3: tema, komponen, slaid 1–4
- [x] Fasa 4: slaid 5–12
- [x] Fasa 5: sync dengan suara (kad slaid 3 & 11, baris jadual slaid 6, 9, 10)
- [x] Fasa 6: render, loudness -16 LUFS, semakan akhir

## Nota dan keputusan
- **Hasil:** `out/ABP_2027_PPD_Pontian.mp4`, H.264 + AAC, 1080p30, 3 min 56 s (7,085 bingkai), 14.6 MB, -16.0 LUFS.
- **Suara:** `ms-MY-OsmanNeural`, kelajuan -5%.
- **Mula dengan navy:** slaid pertama tidak pudar dari putih (berbeza sedikit daripada HTML, atas permintaan).
- **Tempoh slaid** = panjang MP3 + 0.6s + 0.9s. Jeda sebenar antara slaid ~2.6s kerana MP3 edge-tts ada ~1s senyap di hujung. Pengguna menerima.
- **Percanggahan kecil skrip berbanding slaid dilaporkan, tidak diubah:** asterisk "Pulai Sebatang*" tanpa nota kaki; frasa "sebelas skop" dalam skrip slaid 10; 8.3% berbanding 8.25% (pembundaran).
- **Jana semula** jika skrip berubah: `npm run tts -- --voice osman` kemudian `npm run final`.

## Pautan berkaitan
- Folder kerja: `C:\UITM\DEGREE\SEM7\video-Tom`
- Salinan GitHub (peribadi): https://github.com/SyazAwie/video-abp-2027-ppd-pontian
- Teknik: [[Video slaid HTML ke MP4 dengan Remotion]], [[Sync animasi video dengan masa perkataan edge-tts]], [[Normalkan loudness video ke -16 LUFS dengan ffmpeg loudnorm]]
- Masalah diselesaikan: [[Python MSYS2 tiada pip - guna py launcher]]
- Hab: [[Video Tutorial dan Rakaman Pelayar]]
- Nota harian: [[2026-11-25]]
