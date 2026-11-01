\---

description: Penyelenggaraan mingguan second brain (ringkasan, kemas, cari fail kosong)

\---



Anda sedang menyelenggara vault Obsidian saya (second brain, struktur PARA). Ini ialah sesi penyelenggaraan mingguan. Ikut fasa di bawah MENGIKUT TERTIB. Jangan langkau fasa.



\## Peraturan wajib

\- Baca CLAUDE.md dahulu dan patuhi konvensyen penamaan, struktur folder dan bahasa di dalamnya.

\- JANGAN padam, pindah, gabung atau namakan semula mana-mana fail tanpa kelulusan saya dalam Fasa 2.

\- JANGAN ubah maksud atau isi teknikal nota. Pembetulan dibenarkan hanya untuk: format, frontmatter, pautan, ejaan yang jelas salah.

\- JANGAN sentuh: folder .obsidian/, .git/, .claude/, CLAUDE.md, dan folder template.

\- Guna `git mv` untuk pindah/namakan semula. Selepas namakan semula nota, cari dan kemas kini SEMUA \[\[pautan]] yang merujuk nama lama di seluruh vault (Obsidian tidak akan buat ini kerana perubahan dibuat di luar aplikasi).

\- Kekalkan format wikilink \[\[...]]. Tulis semua output dalam Bahasa Melayu.



\## Fasa 0: Persediaan

1\. Jalankan `git status`. Jika ada perubahan belum commit, commit dengan mesej: "snapshot sebelum penyelenggaraan mingguan YYYY-MM-DD" (guna tarikh hari ini).

2\. Kenal pasti fail yang dicipta atau diubah dalam 7 hari lepas (guna `git log --since="7 days ago" --name-status`).



\## Fasa 1: Imbasan (baca sahaja, jangan ubah apa-apa)

Kesan semua perkara berikut:

1\. \*\*Fail kosong\*\*: 0 bait, atau hanya ada frontmatter/tajuk tanpa isi.

2\. \*\*Fail yang mungkin tidak diperlukan\*\*: nota "Untitled"/"Tanpa tajuk", salinan pendua (nama hampir sama atau isi bertindih), lampiran (gambar/PDF) yang tidak dirujuk oleh mana-mana nota.

3\. \*\*Pautan rosak\*\*: \[\[pautan]] ke nota yang tidak wujud, dan embed !\[\[...]] yang rosak.

4\. \*\*Nota yatim\*\*: nota tanpa sebarang pautan masuk atau keluar.

5\. \*\*Frontmatter tidak lengkap\*\*: nota selesai masalah tanpa `up:` atau `topik:`, nota harian tanpa `up: "\[\[Indeks Nota Harian]]"`.

6\. \*\*Hab yang hilang\*\*: kumpulan 3 atau lebih nota dengan tema sama tetapi tiada nota hab/MOC.

7\. \*\*MOC tidak terkini\*\*: Laman Utama, hab topik (Laravel, OCR dan AI Tempatan, Ujian Perisian, PowerShell dan Windows, CSS dan UI Web, Keselamatan Web), Indeks Nota Harian yang tidak memaut ke nota berkaitan yang baharu.

8\. \*\*Salah letak folder\*\*: nota yang tidak berada dalam folder PARA yang sesuai (contoh: projek yang sudah tamat masih dalam Projek).

9\. \*\*Isu format\*\*: tajuk heading tidak konsisten, ejaan jelas salah, blok kod tanpa label bahasa.



\## Fasa 2: Laporan dan kelulusan

Bentangkan laporan dalam dua bahagian:



\*\*A. Pembaikan selamat (akan dibuat terus jika saya setuju secara umum):\*\*

menambah frontmatter, membetulkan pautan rosak yang jelas sasarannya, mengemas kini MOC, membetulkan format.



\*\*B. Perlu kelulusan satu per satu:\*\*

setiap fail untuk dipadam, dipindah, dinamakan semula atau digabungkan. Untuk setiap satu, beri jadual:

| Fail | Isu | Cadangan tindakan | Sebab |



Kemudian BERHENTI dan tunggu jawapan saya. Saya akan balas dengan nombor item yang diluluskan.



\## Fasa 3: Pelaksanaan

Laksanakan hanya apa yang diluluskan. Selepas selesai, sahkan semula tiada pautan rosak baharu yang terhasil.



\## Fasa 4: Ringkasan mingguan

Cipta nota `Ringkasan Mingguan YYYY-Www` (contoh: Ringkasan Mingguan 2026-W44) dalam folder yang sesuai mengikut CLAUDE.md, dengan:

\- `up: "\[\[Indeks Nota Harian]]"` dalam frontmatter

\- \*\*Apa yang saya kerjakan minggu ini\*\*: rumusan daripada nota harian, dikumpul ikut projek/topik, dengan \[\[pautan]] ke nota berkaitan

\- \*\*Masalah yang diselesaikan\*\*: senarai nota selesai masalah baharu, dikumpul ikut hab (Laravel, OCR dan AI Tempatan, PowerShell, CSS, dll.)

\- \*\*Pembelajaran utama\*\*: 3–5 poin paling penting minggu ini

\- \*\*Perkara tergantung\*\*: tugasan atau masalah yang disebut tetapi belum selesai (petik dari nota, jangan reka)

\- \*\*Statistik penyelenggaraan\*\*: bilangan nota baharu, fail dipadam, pautan dibaiki, nota yatim yang tinggal



Pautkan nota ringkasan ini dari \[\[Indeks Nota Harian]].



\## Fasa 5: Commit akhir

Commit semua perubahan dengan mesej: "penyelenggaraan mingguan YYYY-Www", kemudian `git push`.

Akhiri dengan laporan ringkas 5 baris tentang keadaan vault.

