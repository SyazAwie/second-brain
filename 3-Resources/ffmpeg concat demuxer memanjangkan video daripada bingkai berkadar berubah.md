---
jenis: penyelesaian
topik: ffmpeg, video tutorial, CDP screencast
dicipta: 2026-11-24
up: "[[Video Tutorial dan Rakaman Pelayar]]"
---
# ffmpeg concat demuxer memanjangkan video daripada bingkai berkadar berubah

## Masalah
Bingkai rakaman pelayar (CDP screencast) dihantar hanya apabila skrin berubah, jadi jarak antara bingkai tidak tetap (kadang-kadang kurang daripada 1/25 s). Video dibina dengan demuxer `concat` dan baris `duration` bagi setiap imej. Hasilnya video asas 131.8 s, sedangkan garis masa sebenar hanya 120.3 s. Audio narasi dan sari kata (diletakkan mengikut garis masa) mula lari daripada paparan, dan kad penutup muncul lewat.

## Punca
Setiap imej dalam demuxer `concat` membawa tempoh bingkainya sendiri (lalai 1/25 s). Baris `duration` yang lebih pendek daripada itu tidak memendekkan bingkai, jadi setiap bingkai yang rapat menambah masa dan jumlahnya membesar.

## Penyelesaian
1. Jangan guna `concat` + `duration` bagi bingkai berkadar berubah.
2. Sampel semula sendiri kepada urutan kadar tetap: untuk setiap bingkai output k pada masa k/30 s, ambil bingkai sumber terakhir sebelum masa itu. Cipta pautan keras (`fs.linkSync`) bernombor; tiada salinan fail.
3. Kodkan dengan `-framerate 30 -i urutan/%06d.jpg`. Tempoh video kini tepat sama dengan garis masa.
4. Sahkan dengan `ffprobe` (tempoh strim video dan audio) serta bingkai pada masa mula sari kata.

## Arahan yang berjaya
~~~text
ffprobe -v error -show_entries format=duration -of csv=p=0 asas.mp4
ffmpeg -framerate 30 -i urutan/%06d.jpg -vf "scale=1920:1080,format=yuv420p" -c:v libx264 -crf 12 asas.mp4
ffprobe -v error -show_entries stream=codec_type,duration -of csv=p=0 akhir.mp4
~~~

## Berkaitan
- Teknik: [[Rakam video tutorial pelayar dengan Playwright dan CDP screencast]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-11-24]]
- Hab: [[Video Tutorial dan Rakaman Pelayar]]
