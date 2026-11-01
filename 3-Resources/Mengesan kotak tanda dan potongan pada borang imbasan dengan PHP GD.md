---
jenis: penyelesaian
dicipta: 2026-11-01
topik: OCR, PHP GD, AI tempatan
up: "[[OCR dan AI Tempatan]]"
---
# Mengesan kotak tanda dan potongan pada borang imbasan dengan PHP GD

## Masalah
AI tempatan (LLM 8B) yang mengisi medan borang daripada teks OCR mengisi medan yang KOSONG dengan teks bercetak. Contohnya "Disokong" bagi "Disokong/ Tidak Sokong" yang belum dipilih, komen yang disalin daripada baris pilihan, dan amaun RM yang direka. Teks OCR Tesseract tidak membawa maklumat potongan (strikethrough) atau tanda ✓ dalam kotak.

Percubaan yang gagal sepanjang jalan:
1. Garisan kotak 0.5pt hilang apabila imej 300dpi dikecilkan 1/4, jadi kotak "bocor" ke latar dan tidak dikesan.
2. `Allowed memory size of 134217728 bytes exhausted`: tatasusunan PHP bool bagi setiap piksel, dan salinan imej 300dpi.
3. Pengesan potongan "satu baris mendatar gelap" tidak dapat membezakan huruf tebal pendek ("dan") daripada potongan, dan terlepas potongan yang sedikit condong.
4. Teks putih atas sepanduk gelap (kepala surat) disangka dipotong, dan huruf putihnya disangka kotak.
5. Prompt sahaja ("pilihan tanpa potongan = null") tidak dipatuhi oleh model 8B.
6. Dalam ujian Laravel, `Http::fake()` yang dipanggil berulang kali tidak menggantikan stub pertama.

## Punca
1. Pengecilan bilinear menjadikan garisan nipis kelabu cerah.
2. Peta piksel dalam tatasusunan PHP memakan ~16-32 bait setiap piksel.
3. Ciri yang sebenar ialah kesinambungan: garisan potongan meliputi celah antara huruf, huruf biasa tidak.
4. Seluruh bbox perkataan songsang sudah gelap.
5. Model kecil mengikut pola teks, bukan peraturan.
6. Stub `Http::fake` ditambah; stub pertama yang sepadan menang.

## Penyelesaian
1. Kecilkan 1/2, kabur 3x3 (`imageconvolution`), kemudian kecilkan ke 1/4. Garisan melebar dahulu.
2. Peta sebagai rentetan bait (`str_repeat("\0", n)`). Komponen bersambung melalui larian baris + union-find, bukan BFS piksel. Semak `getimagesize` dan had piksel sebelum memuat GD.
3. Potongan = garisan lurus (boleh condong, toleransi ±2px) dalam jalur tengah 25-75% yang meliputi ≥97% lebar perkataan. Langkau perkataan > 1.6 × median tinggi.
4. Langkau perkataan yang > 55% gelap. Kotak mesti ada "gelang" cerah di luar sempadannya.
5. Tulis penanda ke dalam teks (`~~x~~`, `[✓]`, `[□]`, aksara yang tidak dihasilkan oleh Tesseract), dan buat penapis berketentuan selepas AI. Pastikan penapis sempit kerana membuang nilai sebenar lebih teruk.
6. Daftar satu `Http::fake` dalam `setUp` dengan closure yang membaca sifat kelas.

Prinsip: ukur sebelum dan selepas dengan set dokumen berlabel. Bandingkan dokumen lain dua kali, kerana LLM pada GPU tidak sepenuhnya berketentuan walaupun suhu 0 + seed.

## Arahan yang berjaya
~~~text
# kabur sebelum kecil (garisan nipis kekal)
$separuh = imagescale($im, intdiv(imagesx($im), 2), intdiv(imagesy($im), 2), IMG_BILINEAR_FIXED);
imageconvolution($separuh, [[1,1,1],[1,1,1],[1,1,1]], 9, 0);
$kecil = imagescale($separuh, $w, $h, IMG_BILINEAR_FIXED);

# peta jimat memori
$peta = str_repeat("\0", $w * $h);  $peta[$y * $w + $x] = "\1";

# Http::fake sekali, jawapan berubah
Http::fake(['*/api/generate' => fn () => Http::response(['response' => json_encode($this->jawapan)])]);
~~~
