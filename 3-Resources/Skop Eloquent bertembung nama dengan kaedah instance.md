---
jenis: penyelesaian
topik: Laravel, Eloquent
dicipta: 2026-11-17
up: "[[Laravel]]"
---
# Skop Eloquent bertembung nama dengan kaedah instance

## Masalah
Senarai dan eksport CSV memberi ralat 500:

`Non-static method App\Models\Dokumen::bolehDilihatOleh() cannot be called statically`

## Punca
Model mempunyai skop `scopeBolehDilihatOleh()` DAN kaedah instance biasa `bolehDilihatOleh(User $u): bool` dengan nama yang sama. Panggilan statik `Dokumen::bolehDilihatOleh($user)` sepatutnya diteruskan oleh `__callStatic` kepada skop, tetapi PHP menemui kaedah sebenar dahulu, jadi magic skop tidak berlaku.

Ujian yang hanya memanggil kaedah instance (melalui policy) lulus, jadi masalah ini hanya kelihatan pada laluan yang memanggil skop secara statik.

## Penyelesaian
1. Namakan semula kaedah instance (contohnya `dapatDilihatOleh()`). Kekalkan skop dengan nama asal.
2. Peraturan: jangan beri kaedah biasa nama yang sama dengan skop tanpa awalan `scope`.

## Arahan yang berjaya
~~~text
Dokumen::bolehDilihatOleh($user)->count();   // skop
$dokumen->dapatDilihatOleh($user);            // kaedah instance
~~~

## Berkaitan
- Hab: [[Laravel]]
- Nota harian: [[2026-11-17]]
