---
jenis: sumber
topik: pangkalan data, ERD
dicipta: 2026-11-02
up: "[[Laravel]]"
---
# DBML dan dbdiagram.io untuk ERD

## Ringkasan dalam 3 ayat
DBML (Database Markup Language) ialah format teks ringkas untuk menerangkan jadual, lajur dan hubungan. dbdiagram.io melukis ERD terus daripada DBML, termasuk garis crow's foot dan tanda PK/FK, dan boleh dieksport sebagai PNG/PDF. Kod DBML boleh dijana secara automatik daripada `INFORMATION_SCHEMA` supaya ERD sentiasa sepadan dengan DB sebenar.

## Perkara penting
- Sintaks asas: `Table nama { lajur jenis [pk, increment, not null, unique, default: ..., note: '...'] }`, `Ref: anak.lajur > induk.lajur [delete: cascade]`, `TableGroup Nama { jadual1 jadual2 }`.
- Jenis berjarak perlu dipetik: `"bigint(20) unsigned"`; ungkapan lalai guna backtick: ``default: `CURRENT_TIMESTAMP` ``.
- Indeks unik gabungan: `indexes { (a, b) [unique] }`.
- Sahkan sintaks secara tempatan dengan pakej npm `@dbml/core` (`new Parser().parse(teks, 'dbml')`), pengurai yang sama digunakan oleh dbdiagram.io.
- Tiada garis putus-putus: hubungan logik (tanpa FK) diletak sebagai `Note`.
- Digunakan dalam projek DMS PKINK untuk ERD 22 jadual / 35 FK.

## Sumber asal
- https://dbml.dbdiagram.io/docs
- https://dbdiagram.io
