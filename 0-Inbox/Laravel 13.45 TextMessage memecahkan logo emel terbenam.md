---
jenis: penyelesaian
topik: Laravel, emel, kemas kini pakej
dicipta: 2026-12-06
up: "[[Laravel]]"
---
# Laravel 13.45 TextMessage memecahkan logo emel terbenam

## Masalah
Selepas kemas kini keselamatan Laravel 13.32 ke 13.45, semua emel notifikasi gagal dihantar. Ujian emel menunjukkan:

~~~text
LogoEmel::src(): Argument #1 ($mesej) must be of type ?Illuminate\Mail\Message, Illuminate\Mail\TextMessage given
~~~

## Punca
Laravel 13.45 merender bahagian teks biasa (plain-text) emel dengan pembalut `Illuminate\Mail\TextMessage`, bukan `Message`. Fungsi yang menerima `$message` dalam templat dengan jenis `?Message` menolak objek baharu itu. `TextMessage::embed()` sengaja memulangkan `''` kerana bahagian teks tidak memaparkan gambar.

## Penyelesaian
1. Terima kedua-dua jenis: `Message|TextMessage|null`.
2. Benamkan logo (CID) hanya bila objek ialah `Message`; untuk `TextMessage` pulangkan URL biasa.
3. Ujian emel yang menghantar emel sebenar (mailer `array`) mengesan pepijat ini sebelum produksi; sentiasa jalankan suite penuh selepas kemas kini pakej.

## Arahan yang berjaya
~~~text
public static function src(Message|TextMessage|null $mesej): string
{
    if (! $mesej instanceof Message) {
        return asset(self::LALUAN);
    }
    // ... embed CID sekali sahaja (WeakMap)
}
~~~

## Pautan berkaitan
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Nota harian: [[2026-12-06]]
