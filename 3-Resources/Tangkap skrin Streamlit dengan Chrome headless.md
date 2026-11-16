---
jenis: penyelesaian
topik: Streamlit, Chrome headless, tangkapan skrin
dicipta: 2026-11-16
up: "[[Sains Data dan Ramalan Siri Masa]]"
---
# Tangkap skrin Streamlit dengan Chrome headless

Berkaitan: [[2026-11-16]], [[Streamlit AppTest]], [[Open-Meteo forecast API tarikh di luar julat]]

## Masalah
Perlu tangkap skrin papan pemuka Streamlit secara automatik (1600×900) tanpa memasang Playwright. Ada tiga masalah:
- `chrome --headless --screenshot --virtual-time-budget=...` menghasilkan imej kosong atau berlabel "RUNNING...".
- Laluan output relatif gagal: `Failed to write file ... The system cannot find the path specified`.
- Selepas mengubah `app.py`, pelayan Streamlit yang sedang berjalan masih memaparkan versi lama.

## Punca
- Virtual time dalam Chrome tidak menunggu websocket Streamlit; skrip Python di pelayan belum siap apabila tangkapan diambil.
- Chrome pada Windows perlukan laluan Windows mutlak untuk `--screenshot`.
- Pemerhati fail Streamlit tidak mengesan perubahan dalam persediaan ini, jadi skrip lama kekal dicache.

## Penyelesaian
1. Lancarkan Chrome dengan `--remote-debugging-port`. Kawal melalui DevTools Protocol menggunakan `websocket-client`, yang sudah dipasang bersama Selenium, jadi tiada pemasangan baharu.
2. Tunggu dalam masa sebenar sehingga tiada lencana RUNNING (`[data-testid="stStatusWidget"]`) dan tiada spinner (`[data-testid="stSpinner"]`) selama 3 saat berturut-turut. Kemudian panggil `Page.captureScreenshot`.
3. Gunakan parameter URL (`st.query_params`) untuk memilih mod atau tarikh, supaya tidak perlu klik.
4. Mulakan semula pelayan Streamlit selepas setiap perubahan pada `app.py` atau `.streamlit/config.toml`.
5. Untuk ujian tanpa pelayar, guna `streamlit.testing.v1.AppTest`: ia mengira exception dan membaca metrik atau amaran.

## Arahan yang berjaya
~~~text
chrome.exe --headless=new --remote-debugging-port=9333 --user-data-dir=<temp> about:blank
# Python: websocket.create_connection(ws_url, suppress_origin=True)
#   Emulation.setDeviceMetricsOverride {width:1600,height:900}
#   Page.navigate -> tunggu (tiada RUNNING & tiada stSpinner, 3 s) -> Page.captureScreenshot
# Untuk gambar paper, dalam .streamlit/config.toml:
#   [theme] base = "light"
#   [client] toolbarMode = "viewer"
~~~
