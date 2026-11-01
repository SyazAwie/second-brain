---
jenis: penyelesaian
topik: AI tempatan, Ollama, prompt
dicipta: 2026-10-25
up: "[[OCR dan AI Tempatan]]"
---
# AI tempatan menyalin teks panduan prompt sebagai nilai medan

## Masalah
Pengekstrakan medan borang dengan model AI tempatan (Ollama, model 8B) mengisi medan teks panjang dengan nilai **"Teks panjang"**, iaitu teks panduan format dalam prompt, bukan maklumat daripada dokumen. Pada borang kosong, model juga menyalin label borang dan kadangkala mereka tarikh.

## Punca
- Prompt menyenaraikan setiap medan dalam bentuk `- kod "x" (Nama): teks panjang`. Bagi model kecil, teks selepas ":" kelihatan seperti contoh jawapan, bukan arahan.
- Panduan bagi teks/textarea berbentuk **label** ("teks", "teks panjang") dan bukan arahan.

## Penyelesaian
1. Tukar panduan kepada bentuk arahan, contohnya "salin teks berkaitan dari dokumen".
2. Tambah peraturan dalam prompt: teks selepas ":" ialah arahan dan bukan nilai; untuk borang kosong, guna null.
3. Bersihkan output: tolak nilai yang sama dengan teks panduan, label jenis data, atau "null"/"n/a". Jangan tolak perkataan yang mungkin sah, seperti "Tiada".
4. Uji semula dengan dokumen sebenar. Semakan manusia sebelum simpan tetap perlu.

## Arahan yang berjaya
~~~text
// selepas trim, banding huruf kecil
if (in_array(mb_strtolower($nilai), [mb_strtolower($panduan), mb_strtolower($labelJenis), 'teks', 'teks panjang', 'null', 'n/a'], true)) {
    return null; // biar pengguna isi sendiri di skrin semak
}
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-25]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[AI pengekstrakan borang salah tahun 2 digit dan tidak konsisten]], [[AI tempatan menyalin nilai contoh few-shot ke dokumen lain]]
