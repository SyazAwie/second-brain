---
jenis: sumber
topik: draw.io, ERD
dicipta: 2026-11-02
up: "[[Laravel]]"
---
# Jana fail draw.io ERD daripada skema MySQL

## Ringkasan dalam 3 ayat
Import SQL dalam draw.io (Arrange → Insert → Advanced → SQL) hanya mencipta kotak jadual, tanpa garis hubungan. Fail `.drawio` ialah XML mxGraph biasa, jadi ERD lengkap (jadual, PK/FK, garis crow's foot) boleh dijana dengan skrip daripada `INFORMATION_SCHEMA`. Fail itu dibuka terus dalam draw.io dan kekal boleh disunting.

## Perkara penting
- Struktur: `<mxfile><diagram><mxGraphModel><root><mxCell id="0"/><mxCell id="1" parent="0"/> ... </root></mxGraphModel></diagram></mxfile>`.
- Jadual = sel `swimlane;childLayout=stackLayout;...`; setiap lajur = sel anak `text;...;portConstraint=eastwest;` dengan `parent` = id jadual.
- Garis FK = sel `edge="1"` dengan `source` = sel lajur FK dan `target` = sel lajur PK, gaya `edgeStyle=entityRelationEdgeStyle;startArrow=ERzeroToMany;endArrow=ERmandOne` (`ERzeroToOne` bagi FK boleh NULL); `dashed=1` bagi hubungan logik.
- Pengimport SQL draw.io mudah gagal dengan backtick, `ENGINE`, `GENERATED`, `ON DELETE`: guna DDL ringkas jika memilih cara itu.
- Pratonton tanpa memuat naik: `https://app.diagrams.net/#R<base64(deflateRaw(encodeURIComponent(xml)))>` (data dalam cincangan URL, diproses dalam pelayar).
- Digunakan dalam projek DMS PKINK (22 jadual, 35 FK + 4 hubungan logik).

## Sumber asal
- https://www.drawio.com/doc/faq/ (format fail & Insert SQL)
- https://jgraph.github.io/mxgraph/
