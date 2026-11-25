---
jenis: sumber
topik: rajah, ERD, carta alir, dokumentasi sistem
dicipta: 2026-11-09
up: "[[Laman Utama]]"
---
# Rajah dan ERD

## Ringkasan dalam 3 ayat
Nota ini ialah indeks kepada teknik menghasilkan rajah dokumentasi sistem: ERD dan carta alir. Pengajaran utama: jana ERD terus daripada `INFORMATION_SCHEMA` supaya rajah sentiasa sepadan dengan pangkalan data sebenar, bukan dilukis dengan tangan. Format yang dipilih bergantung pada kegunaan: sunting semula (draw.io), kongsi pantas (dbdiagram.io), atau cetak ke PDF (Graphviz/Mermaid dalam pelayar).

## Perkara penting
- **ERD daripada skema MySQL**
  - [[DBML dan dbdiagram.io untuk ERD]]: format teks ringkas, eksport PNG/PDF.
  - [[Jana fail draw.io ERD daripada skema MySQL]]: XML mxGraph lengkap dengan garis crow's foot, kekal boleh disunting.
  - [[Graphviz dalam pelayar dengan viz.js untuk ERD]]: DOT dalam pelayar, atribut dengan tanda PK/FK.
- **Carta alir**
  - [[Mermaid dalam tag pre kehilangan baris baharu br]]
- **Cetak ke PDF**
  - [[Chrome headless print-to-pdf untuk dokumen bercetak]]
  - Lihat juga: [[Tangkap skrin Streamlit dengan Chrome headless]] (tangkapan skrin PNG melalui DevTools Protocol)
- Projek yang menggunakan teknik ini: [[DMS PKINK - Sistem Arkib Digital]] (PDF ERD 27 jadual dan Carta Alir Sistem, [[2026-11-02]])
- Lihat juga: [[Laravel]], [[CSS dan UI Web]], [[Pangkalan Data MySQL dan MariaDB]]

## Sumber asal
- https://dbml.dbdiagram.io/docs
- https://www.drawio.com/doc
- https://graphviz.org/doc/info/lang.html
- https://mermaid.js.org
