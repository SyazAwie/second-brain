---
jenis: penyelesaian
topik: Python, pandas, siri masa
dicipta: 2026-11-16
up: "[[Sains Data dan Ramalan Siri Masa]]"
---
# Pandas tarikh DMY tertukar dengan format mixed

Berkaitan: [[2026-11-16]], [[asfreq ffill mencipta baris palsu dalam siri masa]]

## Masalah
Fail CSV cuaca (disimpan semula oleh Excel) mengandungi tarikh `D/M/YYYY H:MM` dan juga baris ISO `YYYY-MM-DD HH:MM:SS`. `pd.to_datetime(..., format='mixed')` membaca tarikh D/M/Y sebagai M/D/Y. Akibatnya hari dan bulan tertukar untuk setiap hari 1–12 (cth `2/1/2022` = 2 Jan menjadi 1 Feb). Tiada ralat dipaparkan.

Tanda-tanda:
- Julat tarikh melepasi data sebenar (tarikh "masa depan").
- Ada timestamp pendua dan jurang 6 hari yang ditampal oleh interpolasi.
- Kiraan baris setiap bulan tetap nampak normal, kerana pertukaran hari/bulan hanya menyusun semula hari dalam tahun yang sama.

## Punca
`format='mixed'` meneka format bagi setiap baris. Jika nombor pertama > 12, pandas terpaksa membacanya sebagai hari. Jika ≤ 12, ia mengandaikan bulan dahulu (dayfirst=False).

## Penyelesaian
1. Semak corak format dahulu: tukar setiap digit kepada `9` dan kira `value_counts()`.
2. Uji arah format: kira berapa baris dengan medan pertama > 12 dan medan kedua > 12. Jika medan kedua tidak pernah > 12, formatnya D/M/Y.
3. Parse setiap corak dengan format eksplisit (`%d/%m/%Y %H:%M`, `%Y-%m-%d %H:%M:%S`). Jangan guna `mixed`.
4. Sahkan hasil: peratus langkah berturutan +1 jam mesti ≥ 99.9%, dan julat tarikh mesti munasabah.
5. Jika menggabungkan data daripada beberapa sumber dan ada lajur yang kosong dalam satu sumber, gabung ikut lajur dengan `combine_first`, bukan `drop_duplicates` pada baris (jika tidak, nilai lajur lain hilang).

## Arahan yang berjaya
~~~text
pat = s.str.replace(r"\d", "9", regex=True); pat.value_counts()
m = s.str.fullmatch(r"\d{1,2}/\d{1,2}/\d{4} \d{1,2}:\d{2}")
t[m] = pd.to_datetime(s[m], format="%d/%m/%Y %H:%M")
(t.diff() == pd.Timedelta("1h")).mean()   # semakan
~~~
