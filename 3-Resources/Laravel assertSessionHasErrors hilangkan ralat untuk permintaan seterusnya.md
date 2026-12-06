---
jenis: penyelesaian
topik: Laravel, ujian perisian
dicipta: 2026-10-25
up: "[[Ujian Perisian]]"
---
# Laravel assertSessionHasErrors hilangkan ralat untuk permintaan seterusnya

## Masalah
Ujian feature: POST borang yang gagal validasi, kemudian GET halaman borang dan semak mesej ralat dipaparkan. Mesej ralat tidak muncul dalam HTML, walaupun dalam pelayar sebenar ia dipaparkan dengan betul.

## Punca
`config/session.php` menggunakan `'serialization' => 'json'`. Bila `->assertSessionHasErrors(...)` dipanggil pada respons POST sebelum permintaan GET seterusnya dalam ujian yang sama, ralat dalam sesi tidak lagi sampai kepada permintaan GET itu. Ini artifak ujian, bukan pepijat aplikasi.

Cara mengenal pasti: buat ujian nyahpepijat sementara yang sama, tetapi tanpa `assertSessionHasErrors`. Ralat dipaparkan; tambah semula panggilan itu, dan ralat hilang.

## Penyelesaian
1. Dalam ujian yang perlu menyemak paparan ralat pada permintaan seterusnya, guna `->assertRedirect(...)` sahaja pada POST.
2. Semak ralat melalui HTML permintaan GET (`assertSee('...')`).
3. Tambah komen dalam ujian supaya orang lain tidak menambah semula `assertSessionHasErrors` di situ.

## Arahan yang berjaya
~~~text
$this->from(route('dokumen.create'))->post(route('dokumen.store'), $data)
    ->assertRedirect(route('dokumen.create'));
// Jangan assertSessionHasErrors() di sini (session.serialization=json)

$this->get(route('dokumen.create'))->assertSee('Baris 2, Kuantiti: nilai tidak sah.');
~~~

## Tambahan 2026-12-06
Berlaku juga tanpa `assertSessionHasErrors`: POST gagal validasi diikuti GET berasingan, `$errors` kosong dalam paparan. Penyelesaian paling mudah ialah mengikut redirect terus pada POST itu, seperti pelayar:
~~~text
$html = $this->followingRedirects()->post(route('...'), $dataSalah)->assertOk()->getContent();
$this->assertStringContainsString('Nama peringkat wajib diisi.', $html);
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-25]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[Ujian cuba semula Laravel tidak kesan fail yatim kerana hashName dicache]], [[PHPUnit 12 dataProvider docblock tidak berfungsi]]
