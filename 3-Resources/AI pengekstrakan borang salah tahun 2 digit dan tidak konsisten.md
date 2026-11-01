---
jenis: penyelesaian
topik: AI tempatan, Ollama, prompt
dicipta: 2026-10-26
up: "[[OCR dan AI Tempatan]]"
---
# AI pengekstrakan borang salah tahun 2 digit dan tidak konsisten

## Masalah
Model LLM tempatan (melalui Ollama) yang mengisi medan borang daripada teks OCR:
- menukar tarikh tulisan tangan "20/9/26" kepada **2021**-09-20, walaupun prompt menyatakan "tahun 2 digit 26 bermaksud 2026";
- memberi nilai berbeza bagi dokumen yang sama antara larian (cth. pilihan "Bahagian/Jabatan" bertukar kepada "Individu", medan kosong diisi "Jawatan Kosong").

## Punca
- Arahan dalam prompt tidak dijamin dipatuhi model kecil; penukaran abad ialah tekaan model.
- `temperature` 0.1 masih membenarkan rawak; hasil berubah setiap kali dijalankan.

## Penyelesaian
1. Normalkan tarikh SECARA DETERMINISTIK sebelum teks dihantar kepada AI: `dd/mm/yy` → `dd/mm/20yy` (atau `19yy` jika yy > tahun semasa + 1). Jangan sentuh rujukan fail seperti `100-2/1`.
2. Tetapkan `temperature: 0` dan `seed` tetap untuk tugas pengekstrakan data, supaya hasil boleh diulang dan diuji.
3. Ukur semula dengan set dokumen yang sama selepas setiap perubahan.

## Arahan yang berjaya
~~~text
preg_replace_callback(
  '#(?<![\d/])(0?[1-9]|[12]\d|3[01])\s*([/.-])\s*(0?[1-9]|1[0-2])\s*\2\s*(\d{2})(?![\d/])#',
  fn ($m) => "{$m[1]}/{$m[3]}/" . ((int) $m[4] <= (int) date('y') + 1 ? '20' : '19') . $m[4],
  $teks);

"options": {"temperature": 0, "seed": 42}
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-26]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[AI tempatan menyalin teks panduan prompt sebagai nilai medan]], [[AI tempatan menyalin nilai contoh few-shot ke dokumen lain]], [[Ollama lambat kerana model separuh di CPU - num_gpu 99]], [[Laluan OCR hibrid Tesseract dan model penglihatan]]
