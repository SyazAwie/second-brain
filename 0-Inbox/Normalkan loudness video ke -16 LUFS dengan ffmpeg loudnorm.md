---
jenis: sumber
topik: ffmpeg, audio, loudness, video
dicipta: 2026-11-25
up: "[[Video Tutorial dan Rakaman Pelayar]]"
---
# Normalkan loudness video ke -16 LUFS dengan ffmpeg loudnorm

## Ringkasan dalam 3 ayat
Penapis `loudnorm` ffmpeg dalam dua laluan menormalkan audio video kepada sasaran loudness yang tepat (-16 LUFS, puncak -1.5 dBTP). Laluan pertama mengukur dan mencetak JSON; laluan kedua menggunakan nilai yang diukur dengan `linear=true` supaya bunyi tidak dimampatkan. Strim video disalin (`-c:v copy`), jadi kualiti gambar tidak berubah dan prosesnya pantas.

## Perkara penting
- **Laluan 1 (ukur):** `ffmpeg -i in.mp4 -vn -af loudnorm=I=-16:TP=-1.5:LRA=11:print_format=json -f null -`, kemudian baca `input_i`, `input_tp`, `input_lra`, `input_thresh` dan `target_offset` daripada stderr.
- **Laluan 2 (guna):** `-af loudnorm=...:measured_I=..:measured_TP=..:measured_LRA=..:measured_thresh=..:offset=..:linear=true -c:v copy -c:a aac -b:a 192k -ar 48000 -movflags +faststart`.
- **Hasil projek ABP:** sebelum -20.3 LUFS, selepas -16.0 LUFS (puncak -1.5 dBTP).
- **Semak audio tidak terpotong:** `-af silencedetect=noise=-45dB:d=0.4` menyenaraikan jeda senyap. Bilangan jeda patut sepadan dengan sempadan slaid, dan suara terakhir mesti habis sebelum video tamat.
- **Semak tiada slaid kosong:** ambil satu bingkai setiap slaid (`-ss t -frames:v 1`) dan susun dengan `-vf tile=4x3` dalam satu imej.
- Dibungkus sebagai `scripts/loudnorm.py` (Python + subprocess ffmpeg).

## Sumber asal
- Projek: [[Video Pembentangan ABP 2027 - PPD Pontian]], [[2026-11-25]]
- Berkaitan: [[Video slaid HTML ke MP4 dengan Remotion]], [[ffmpeg concat demuxer memanjangkan video daripada bingkai berkadar berubah]]
