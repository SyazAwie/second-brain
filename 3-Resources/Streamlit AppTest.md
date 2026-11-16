---
jenis: sumber
topik: Streamlit, pengujian
dicipta: 2026-11-16
up: "[[Sains Data dan Ramalan Siri Masa]]"
---
# Streamlit AppTest

Berkaitan: [[2026-11-16]], [[Tangkap skrin Streamlit dengan Chrome headless]]

## Ringkasan dalam 3 ayat
`streamlit.testing.v1.AppTest` menjalankan skrip Streamlit dalam proses Python yang sama, tanpa pelayar dan tanpa pelayan. Widget boleh diubah (radio, date_input, time_input), kemudian elemen yang dipaparkan (metrik, amaran, ralat, exception) dibaca semula. Ia sesuai untuk ujian automatik setiap mod papan pemuka, termasuk laluan gagal API.

## Perkara penting
- Contoh: `at = AppTest.from_file("app.py", default_timeout=240); at.run()`
- Ubah widget: `at.sidebar.radio[0].set_value("..."); at.run()`. Tarikh: `at.sidebar.date_input[0].set_value(date)`.
- Baca hasil: `at.exception`, `at.main.warning`, `at.metric` (label, value), `at.subheader`, `at.caption`.
- Amaran "missing ScriptRunContext" boleh diabaikan dalam mod ini.
- Pada konsol Windows, set `PYTHONIOENCODING=utf-8` kerana emoji menyebabkan `UnicodeEncodeError`.
- `st.query_params` membolehkan pautan terus (`?mode=historical&start=...`) untuk tangkapan skrin tanpa klik.

## Sumber asal
- Dokumentasi Streamlit: App testing (`streamlit.testing.v1`)
- Kod: `C:\UITM\FYP\dashboard_v2\app_modes_test.py`
