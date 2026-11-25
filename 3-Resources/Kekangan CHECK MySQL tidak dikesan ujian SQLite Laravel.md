---
jenis: penyelesaian
topik: MySQL, SQLite, Laravel, ujian
dicipta: 2026-11-18
up: "[[Ujian Perisian]]"
---
# Kekangan CHECK MySQL tidak dikesan ujian SQLite Laravel

## Masalah
Ciri baharu lulus semua ujian PHPUnit (SQLite dalam memori), tetapi dalam MySQL/MariaDB sebenar ia memberi HTTP 500:
`SQLSTATE[23000]: Integrity constraint violation: 4025 CONSTRAINT chk_... failed`

Kod membenarkan nilai baharu bagi satu lajur (senarai peranan dalam pemalar model), tetapi kekangan `CHECK (lajur IN (...))` dalam DB masih senarai lama.

## Punca
- Skema DB diurus manual (skrip SQL), manakala ujian membina jadual sendiri dalam SQLite tanpa kekangan CHECK itu. Jadi ujian tidak pernah melihat kekangan sebenar.
- Skrip SQL fasa baharu menambah lajur/jadual tetapi terlupa mengemas kini kekangan CHECK sedia ada.

## Penyelesaian
1. Uji hujung ke hujung terhadap **klon** DB sebenar: `mysqldump` DB sebenar → DB baharu `*_e2e`, kemudian jalankan ujian PHPUnit yang menukar `database.connections.mysql.database` kepada klon dalam `setUp()` (tanpa RefreshDatabase).
2. Semak kekangan: `SELECT CONSTRAINT_SCHEMA, CHECK_CLAUSE FROM information_schema.CHECK_CONSTRAINTS WHERE CONSTRAINT_NAME='chk_...'`.
3. Skrip pembaikan: `DROP CONSTRAINT IF EXISTS` kemudian `ADD CONSTRAINT ... CHECK (... IN (senarai penuh))`. Uji pada klon dahulu, sandaran, baru jalankan pada DB sebenar.

Perangkap ujian PHPUnit berbilang permintaan dalam satu ujian (bukan pepijat sistem):
- Sesi ujian **kekal** antara permintaan: kunci sesi seperti "peranan aktif" yang ditetapkan untuk pengguna A terbawa ke pengguna B. Tetapkan kunci itu secara eksplisit setiap kali (`withSession([kunci => $nilai_atau_null])`).
- Objek `User` yang menyimpan cache (cth. peranan delegasi) perlu `->fresh()` sebelum `actingAs()`, kerana permintaan sebenar memuat semula pengguna.
- Respons muat turun PDF ialah `StreamedResponse`: guna `getStatusCode()` dan `streamedContent()`, bukan `status()`/`getContent()`.
- Jangan namakan kaedah pembantu `status()` dalam kelas ujian (kaedah `final` PHPUnit).
- Saluran Web Push (pakej webpush) memakai sambungan DB daripada `DB_CONNECTION` phpunit.xml (sqlite): matikan kunci VAPID dalam ujian klon.

## Arahan yang berjaya
~~~text
php vendor/bin/phpunit path/ke/E2eTest.php      (fail ujian boleh di luar folder tests/)
SELECT CHECK_CLAUSE FROM information_schema.CHECK_CONSTRAINTS WHERE CONSTRAINT_NAME='chk_...';
ALTER TABLE t DROP CONSTRAINT IF EXISTS chk_x;
ALTER TABLE t ADD CONSTRAINT chk_x CHECK (lajur IN ('A','B','C','D'));
~~~

## Berkaitan
- Hab: [[Ujian Perisian]]
- Lihat juga: [[Pangkalan Data MySQL dan MariaDB]], [[Laravel]], [[MySQL TIMESTAMP gagal untuk tarikh selepas 2038]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-11-18]]
