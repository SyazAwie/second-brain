---
jenis: penyelesaian
topik: Laravel, artisan, Windows, PowerShell
dicipta: 2026-11-18
up: "[[PowerShell dan Windows]]"
---
# Prompt tersembunyi artisan di Windows tidak boleh dipaip

## Masalah
Arahan artisan yang meminta kata laluan dengan `$this->secret()` tidak dapat diautomasikan di Windows. Input yang dipaip (`printf 'kata\nkata\n' | php artisan ...`) diabaikan: setiap prompt menerima jawapan kosong, dan arahan gagal ("Sila masukkan kata laluan baharu").

## Punca
Symfony `QuestionHelper::getHiddenResponse()` di Windows memanggil `hiddeninput.exe`, yang membaca terus daripada konsol, bukan daripada STDIN. Jadi paip tidak sampai kepada prompt tersembunyi. Di Linux, `stty` digunakan dan paip juga tidak sesuai. Ini tingkah laku yang betul untuk pentadbir yang menaip sendiri.

## Penyelesaian
1. Untuk ujian automatik (contohnya ujian pemasangan), jalankan arahan SEBENAR dari skrip PHP dan gantikan `Illuminate\Console\OutputStyle` dalam container dengan subkelas yang memulangkan jawapan tetap daripada `askQuestion()`.
2. Dalam PHPUnit, guna `$this->artisan(...)->expectsQuestion('Teks prompt', 'jawapan')`; ia juga berfungsi untuk `secret()`.

Perangkap lain (tangkapan skrin automatik dengan Chrome DevTools): `document.scrollingElement.scrollTop += n` tidak berkesan jika CSS `scroll-behavior: smooth`. Guna `window.scrollTo({top, behavior: 'instant'})`.

## Arahan yang berjaya
~~~php
class GayaUji extends Illuminate\Console\OutputStyle {
    public static array $jawapan = [];
    public function askQuestion(Symfony\Component\Console\Question\Question $q): mixed { return array_shift(self::$jawapan); }
}
GayaUji::$jawapan = ['KataLaluan2026', 'KataLaluan2026'];
$app->bind(Illuminate\Console\OutputStyle::class, fn ($app, $p) => new GayaUji($p['input'], $p['output']));
$kernel->call('nama:arahan', ['--pilihan' => 'nilai']);
~~~

## Berkaitan
- Hab: [[PowerShell dan Windows]]
- Lihat juga: [[Laravel]], [[PowerShell 5.1 membuang argumen rentetan kosong kepada program luar]]
- Nota harian: [[2026-11-18]]
