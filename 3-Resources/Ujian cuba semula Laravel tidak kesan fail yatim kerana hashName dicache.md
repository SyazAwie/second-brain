---
jenis: penyelesaian
topik: Laravel, ujian perisian
dicipta: 2026-10-25
up: "[[Ujian Perisian]]"
---
# Ujian cuba semula Laravel tidak kesan fail yatim kerana hashName dicache

## Masalah
Ujian feature untuk "cuba semula bila ralat 1062 (Duplicate entry)" sepatutnya membuktikan fail percubaan pertama dipadam. Tetapi ujian itu **lulus pada kod lama** yang memang meninggalkan fail yatim, jadi ia tidak menguji apa-apa.

## Punca
- `UploadedFile::hashName()` menjana nama rawak sekali sahaja dan menyimpannya dalam objek. Panggilan `store()` kedua pada fail yang sama menulis ke **laluan yang sama** dan menindih fail lama.
- Ralat 1062 yang disimulasi (dilontar dari event model) tidak mengubah apa-apa dalam DB, jadi percubaan kedua menjana No. Rujukan dan folder yang sama.
- Dalam dunia sebenar, 1062 bermakna rekod lain sudah mengambil nombor itu. Percubaan kedua menulis ke folder lain, dan fail pertama tertinggal.

## Penyelesaian
1. Simulasi 1062 dengan `PDOException` yang `errorInfo[1] = 1062`, dibalut dalam `QueryException`, dilontar dari `Model::creating()` pada kali pertama.
2. Dengar event `TransactionRolledBack`. Selepas rollback pertama, masukkan rekod "pesaing" yang mengambil nombor itu, supaya percubaan kedua dapat nombor dan folder baharu, sama seperti keadaan sebenar.
3. Sahkan dengan ujian mutasi: buang baris pembersihan, dan pastikan ujian kini gagal.

## Arahan yang berjaya
~~~text
$pdo = new \PDOException('Duplicate entry');
$pdo->errorInfo = ['23000', 1062, 'Duplicate entry'];
throw new QueryException('mysql', 'insert ...', [], $pdo);

Event::listen(TransactionRolledBack::class, function () use (&$sekali) {
    if (! $sekali) { $sekali = true; Dokumen::create(['no_rujukan' => 'INV/2025/0001', ...]); }
});
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-25]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Ujian mutasi manual]], [[Laravel assertSessionHasErrors hilangkan ralat untuk permintaan seterusnya]], [[PHPUnit 12 dataProvider docblock tidak berfungsi]], [[MySQL TIMESTAMP gagal untuk tarikh selepas 2038]]
