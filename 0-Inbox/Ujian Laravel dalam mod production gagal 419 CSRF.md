---
jenis: penyelesaian
topik: Laravel, ujian perisian
dicipta: 2026-12-06
up: "[[Ujian Perisian]]"
---
# Ujian Laravel dalam mod production gagal 419 CSRF

## Masalah
Ujian feature yang menukar persekitaran kepada produksi (`$this->app['env'] = 'production'`, untuk menguji peraturan yang hanya berlaku dalam produksi) mendapat status **419** pada setiap POST. `assertSessionHasErrors()` gagal dengan "Session is missing expected key [errors]". `withoutMiddleware(ValidateCsrfToken::class)` tidak membantu.

## Punca
Middleware CSRF Laravel hanya melangkau semakan token bila `app()->runningUnitTests()`, iaitu bila persekitaran ialah `testing`. Menukar env kepada `production` mematikan pengecualian itu, jadi permintaan tanpa `_token` ditolak sebelum sampai ke controller.

## Penyelesaian
1. Lakukan satu GET dahulu (sesi dan token dijana).
2. Hantar token sesi bersama POST, seperti pelayar sebenar.
3. Lebih baik lagi, uji peraturan produksi pada permintaan GET sahaja jika boleh.

## Arahan yang berjaya
~~~text
$this->app['env'] = 'production';
$this->actingAs($admin)->get(route('delegasi.index'));          // jana token
$this->actingAs($admin)->post(route('delegasi.store'),
    $data + ['_token' => session()->token()])
    ->assertSessionHasErrors('penerima_id');
~~~

## Berkaitan
- Hab: [[Ujian Perisian]], [[Laravel]]
- Lihat juga: [[Laravel assertSessionHasErrors hilangkan ralat untuk permintaan seterusnya]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-12-06]]
