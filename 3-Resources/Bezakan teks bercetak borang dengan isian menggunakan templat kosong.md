---
jenis: penyelesaian
dicipta: 2026-11-01
topik: OCR, AI tempatan, templat borang
up: "[[OCR dan AI Tempatan]]"
---
# Bezakan teks bercetak borang dengan isian menggunakan templat kosong

## Masalah
AI tempatan (LLM 8B) yang mengekstrak medan borang daripada teks OCR menyalin teks bercetak borang (label, pilihan, sampah OCR logo) sebagai nilai. Selepas cuba membandingkan teks imbasan dengan teks OCR borang kosong (templat), timbul tiga masalah lanjut:
1. Tarikh borang tulisan tangan hilang (null) walaupun ditanda dengan betul sebagai isian.
2. Isian yang kebetulan sama dengan perkataan bercetak seterusnya ("Bilangan unit: 3" lalu "3. PENGESAHAN") disangka cetakan.
3. Penapis "nilai mesti wujud dalam isian" membuang nilai yang AI betulkan daripada ralat OCR ("Keranl" → "Kerani", "O9-748" → "09-748").

## Punca
1. Dengan isian ditanda «…», AI menyalin tarikh seperti tertulis ("21/09/2026"), bukan format YYYY-MM-DD yang diminta, lalu pengesahan menolaknya.
2. Jejak balik LCS memilih padanan imbasan yang paling AWAL apabila ada seri.
3. Perbandingan tepat, sedangkan AI membetulkan ejaan.

## Penyelesaian
1. Jajarkan token (huruf kecil, dipisah pada bukan huruf/angka) teks imbasan dengan token templat menggunakan LCS bertoleransi (Levenshtein ≤ 1 untuk ≥ 4 huruf, ≤ 2 untuk ≥ 8). Token imbasan yang tidak sepadan = isian, dan dibalut «…» untuk AI sahaja.
2. Dalam jejak balik, langkau token imbasan jika LCS tidak memendek (utamakan padanan kemudian).
3. Normalkan tarikh hari-dahulu daripada AI kepada YYYY-MM-DD sebelum pengesahan, termasuk dalam sel jadual.
4. Penapis isian dibuat kabur (fungsi padanan yang sama), dan nombor telefon dibanding digit sahaja selepas O→0, l/I→1.
5. Simpan teks OCR asal; teks bertanda hanya dihantar kepada AI.

Hasil: padanan templat 96–97%; ketepatan medan borang 81.5% → 83.3% (sebelum T6: 70%).

## Arahan yang berjaya
~~~text
# jejak balik LCS: utamakan padanan kemudian
if ($l[($i+1)*$w+$j] === $l[$i*$w+$j]) { $i++; }                 // langkau token imbasan
elseif (sama($a[$i], $b[$j]) && $l[$i*$w+$j] === $l[($i+1)*$w+$j+1] + 1) { padan; $i++; $j++; }
else { $j++; }

# tarikh hari-dahulu → ISO
preg_match('#^(\d{1,2})[/.-](\d{1,2})[/.-](\d{4})$#', $nilai, $m) → sprintf('%04d-%02d-%02d', $m[3], $m[2], $m[1])
~~~
