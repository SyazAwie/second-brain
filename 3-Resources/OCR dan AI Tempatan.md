---
jenis: sumber
topik: OCR dan AI
dicipta: 2026-10-25
up: "[[Laman Utama]]"
---
# OCR dan AI Tempatan

## Ringkasan dalam 3 ayat
OCR (Tesseract, dengan Poppler untuk menukar PDF kepada imej) membaca teks daripada dokumen yang diimbas. Model AI tempatan melalui Ollama kemudian cuba mengisi medan borang daripada teks OCR, tanpa API berbayar. Hasilnya hanya cadangan; semakan manusia tetap wajib sebelum disimpan.

## Perkara penting
- **Alat**
  - [[pdfseparate pecah PDF ikut muka surat]]: pecah PDF himpunan untuk diuji satu demi satu.
  - [[GLM-OCR - model OCR penglihatan tempatan]]: model penglihatan kecil yang boleh membaca tulisan tangan blok.
- **Teknik**
  - [[Laluan OCR hibrid Tesseract dan model penglihatan]]: Tesseract dahulu, model penglihatan hanya bagi muka surat berkeyakinan rendah.
  - [[Mengesan kotak tanda dan potongan pada borang imbasan dengan PHP GD]]: tanda visual (~~potongan~~, kotak [✓]/[□]) ditulis ke dalam teks OCR untuk AI.
  - [[Bezakan teks bercetak borang dengan isian menggunakan templat kosong]]: bandingkan imbasan dengan borang kosong, isian dibalut «…».
  - [[Queue Laravel database untuk kerja OCR berat]]: OCR/AI di latar dengan satu worker, halaman menunggu.
- **Masalah yang pernah ditemui**
  - [[Laravel OCR AI segerak gagal Maximum execution time 30 saat]]: OCR + AI segerak boleh melebihi had masa PHP.
  - [[AI tempatan menyalin teks panduan prompt sebagai nilai medan]]: prompt mesti berbentuk arahan, dan output mesti dibersihkan.
  - [[Tesseract salah baca borang huruf dalam kotak - buang garisan dahulu]]: buang garisan nipis sebelum OCR, pilih hasil terbaik.
  - [[Ollama lambat kerana model separuh di CPU - num_gpu 99]]: muatkan seluruh model ke GPU.
  - [[AI pengekstrakan borang salah tahun 2 digit dan tidak konsisten]]: normalkan tarikh secara deterministik, suhu 0.
  - [[AI tempatan menyalin nilai contoh few-shot ke dokumen lain]]: contoh few-shot hanya senaraikan nilai SALAH, jangan masukkan nilai betul.
- **Pemerhatian**
  - Borang kosong menghasilkan hingar (label borang, tarikh rekaan); ketepatan perlu diuji dengan borang yang sudah diisi.
- Digunakan dalam: [[DMS PKINK - Sistem Arkib Digital]]
- **Ketepatan dan penjajaran (2026-11-02)**
  - [[Ukur dahulu sebelum menukar bahasa Tesseract]]: `eng` 45/52 lawan `msa+eng` 38/52.
  - [[Jajaran afin dipesongkan titik terpencil guna RANSAC]]: jajar imbasan dengan templat borang.
- Lihat juga: [[Laravel]]

## Sumber asal
- https://github.com/tesseract-ocr/tesseract
- https://poppler.freedesktop.org
- https://ollama.com
