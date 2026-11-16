---
jenis: penyelesaian
topik: pandas, statsmodels, siri masa
dicipta: 2026-11-16
up: "[[Sains Data dan Ramalan Siri Masa]]"
---
# asfreq ffill mencipta baris palsu dalam siri masa

Berkaitan: [[2026-11-16]], [[Ramalan ARIMA h-langkah bentuk tertutup]]

## Masalah
Untuk membuang `ValueWarning` statsmodels ("No frequency information was provided"), kod menambah `df.asfreq('10min', method='ffill')`. Siri itu ada jurang berbulan-bulan, jadi langkah ini mencipta **70,323 baris palsu (29%)** yang menyalin baris sebenar terakhir. Kesannya:
- Saiz set data yang dilaporkan melambung.
- ARIMA mendapat ralat hampir sifar pada baris palsu (RMSE ≈ 3 MW berbanding ~94 MW pada baris sebenar).
- Perbandingan model menjadi berat sebelah.

## Punca
`asfreq(..., method='ffill')` mengisi setiap slot kosong dalam julat penuh, termasuk jurang 158 hari. Semua lajur dibekukan: MW, lag dan juga Hour.

## Penyelesaian
1. Simpan baris sebenar sahaja. Jangan sekali-kali forward-fill sasaran.
2. Untuk model ruang keadaan (ARIMA/SARIMAX), letak siri pada grid tetap dengan **NaN** pada slot kosong. Penapis Kalman melangkau pemerhatian yang tiada.
3. Kira lag ikut cap masa (anjakan pada grid), bukan ikut kedudukan baris, dan buang baris yang ciri lagnya tiada.
4. Semak: bilangan baris selepas pemprosesan mesti ≤ bilangan baris mentah sebenar.

## Arahan yang berjaya
~~~text
grid = pd.date_range(df.index.min(), df.index.max(), freq="10min")
y = df["MW"].reindex(grid)           # NaN pada jurang, tiada ffill
lag_1h = y.shift(6)                  # lag ikut cap masa
ARIMA(y[train], exog=X[train], order=(1,1,1)).fit()   # NaN dibenarkan pada endog
~~~
