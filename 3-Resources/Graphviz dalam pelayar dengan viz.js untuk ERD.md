---
jenis: sumber
topik: pangkalan data, ERD, Graphviz
dicipta: 2026-11-02
up: "[[Laravel]]"
---
# Graphviz dalam pelayar dengan viz.js untuk ERD

## Ringkasan dalam 3 ayat
viz.js (`@viz-js/viz`) ialah Graphviz yang dikompil ke WebAssembly, jadi bahasa DOT boleh dilukis terus dalam pelayar tanpa memasang Graphviz. Dengan label jadual HTML-like, setiap jadual ERD boleh memaparkan atribut beserta tanda PK/FK, dan garis hubungan disambung terus ke atribut tertentu melalui `PORT`. Digabungkan dengan skema yang dibaca daripada `INFORMATION_SCHEMA`, ERD sentiasa sepadan dengan pangkalan data sebenar.

## Perkara penting
- Muat: `<script src="https://cdn.jsdelivr.net/npm/@viz-js/viz@3.4.0/lib/viz-standalone.js">`, kemudian `Viz.instance().then(viz => el.appendChild(viz.renderSVGElement(dot)))`.
- Nod jadual: `shape=plaintext` + `label=<<TABLE>...<TD PORT="nama_lajur">nama_lajur</TD>...</TABLE>>`.
- Tepi FK: `"anak":"lajur_fk" -> "induk":"lajur_pk" [dir=both, arrowtail=crowodot, arrowhead=teetee]`. Anak panah pertama dalam nama ialah yang paling hampir dengan nod: `crowodot` = sifar atau banyak, `teetee` = tepat satu, `teeodot` = sifar atau satu.
- Hubungan logik (tiada FK dalam DB): `style=dashed`.
- Kumpulan modul: `subgraph cluster_N { label=...; style="rounded,filled"; }`.
- Susun atur: `rankdir=TB` lebih sesuai untuk halaman melintang kerana jadual (nod tinggi) disusun sebaris; `rankdir=LR` menghasilkan rajah tinggi dan sempit.
- Jadual yang dirujuk oleh terlalu banyak jadual lain (contohnya `users`): gabungkan rujukan luar dalam satu kotak ringkasan supaya rajah modul tidak terlalu lebar.

## Sumber asal
- https://github.com/mdaines/viz-js
- https://graphviz.org/doc/info/shapes.html#html
- https://graphviz.org/doc/info/arrows.html

Berkaitan: [[DBML dan dbdiagram.io untuk ERD]], [[Jana fail draw.io ERD daripada skema MySQL]], [[Chrome headless print-to-pdf untuk dokumen bercetak]]
