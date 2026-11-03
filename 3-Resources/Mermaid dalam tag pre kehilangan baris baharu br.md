---
jenis: penyelesaian
topik: Mermaid, HTML
dicipta: 2026-11-02
up: "[[CSS dan UI Web]]"
---
# Mermaid dalam tag pre kehilangan baris baharu br

## Masalah
Carta alir Mermaid yang ditulis dalam `<pre class="mermaid">` dengan label berbilang baris (`<br/>`) terlalu lebar dan teksnya sangat kecil apabila dicetak ke PDF. Semua perkataan dalam label tercantum menjadi satu baris panjang, contohnya "Halaman log masuk:Daftar Akaun Baharu".

## Punca
Pelayar menghurai `<br/>` di dalam `<pre>` sebagai elemen HTML sebenar, bukan teks. Skrip yang membaca `pre.textContent` (contohnya untuk menambah `classDef` sebelum `mermaid.run()`) membuang elemen itu, jadi Mermaid tidak lagi melihat pemisah baris.

## Penyelesaian
1. Sebelum membaca `textContent`, tukar setiap elemen `<br>` dalam `<pre>` kembali kepada teks literal `<br/>`.
2. Selepas itu, label dibalut dengan betul dan carta menjadi jauh lebih padat.
3. Untuk carta panjang dalam PDF, pecahkan aliran kepada peringkat (subgraph `direction LR`) yang disusun atas-bawah (`flowchart TB`), dan gunakan halaman landskap.

## Arahan yang berjaya
~~~text
document.querySelectorAll('pre.mermaid').forEach(p => {
  p.querySelectorAll('br').forEach(b => b.replaceWith(document.createTextNode('<br/>')));
  p.textContent = p.textContent + '\n' + classDefTambahan;
});
mermaid.run();
~~~
Had Mermaid: arah `direction` dalam subgraph diabaikan jika nod di dalamnya disambung ke nod di luar subgraph; sambung subgraph-ke-subgraph sahaja.

Berkaitan: [[Chrome headless print-to-pdf untuk dokumen bercetak]]
