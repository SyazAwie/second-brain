---
jenis: sumber
topik: sains data, ramalan siri masa, Python
dicipta: 2026-11-16
up: "[[Laman Utama]]"
---
# Sains Data dan Ramalan Siri Masa

## Ringkasan dalam 3 ayat
Nota ini ialah indeks kepada teknik dan perangkap dalam kerja sains data dengan Python, terutama ramalan siri masa (pandas, statsmodels, XGBoost, Streamlit). Kebanyakan nota datang daripada audit dan rerun projek [[FYP - Ramalan Beban Elektrik (FMLDS 2026)]]. Pengajaran utama: sahkan data mentah dahulu (tarikh, baris sebenar) dan sentiasa bandingkan model dengan garis dasar naif.

## Perkara penting
- **Data dan pandas**
  - [[Pandas tarikh DMY tertukar dengan format mixed]]: `format='mixed'` menukar hari/bulan tanpa ralat.
  - [[asfreq ffill mencipta baris palsu dalam siri masa]]: guna grid dengan NaN, jangan forward-fill sasaran.
  - [[Pakej holidays untuk cuti umum Malaysia]]: ciri cuti umum untuk model.
- **Model dan penilaian**
  - [[Sasaran perubahan (delta) untuk XGBoost siri masa]]: model pokok tidak boleh mengekstrapolasi; ramal perubahan.
  - [[Ramalan ARIMA h-langkah bentuk tertutup]]: ramalan semua asal daripada satu laluan `filter()`.
  - [[Ujian Diebold-Mariano]]: uji beza ketepatan dua model secara statistik.
- **Streamlit dan papan pemuka**
  - [[Streamlit AppTest]]: ujian papan pemuka tanpa pelayar.
  - [[Tangkap skrin Streamlit dengan Chrome headless]]: tangkapan skrin automatik melalui DevTools Protocol.
- **API luaran**
  - [[Open-Meteo forecast API tarikh di luar julat]]: guna Historical Forecast API untuk tarikh lama.
- Lihat juga: [[Ujian Perisian]], [[Chrome headless print-to-pdf untuk dokumen bercetak]]

## Sumber asal
- https://pandas.pydata.org/docs/
- https://www.statsmodels.org/stable/
- https://docs.streamlit.io
