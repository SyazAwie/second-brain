---
jenis: penyelesaian
topik: Laravel, keselamatan, rangkaian
dicipta: 2026-12-06
up: "[[Keselamatan Web]]"
---
# Sekatan IP mengunci seluruh pejabat di sebalik NAT

## Masalah
Semasa staf menguji sistem dari Wi-Fi pejabat, semua orang tiba-tiba mendapat halaman "Akses Disekat". Sejarah log masuk menunjukkan semua akaun datang dari satu IP awam yang sama.

## Punca
Router pejabat (NAT) menukar IP dalaman setiap peranti kepada satu IP awam. Aplikasi menganggap satu IP sebagai satu orang, jadi:
- beberapa salah taip kata laluan oleh staf berbeza mencapai ambang sekatan automatik IP, dan seluruh pejabat disekat;
- had kadar yang dikira ikut IP sahaja (log masuk gagal, lupa kata laluan, pendaftaran) dikongsi oleh semua staf.

Tiada aplikasi web boleh membezakan peranti di sebalik NAT melalui IP. Header `CF-Connecting-IP` pun memberi IP awam yang sama kepada semua.

## Penyelesaian
1. Tampalan segera: kesan "IP dikongsi" tanpa tetapan, iaitu IP dari mana >= 3 akaun berbeza pernah berjaya log masuk dalam 30 hari. IP itu tidak disekat automatik, dan had IP-nya dinaikkan 10 kali.
2. Penyelesaian sebenar: perlindungan berlapis seperti sistem besar. Lihat [[Smart lockout - had log masuk ikut akaun dan kuki peranti]].
3. Sekatan automatik hanya menutup borang awam (log masuk, lupa kata laluan, pendaftaran) bagi peranti tidak dikenali, supaya sesi yang sudah log masuk tidak terputus. Sekatan manual pentadbir kekal menutup seluruh sistem.
4. Had pendaftaran awam ditukar menjadi penghadang banjir sahaja (cth. 60 sejam bagi setiap IP) ditambah had keseluruhan permohonan menunggu. Had 5 setiap 10 minit akan menyekat hari pelancaran.

## Arahan yang berjaya
~~~text
# Sahkan IP dikongsi: kira akaun berbeza yang berjaya log masuk dari setiap IP
SELECT alamat_ip, COUNT(DISTINCT user_id) akaun, SUM(berjaya=0) gagal
FROM log_masuk WHERE created_at >= NOW() - INTERVAL 2 DAY
GROUP BY alamat_ip ORDER BY akaun DESC;
~~~

## Berkaitan
- Hab: [[Keselamatan Web]], [[Laravel]]
- Projek: [[DMS PKINK - Sistem Arkib Digital]]
- Lihat juga: [[Laravel TrustProxies dan IP pelanggan sebenar di belakang Cloudflare]]
- Nota harian: [[2026-12-06]]
