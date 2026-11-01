---
jenis: penyelesaian
topik: Laravel, Cloudflare, ujian perisian
dicipta: 2026-10-28
up: "[[Laravel]]"
---
# Laravel di belakang cloudflared: URL permintaan guna Host yang ditulis semula

## Masalah
Aplikasi Laravel di Herd dibuka melalui Cloudflare Quick Tunnel dengan `--http-host-header nama-laman.test`. Pautan yang dijana dengan `route()`/`url()` sudah betul (dipaksa dengan `URL::forceRootUrl()`), tetapi di telefon:
- selepas log masuk dari pautan emel, pengguna dihantar ke `http://nama-laman.test/...` (tidak boleh dibuka);
- pautan yang dibina daripada `request()->url()` / `fullUrl()` (paginasi, buang parameter `?kod=` dari alamat) juga menghala ke `nama-laman.test`.

Masalah sampingan: ujian automatik yang ditulis untuk pepijat ini **lulus walaupun pembaikan dibuang** (ujian mutasi gagal mengesan).

Berkait: [[Cloudflare Quick Tunnel untuk demo aplikasi dari komputer riba]], [[Ujian mutasi manual]].

## Punca
1. `URL::forceRootUrl()` hanya mengubah **URL yang dijana**. Objek `Request` masih membawa Host yang ditulis semula oleh cloudflared, dan `url.intended`, `request()->url()`, `fullUrlWithoutQuery()` serta `isSecure()` dibaca daripada `Request`.
2. Dalam ujian Laravel, `$this->get('/laluan')` membina URL permintaan melalui penjana URL aplikasi. Selepas permintaan pertama memanggil `forceRootUrl()`, permintaan ujian seterusnya **sudah** beralamat terowong, jadi ujian tidak meniru keadaan sebenar.

## Penyelesaian
1. Dalam middleware global (dijalankan awal), bila permintaan datang daripada cloudflared (header `CF-Connecting-IP` + `REMOTE_ADDR` loopback), pulihkan Host dan HTTPS alamat terowong pada permintaan itu sendiri.
2. Dalam ujian, guna **URL mutlak dengan Host yang dihantar oleh cloudflared** (`http://nama-laman.test/...`), bukan laluan relatif.
3. Ulang ujian mutasi: kini 2 ujian gagal tanpa pembaikan dan lulus dengan pembaikan.

## Arahan yang berjaya
~~~text
// Middleware (selepas mengenal pasti permintaan terowong)
$host = parse_url($urlTerowong, PHP_URL_HOST);
$request->headers->set('HOST', $host);
$request->server->add(['HTTP_HOST' => $host, 'SERVER_NAME' => $host, 'HTTPS' => 'on', 'SERVER_PORT' => 443, 'REQUEST_SCHEME' => 'https']);

// Ujian: tiru Host sebenar daripada cloudflared
$this->withHeader('CF-Connecting-IP', '203.0.113.9')
    ->get('http://nama-laman.test/dokumen?carian=a');
~~~

## Pautan berkaitan
- Nota harian: [[2026-10-28]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Berkait: [[PowerShell env kosong membuang pemboleh ubah dan withServerVariables kekal dalam ujian Laravel]], [[Herd nginx 504 selepas 60 saat untuk permintaan PHP yang lama]], [[Mod demo Laravel dengan fail penanda dan pangkalan data salinan]]
