---
jenis: penyelesaian
topik: PHPUnit, ujian perisian
dicipta: 2026-10-25
up: "[[Ujian Perisian]]"
---
# PHPUnit 12 dataProvider docblock tidak berfungsi

## Masalah
Ujian yang guna `/** @dataProvider namaPembekal */` gagal dengan:
`Too few arguments to function ...::test_x(), 0 passed ... and exactly 1 expected`

## Punca
PHPUnit 12 (digunakan oleh Laravel 13) membuang sokongan anotasi docblock. Penanda `@dataProvider` diabaikan, jadi ujian dipanggil tanpa argumen.

## Penyelesaian
1. Tukar anotasi kepada attribute PHP `#[DataProvider('namaPembekal')]`.
2. Pastikan `use PHPUnit\Framework\Attributes\DataProvider;` benar-benar ditambah di atas fail. Jika import ini tertinggal, ralat yang sama berlaku kerana attribute tidak dikenali.
3. Kaedah pembekal mesti `public static`.

## Arahan yang berjaya
~~~text
use PHPUnit\Framework\Attributes\DataProvider;

public static function perananDisekat(): array
{
    return ['STAFF' => ['STAFF'], 'PENGURUS' => ['PENGURUS']];
}

#[DataProvider('perananDisekat')]
public function test_peranan_disekat(string $peranan): void { ... }
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-25]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Laravel assertSessionHasErrors hilangkan ralat untuk permintaan seterusnya]], [[Ujian cuba semula Laravel tidak kesan fail yatim kerana hashName dicache]]
