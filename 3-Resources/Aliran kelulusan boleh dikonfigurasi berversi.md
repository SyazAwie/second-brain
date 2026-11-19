---
jenis: sumber
topik: reka bentuk sistem, aliran kerja
dicipta: 2026-11-17
up: "[[Laravel]]"
---
# Aliran kelulusan boleh dikonfigurasi berversi

## Ringkasan dalam 3 ayat
Aliran kelulusan disimpan sebagai data per jenis borang (versi → peringkat), bukan dikodkan tetap, supaya pentadbir boleh mendaftar borang baharu tanpa mengubah kod. Setiap permohonan menyimpan versi aliran semasa ia dihantar, jadi perubahan aliran hanya terpakai kepada permohonan baharu. Satu servis pusat menjawab "siapa boleh bertindak pada peringkat ini", dan servis yang sama digunakan oleh giliran, notifikasi, papan pemuka, skop lihat dan tindakan.

## Perkara penting
- **Peringkat:** urutan, nama (boleh placeholder seperti `{jawatan_ketua}`), jenis (sokong/sahkan/terima/lulus/tindakan), senarai peranan, skop (bahagian pemohon / bahagian tetap), boleh tolak, catatan wajib, medan yang diisi pada peringkat itu, tempoh sasaran.
- **Peranan + bahagian, bukan nama orang:** pertukaran pegawai hanya perlu tukar peranan.
- **Status yang jelas:** Diluluskan (keputusan rasmi) berbeza daripada Selesai (semua kerja termasuk tindakan selepas lulus siap).
- **Peraturan biasa:** satu orang satu peringkat; langkau peringkat berturut bila pegawai sama ialah satu-satunya yang layak; sekat penghantaran jika mana-mana peringkat tiada pegawai.
- **Kitaran draf → aktif → diganti:** validasi sebelum aktif (setiap peringkat ada pegawai bagi setiap bahagian yang mungkin memohon) dan simulasi pegawai sebenar.
- **Kod pengesahan slip:** sertakan hash kandungan supaya slip tidak sah jika data diubah selepas kelulusan (versi formula kod untuk slip lama).

## Sumber asal
- Reka bentuk sendiri, Fasa 2 [[DMS PKINK - Sistem Arkib Digital]] (analisis 7 templat borang PKINK).

## Berkaitan
- Hab: [[Laravel]]
- Nota harian: [[2026-11-17]]
