---
jenis: penyelesaian
topik: Laravel, PowerShell
dicipta: 2026-10-25
up: "[[Laravel]]"
---
# Laravel tinker --execute tiada output dalam PowerShell

## Masalah
Mahu jalankan beberapa baris PHP pada pangkalan data sebenar projek Laravel (semak satu rekod, kemudian soft delete) dari terminal Windows.
- Percubaan 1: `php artisan tinker --execute=...` gagal dengan `SQLSTATE[HY000] [2002] No connection could be made because the target machine actively refused it`.
- Percubaan 2 (selepas MySQL dihidupkan): arahan yang sama selesai **tanpa sebarang output**, walaupun kod ada `echo`.

## Punca
- Ralat 2002 bermakna pelayan MySQL (XAMPP) belum dihidupkan. Ia bukan masalah kod atau `.env`.
- Kod berbilang baris yang dihantar melalui here-string PowerShell ke `tinker --execute` tidak memaparkan output `echo` dengan boleh dipercayai, jadi hasilnya tidak kelihatan.

## Penyelesaian
1. Hidupkan MySQL dalam XAMPP Control Panel.
2. Jangan guna `tinker --execute` untuk kod berbilang baris. Tulis skrip PHP kecil (di luar folder projek) yang memuatkan Laravel sendiri, kemudian jalankan dengan `php skrip.php`.
3. Untuk tindakan yang dilog oleh observer (`Auth::id()`), log masuk dahulu dengan `Auth::loginUsingId(<id admin>)` supaya log audit merekod pelaku yang betul, bukan pengguna lalai.
4. Semak nama lajur dalam model/relationship sebelum menulis query (contohnya `created_by`, bukan nama yang diteka).

## Arahan yang berjaya
~~~text
<?php
$root = 'C:/path/ke/projek';
require $root.'/vendor/autoload.php';
$app = require $root.'/bootstrap/app.php';
$app->make(Illuminate\Contracts\Console\Kernel::class)->bootstrap();

Illuminate\Support\Facades\Auth::loginUsingId(1);
$u = App\Models\User::where('user_id', 11)->firstOrFail();
$u->delete();   // soft delete, observer rekod log_audit
echo App\Models\User::withTrashed()->find(11)->deleted_at, PHP_EOL;
~~~

~~~text
php C:\path\ke\scratchpad\skrip.php
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-25]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[php artisan tinker tergantung bila diberi fail skrip]], [[Mesej git commit rosak dalam PowerShell 5.1]]
