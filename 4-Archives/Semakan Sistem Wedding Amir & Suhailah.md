---
jenis: sumber
topik: semakan sistem / web review
dicipta: 2026-10-27
---
# Semakan Sistem Wedding Amir & Suhailah

## Ringkasan dalam 3 ayat
Kawan minta semak laman Wedding Camera dia (dibina atas Netlify + Google Apps Script + Google Drive) dari segi keselamatan, kemampuan tampung ramai pengguna serentak, aksesibiliti, dan kesesuaian UI untuk pelbagai skrin. Antara muka cantik dan responsif merentas telefon/tablet/desktop, tetapi bahagian backend perlu diperkukuh dan mungkin tidak tahan beban berpuluh tetamu serentak semasa majlis. Laporan penuh disediakan sebagai fail PDF untuk dihantar kepada kawan.

## Perkara penting
- **Verdict ringkas (versi umum):**
  - Responsif / UI — **baik**, tiada masalah susun atur pada mana-mana saiz skrin.
  - Aksesibiliti — **sederhana**; boleh dibaiki (benarkan zoom, gelapkan warna label untuk kontras lebih baik).
  - Kapasiti ramai serentak — **lemah**; bottleneck di bahagian backend (Apps Script + Drive), bukan hosting.
  - Keselamatan — **perlu diperkukuh** di bahagian backend (pengesahan & kawalan akses). *Butiran teknikal kelemahan sengaja tidak disimpan di sini — rujuk laporan PDF.*
- **Pendekatan semakan:** pemerhatian sahaja — baca kod yang terdedah kepada umum, render di pelayar, dan ukur kontras automatik. Tiada sebarang pencerobohan dilakukan terhadap sistem sebenar.
- **Prinsip penting:** untuk laman jenis ini, keselamatan tidak boleh bergantung pada "kunci" di sisi pelayar sahaja — perlu disahkan di server.
- **Teknik baharu dipelajari:** render laporan HTML → PDF guna Chrome headless (`--print-to-pdf`); ukur kontras warna secara automatik guna JavaScript di DevTools.

## Sumber asal
- Laman: https://amir-cinta-ila-wedding.netlify.app
- Laporan penuh: `C:\Users\syazw\Downloads\Semakan-Sistem-Amir-Suhailah-Wedding.pdf`
- Nota harian: [[2026-10-27]]

## Pautan berkaitan
- Berkait: [[Pindah laman Netlify dengan fungsi berjadual ke cPanel]], [[Uji paparan responsif guna iframe bila tetingkap tidak boleh diubah saiz]]
