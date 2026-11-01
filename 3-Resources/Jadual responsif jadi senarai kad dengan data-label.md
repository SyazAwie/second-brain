---
jenis: sumber
topik: CSS, reka bentuk UI responsif
dicipta: 2026-10-26
up: "[[CSS dan UI Web]]"
---
# Jadual responsif jadi senarai kad dengan data-label

## Ringkasan dalam 3 ayat
Jadual HTML biasa memaksa skrol ke tepi pada telefon. Dengan meletakkan label lajur dalam atribut `data-label` setiap sel, CSS boleh menukar setiap baris menjadi "kad" bertindan di bawah lebar tertentu. Markup kekal satu jadual sahaja untuk desktop dan telefon.

## Perkara penting
- Di bawah 576px: sembunyikan `thead`, jadikan `tr` blok, dan `td` flex dengan `justify-content: space-between`.
- Papar label dengan `td::before { content: attr(data-label); }`.
- Sel utama (cth. no. rujukan + nama dokumen) boleh dijadikan tajuk kad tanpa label.
- Gabungkan beberapa lajur yang panjang (cth. letak nama dokumen di bawah no. rujukan) untuk mengurangkan baris berbalut pada tablet.
- Untuk menguji tanpa mengubah saiz tetingkap, lihat [[Uji paparan responsif guna iframe bila tetingkap tidak boleh diubah saiz]].

## Sumber asal
- Digunakan dalam papan pemuka DMS PKINK (`dashboard/partials/gaya.blade.php`, 2026-10-26)

```css
@media (max-width: 576px) {
  .jadual thead { display: none; }
  .jadual tr { display: block; padding: 12px 16px; }
  .jadual td { display: flex; justify-content: space-between; border: 0; }
  .jadual td::before { content: attr(data-label); font-weight: 700; }
}
```

## Pautan berkaitan
- Nota harian: [[2026-10-26]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[CSS has untuk paparan bersyarat tanpa JavaScript]]
