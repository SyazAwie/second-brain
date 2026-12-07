---
jenis: penyelesaian
topik: CSS, UI, Laravel Blade
dicipta: 2026-12-06
up: "[[Laravel]]"
---
# Butang utama tidak kelihatan kerana warna CSS hanya ditakrif per halaman

## Masalah
Penguji melaporkan "perubahan aliran kelulusan tidak boleh disimpan". Butang simpan sebenarnya ada dan berfungsi, tetapi tidak kelihatan: teks putih di atas panel putih. Butang "Aktifkan" pada halaman seterusnya juga hilang dengan cara yang sama. Tiada ralat konsol; kelas butang (`btn text-white save-btn`) nampak betul dalam HTML.

## Punca
Layout utama hanya menetapkan saiz `.save-btn`. Warna latar (gradient) ditakrif semula dalam `<style>` setiap halaman. Dua halaman baharu (dibina kemudian) tidak menyalin blok gaya itu, jadi butang mewarisi `text-white` tanpa latar.

Cara mengesan: `getComputedStyle(butang).backgroundImage` = `none` dan `backgroundColor` = lutsinar, walaupun butang lain di halaman berbeza berwarna.

## Penyelesaian
1. Takrifkan warna asas kelas butang utama sekali dalam layout (halaman yang mahu gaya sendiri masih boleh mengatasinya).
2. Cari semua view yang menggunakan kelas itu tetapi tidak menakrifkannya (skrip di bawah), dan semak halaman yang tidak mewarisi gaya daripada komponen/induk.
3. Tambah ujian regresi: halaman berkenaan mesti mengandungi peraturan `.save-btn { ... background: ... }`.
4. Pengajaran: bila laporan pengguna berbunyi "tidak boleh simpan", semak dahulu sama ada butang itu benar-benar kelihatan (tangkapan skrin + gaya terkira), bukan hanya logik pelayan.

## Arahan yang berjaya
~~~text
# View yang guna save-btn tetapi tidak menakrifkan gayanya
for f in $(grep -rl "save-btn" resources/views); do
  grep -q "\.save-btn\s*{" "$f" || echo "$f"; done

// Dalam konsol pelayar
getComputedStyle(document.querySelector('.save-btn')).backgroundImage
~~~

## Berkaitan
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-12-06]]
