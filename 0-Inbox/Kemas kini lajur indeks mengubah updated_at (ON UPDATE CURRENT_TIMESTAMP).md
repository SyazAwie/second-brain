---
jenis: penyelesaian
topik: mysql, mariadb, laravel
dicipta: 2026-12-07
up: "[[DMS PKINK - Sistem Arkib Digital]]"
---
# Kemas kini lajur indeks mengubah updated_at (ON UPDATE CURRENT_TIMESTAMP)

## Masalah
Arahan backfill menulis satu lajur indeks carian (contohnya hash atau cap) dengan `DB::table('x')->update([...])`, iaitu tanpa Eloquent supaya `updated_at` tidak disentuh. Selepas dijalankan, semua rekod kelihatan "dikemas kini" pada masa backfill. Ujian PHPUnit lulus kerana ia guna SQLite.

## Punca
Dalam MySQL/MariaDB, lajur `updated_at` dicipta dengan `DEFAULT current_timestamp() ON UPDATE current_timestamp()`. Pelayan menukar `updated_at` setiap kali mana-mana lajur baris itu berubah, walaupun Laravel tidak menghantarnya. SQLite tiada `ON UPDATE`, jadi ujian tidak dapat mengesannya.

## Penyelesaian
1. Tulis semula `updated_at` dengan nilainya sendiri dalam UPDATE yang sama. ON UPDATE tidak berlaku bila lajur itu ditetapkan secara jelas.
2. Tambah ujian pada MariaDB sebenar (Docker): tetapkan `updated_at` lama, jalankan backfill, dan sahkan nilainya tidak berubah.
3. Jika sudah berlaku, pulihkan `updated_at` daripada sandaran (import ke DB sementara, kemudian UPDATE ... JOIN).

## Arahan yang berjaya
~~~text
$col = DB::getQueryGrammar()->wrap('updated_at');
DB::table('dokumen')->where('dokumen_id', $id)
    ->update(['cap_kandungan' => $cap, 'updated_at' => DB::raw($col)]);

-- semak skema
SHOW CREATE TABLE dokumen;   -- cari "ON UPDATE current_timestamp()"
~~~
