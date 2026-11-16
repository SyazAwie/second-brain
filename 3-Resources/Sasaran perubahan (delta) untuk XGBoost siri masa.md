---
jenis: sumber
topik: pembelajaran mesin, ramalan siri masa
dicipta: 2026-11-16
up: "[[Sains Data dan Ramalan Siri Masa]]"
---
# Sasaran perubahan (delta) untuk XGBoost siri masa

Berkaitan: [[2026-11-16]], [[Ujian Diebold-Mariano]], [[Ramalan ARIMA h-langkah bentuk tertutup]]

## Ringkasan dalam 3 ayat
Model pokok (XGBoost) tidak boleh meramal nilai di luar julat yang dilihat semasa latihan, jadi ramalan "terhad" pada puncak apabila beban meningkat dari tahun ke tahun. Penyelesaiannya ialah meramal **perubahan** y(t+h) − y(t), kemudian tambah semula nilai semasa: ŷ = y(t) + Δ̂. Dalam FYP ini, model delta (M6) mengurangkan RMSE pada 10 min daripada 217 MW (model aras) kepada 82 MW, dan mengalahkan persistence serta ARIMA.

## Perkara penting
- **Sentiasa bandingkan dengan garis dasar naif:** persistence ŷ = y(t) dan seasonal naive ŷ = y(t+h−24h). Model aras XGBoost boleh kalah kepada persistence.
- **Ramalan langsung (direct):** satu model bagi setiap horizon. Ciri MW mesti hanya guna maklumat ≤ t; ciri kalendar dan cuaca pada masa sasaran.
- **Skor CV pada delta sama dengan RMSE pada aras,** kerana y(t) diketahui. Pemilihan model tidak berubah.
- **Kepentingan ciri berubah:** dengan sasaran delta, ciri kalendar (Hour, Is_Peak_Hour, Day_of_Week) mendominasi, bukan lag MW.
- **Semak ekstrapolasi:** kira berapa sasaran ujian melebihi maksimum latihan, dan bandingkan ralat pada baris itu.

## Sumber asal
- Kerja rerun FYP: `C:\UITM\FYP\rerun\RESULTS.md`
