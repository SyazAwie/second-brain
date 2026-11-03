---
jenis: penyelesaian
topik: PHPUnit, FPDF
dicipta: 2026-11-02
up: "[[Ujian Perisian]]"
---
# Ujian PDF FPDF gagal rawak kerana regex stream

## Masalah
Ujian PHPUnit yang menyemak teks dalam PDF janaan FPDF tiba-tiba gagal ("LAMPIRAN" tidak dijumpai) selepas susun atur muka surat berubah sedikit, walaupun PDF itu sebenarnya mengandungi teks tersebut (muka surat kedua wujud).

## Punca
Pembantu ujian mengekstrak aliran dengan regex `stream\r?\n(.*?)\r?\nendstream` lalu `gzuncompress`. Data termampat zlib ialah bait rawak; jika bait terakhirnya kebetulan `\r`, regex membuangnya sebagai sebahagian daripada `\r?\n`, jadi nyahmampat gagal senyap dan teks muka surat itu hilang. Kegagalan bergantung pada kandungan, jadi nampak rawak.

## Penyelesaian
1. Baca panjang tepat daripada kamus aliran (`/Length N`).
2. Ambil `N` bait selepas `stream\n` dengan `substr`, bukan regex hingga `endstream`.
3. Baru `gzuncompress`.

## Arahan yang berjaya
~~~text
preg_match_all('#/Length (\d+)[^>]*>>\s*stream\n#', $pdf, $m, PREG_OFFSET_CAPTURE);
foreach ($m[0] as $i => [$kepala, $kedudukan]) {
    $data = substr($pdf, $kedudukan + strlen($kepala), (int) $m[1][$i][0]);
    $aliran[] = @gzuncompress($data) ?: $data;
}
~~~

Berkaitan: tanda ✓ fon ZapfDingbats tidak kelihatan dalam Poppler (tiada fon paparan) → lukis ✓ sebagai garisan vektor (`Line`) supaya kelihatan dalam semua pemapar.
