---
jenis: penyelesaian
topik: FPDF, PDF, PHP
dicipta: 2026-11-18
up: "[[Laravel]]"
---
# FPDF Cell tidak memotong teks yang melimpah

## Masalah
Dalam PDF yang dijana dengan FPDF (cop status pada borang siap), baris teks yang panjang melimpah keluar dari ruangnya dan menindih kod QR di sebelah kanan. Gelung "kecilkan fon sehingga muat" sudah wujud, tetapi berhenti pada saiz fon minimum walaupun teks masih tidak muat.

## Punca
`FPDF::Cell($w, $h, $teks)` hanya menetapkan lebar sel untuk penjajaran. Ia **tidak memotong** teks yang lebih panjang daripada `$w`, jadi teks dilukis melepasi sempadan sel. Baris baharu yang lebih panjang (nama peringkat penuh, nama pegawai dan jawatan) melebihi ruang walaupun pada fon terkecil.

## Penyelesaian
1. Selepas memilih saiz fon, semak lebar setiap baris dengan `GetStringWidth()`.
2. Jika masih melebihi lebar, pendekkan aksara demi aksara dan tambah "..." sehingga muat.
3. Simpan butiran penuh di dokumen lain (slip), kerana cop hanyalah ringkasan.
4. Uji fungsi itu terus (lebar hasil ≤ had, berakhir "...", teks pendek tidak berubah); pemeriksaan visual PDF dibuat dengan `pdftoppm` pada resolusi tinggi bagi kawasan cop.

## Arahan yang berjaya
~~~php
public static function muatkanTeks(\FPDF $pdf, string $teks, float $lebar): string
{
    if ($pdf->GetStringWidth($teks) <= $lebar) {
        return $teks;
    }
    while ($teks !== '' && $pdf->GetStringWidth($teks.'...') > $lebar) {
        $teks = substr($teks, 0, -1);   // teks sudah dalam cp1252 (satu bait setiap aksara)
    }
    return rtrim($teks).'...';
}
// pdftoppm -png -r 220 -f 1 -l 1 -x 1100 -y 0 -W 700 -H 280 borang.pdf cop   (zum kawasan cop)
~~~

## Berkaitan
- Hab: [[Laravel]]
- Lihat juga: [[Tera Air PDF Laravel dengan GD dan FPDF (Windows)]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-11-18]]
