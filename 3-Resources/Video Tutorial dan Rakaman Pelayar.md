---
jenis: sumber
topik: video tutorial, rakaman skrin, teks-ke-suara, indeks
dicipta: 2026-11-25
up: "[[Laman Utama]]"
---
# Video Tutorial dan Rakaman Pelayar

## Ringkasan dalam 3 ayat
Nota ini ialah indeks kepada teknik menghasilkan video tutorial aplikasi web secara automatik: langkah dijalankan oleh Playwright, dirakam melalui CDP screencast, dinarasikan dengan suara TTS Bahasa Melayu, dan dibina dengan ffmpeg. Aliran ini digunakan untuk siri video tutorial staf [[DMS PKINK - Sistem Arkib Digital]] (pelan 10 video, perintis 04 "Imbas dan Hantar", [[2026-11-24]]). Kelebihan utamanya ialah video boleh dijana semula apabila UI berubah.

## Perkara penting
- **Rakaman**
  - [[Rakam video tutorial pelayar dengan Playwright dan CDP screencast]]: bingkai tajam, kursor disuntik, raptai sebelum rakaman.
- **Narasi**
  - [[Narasi TTS Bahasa Melayu dengan Azure AI Speech]]: suara `ms-MY-OsmanNeural`, SSML, semakan singkatan automatik.
- **Penyuntingan**
  - [[ffmpeg concat demuxer memanjangkan video daripada bingkai berkadar berubah]]: sampel semula kepada kadar bingkai tetap.
- **Video slaid (tanpa rakaman skrin)**
  - [[Video slaid HTML ke MP4 dengan Remotion]]: slaid dibina semula sebagai komponen React, animasi ikut bingkai, tempoh dari manifest audio.
  - [[Sync animasi video dengan masa perkataan edge-tts]]: WordBoundary untuk serlahkan elemen ketika disebut.
  - [[Normalkan loudness video ke -16 LUFS dengan ffmpeg loudnorm]]: dua laluan, video disalin tanpa encode semula.
  - Contoh projek: [[Video Pembentangan ABP 2027 - PPD Pontian]]
- Lihat juga: [[Ujian Perisian]], [[Tangkapan skrin dokumentasi automatik dengan Chrome DevTools MCP]], [[Tangkap skrin Streamlit dengan Chrome headless]]

## Sumber asal
- Dokumentasi Playwright, Chrome DevTools Protocol (`Page.startScreencast`), Azure AI Speech dan ffmpeg
