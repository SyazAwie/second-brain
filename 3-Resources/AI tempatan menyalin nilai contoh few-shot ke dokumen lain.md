---
jenis: penyelesaian
topik: AI tempatan, Ollama, prompt
dicipta: 2026-10-28
up: "[[OCR dan AI Tempatan]]"
---
# AI tempatan menyalin nilai contoh few-shot ke dokumen lain

## Masalah
Untuk mengurangkan kesilapan berulang, pembetulan staf terdahulu dimasukkan ke dalam prompt AI pengekstrakan borang (few-shot): "AI beri X, betul Y". Arahan "JANGAN salin nilainya" turut ditulis. Dalam ujian sebenar, model tempatan (Ollama) **menyalin nilai betul dokumen lama** ke medan dokumen baharu yang sepatutnya kosong. Kesilapan asal ("ERASED BN" pada medan nama yang kosong) pula masih berlaku.

Berkait: [[AI tempatan menyalin teks panduan prompt sebagai nilai medan]].

## Punca
Model kecil tempatan mengikut contoh dalam prompt secara harfiah. Teks yang kelihatan seperti nilai jawapan cenderung disalin, dan arahan negatif ("jangan salin") lemah berbanding contoh konkrit. Selain hasil salah, ini juga membocorkan data satu dokumen ke dokumen lain.

## Penyelesaian
1. Prompt hanya menyenaraikan **nilai yang SALAH** bagi setiap medan ("X adalah SALAH"), dan "medan ini biasanya kosong" bila staf mengosongkannya. Nilai betul tidak pernah dimasukkan.
2. Abaikan pembetulan yang AI-nya kosong (tiada nilai salah untuk dielakkan).
3. Sediakan suis untuk mematikannya (pemboleh ubah persekitaran) dan alat penilaian dengan/tanpa contoh untuk perbandingan.
4. Ukur dengan dokumen berlabel yang **berbeza** daripada dokumen yang dibetulkan. Menguji pada dokumen yang sama memberi angka yang terlalu baik.

## Arahan yang berjaya
~~~text
Kesilapan lalu bagi jenis dokumen ini (dibetulkan oleh staf). Jangan ulang nilai ini;
jika teks yang sama muncul, ia bukan nilai medan itu:
- kod "nama_pemohon": "ERASED BN" adalah SALAH (medan ini biasanya kosong; guna null jika tiada nilai jelas)
~~~

## Pemerhatian kemudian (2026-12-03)
- Pembetulan staf **tidak melatih** model. Ia hanya menambah senarai nilai salah dalam prompt bagi **kategori yang sama**, iaitu satu pembetulan terkini bagi setiap medan, maksimum 8 medan.
- Ia berkesan untuk teks salah yang berulang (contoh: label bercetak diambil sebagai nilai). Ia tidak membantu kesilapan "hampir tepat" yang unik bagi setiap dokumen (contoh: digit tarikh tulisan tangan 3→7, username salah satu huruf), kerana punca kesilapan itu ialah OCR.
- Untuk menilai kesannya, perlu beberapa dokumen dalam kategori yang sama. Bandingkan ketepatan dokumen awal dengan dokumen kemudian, atau jalankan `ocr:nilai` dengan dan tanpa `--tanpa-few-shot`.

## Pautan berkaitan
- Nota harian: [[2026-10-28]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[AI pengekstrakan borang salah tahun 2 digit dan tidak konsisten]]
