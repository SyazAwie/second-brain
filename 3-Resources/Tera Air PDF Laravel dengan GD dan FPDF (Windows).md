---
jenis: penyelesaian
topik: Laravel, PHP GD, PDF
dicipta: 2026-10-28
up: "[[Laravel]]"
---
# Tera Air PDF Laravel dengan GD dan FPDF (Windows)

## Masalah
1. `composer require "setasign/fpdf:^1.8"` dari PowerShell menulis `"setasign/fpdf": "1.8"` dalam composer.json, dan autoload tidak mengandungi kelas `FPDF` (`Class "FPDF" not found`).
2. Teks tera air yang dilukis dengan fon bitmap GD (dibesarkan + diputar) meninggalkan kotak kelabu samar di belakang teks.
3. FPDI percuma tidak boleh membuka PDF hasil pengimbas (PDF 1.5+ dengan xref stream termampat).

## Punca
1. `composer` di Windows ialah `composer.bat`; cmd menganggap `^` sebagai aksara escape dan membuangnya, walaupun dalam petikan.
2. `imagescale()` dan `imagerotate()` guna interpolasi bilinear secara lalai. Piksel latar lut sinar (alpha 127) bercampur dan menjadi hampir lut sinar (alpha ~126), jadi kelihatan kelabu 1%. Kanvas sementara juga perlu `imagealphablending(false)` sebelum diisi warna lut sinar.
3. Had versi percuma FPDI.

## Penyelesaian
1. Guna julat `~1.8` (sama maksud dengan `^1.8` untuk versi major.minor), kemudian semak `vendor/composer/autoload_classmap.php`.
2. `imagealphablending($kecil, false)` sebelum `imagefill`, `imagescale(..., IMG_NEAREST_NEIGHBOUR)`, dan `imagesetinterpolation($img, IMG_NEAREST_NEIGHBOUR)` sebelum `imagerotate`. Semak dengan `imagecolorat` bahawa latar kekal `ffffff`.
3. Rasterkan PDF dengan `pdftoppm -png -r 150`, lukis tera air dengan GD (`imagettftext` + `imagecolorallocatealpha`), simpan setiap muka sebagai JPEG, kemudian susun semula dengan FPDF (`AddPage($orientasi, [$lebarMm, $tinggiMm])` + `Image()`). Fail asal tidak diubah.

## Arahan yang berjaya
~~~text
composer require "setasign/fpdf:~1.8"
pdftoppm -png -r 150 -l 60 input.pdf folder/m
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-28]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Favicon dan ikon PWA daripada satu logo dengan PHP GD]], [[Pemeriksaan fail muat naik (antivirus, bom fail, CSP sandbox)]]
