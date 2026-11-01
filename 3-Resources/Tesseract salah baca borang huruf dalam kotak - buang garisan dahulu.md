---
jenis: penyelesaian
topik: OCR, Tesseract
dicipta: 2026-10-26
up: "[[OCR dan AI Tempatan]]"
---
# Tesseract salah baca borang huruf dalam kotak - buang garisan dahulu

## Masalah
Borang yang diisi satu huruf setiap kotak (nama, telefon, username) dibaca Tesseract sebagai sampah, contohnya `S|Y|A|Z|M|I` menjadi `SIYVIAIZIMITI`. Keyakinan purata hanya ~65%. Menukar `--psm` (3, 4, 6, 11) tidak membantu.

Percubaan pertama membuang SEMUA larian piksel gelap yang panjang. Borang berkotak baik, tetapi surat yang ada kepala surat berwarna gelap menjadi lebih teruk (teks putih atas latar gelap hilang).

## Punca
- Garisan kotak dan jadual dibaca sebagai huruf `|`, `I` atau `l`.
- Buang garisan secara membuta tuli turut memadam blok gelap tebal.

## Penyelesaian
1. Tukar PDF kepada PNG 300dpi (pdftoppm), grayscale.
2. Cari larian piksel gelap mendatar (≥120px) dan menegak (≥70px) pada 300dpi.
3. Buang larian itu HANYA jika piksel kira-kira 6px di atas/bawah (atau kiri/kanan) kebanyakannya cerah, iaitu garisan NIPIS. Blok tebal dan huruf kekal.
4. Jalankan Tesseract serentak pada imej asal dan imej bersih, kemudian pilih hasil dengan keyakinan purata lebih tinggi supaya dokumen lain tidak menjadi lebih teruk.
5. Dalam PHP GD, simpan peta piksel sebagai rentetan (1 bait/piksel), bukan tatasusunan, supaya memori tidak meletup. Naikkan `memory_limit` sementara (A4 300dpi ~120MB).

Hasil: 65% → 81%; nama, alamat dan telefon dibaca betul. Kos tambahan ~2 s setiap halaman.

## Arahan yang berjaya
~~~text
pdftoppm -r 300 -png borang.pdf hal
php buang_garis.php hal-1.png bersih-1.png 120 70 6
tesseract bersih-1.png keluar -l msa+eng tsv
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-26]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Laluan OCR hibrid Tesseract dan model penglihatan]], [[GLM-OCR - model OCR penglihatan tempatan]], [[pdfseparate pecah PDF ikut muka surat]]
