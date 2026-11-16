---
jenis: penyelesaian
topik: API cuaca, Python
dicipta: 2026-11-16
up: "[[Sains Data dan Ramalan Siri Masa]]"
---
# Open-Meteo forecast API tarikh di luar julat

Berkaitan: [[2026-11-16]], [[Tangkap skrin Streamlit dengan Chrome headless]]

## Masalah
Ramalan cuaca diperlukan untuk tarikh lebih tiga bulan lalu (data berakhir 2026-08-09). Endpoint `api.open-meteo.com/v1/forecast` memulangkan:
`HTTP 400 {"reason":"Parameter 'start_date' is out of allowed range from 2026-08-15 to 2026-12-01"}`
Pada mulanya `curl` dengan `-m 15` juga memulangkan HTTP 000 kerana respons lambat (~9 s).

## Punca
- API ramalan langsung hanya menerima tarikh dari kira-kira 92 hari lalu hingga +16 hari.
- Rangkaian ke Open-Meteo lambat, jadi tamat masa 15 s terlalu pendek.

## Penyelesaian
1. Untuk tarikh lama, guna **Historical Forecast API** (`historical-forecast-api.open-meteo.com/v1/forecast`). Ia arkib ramalan model (bukan cerapan), dengan parameter yang sama.
2. Pilih endpoint ikut tarikh sasaran; endpoint boleh ditukar melalui pemboleh ubah persekitaran untuk ujian.
3. Guna `timeout` 20–25 s. Jangan cache kegagalan (dalam `st.cache_data`, raise exception supaya kegagalan tidak dicache).
4. Untuk menguji laluan gagal, halakan URL ke `http://127.0.0.1:9/...` (port tertutup).

Catatan: arkib ramalan dicantum daripada larian model terkini, jadi mungkin lebih tepat daripada ramalan 24 j sebenar.

## Arahan yang berjaya
~~~text
GET https://historical-forecast-api.open-meteo.com/v1/forecast
    ?latitude=3.139&longitude=101.6869&start_date=2026-08-09&end_date=2026-08-10
    &hourly=temperature_2m,relative_humidity_2m,apparent_temperature,cloud_cover
    &timezone=Asia/Singapore
~~~
