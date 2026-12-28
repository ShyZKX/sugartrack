# Revisi v3

Versi ini dibuat dari masukan dosen, Desember 2026. Versi sebelumnya masih bisa dibuka di [versions/v2](../versions/v2/index.html).

## 1. Target pria dan wanita dibedakan

Di v2 semua orang mulai dari target yang sama, 50 g. Sekarang pengguna bisa memilih jenis kelamin di Beranda atau di Profil, lalu target awalnya terisi sendiri.

| Pilihan | Target awal | Acuan |
|---|---|---|
| Pria | 36 g per hari | American Heart Association |
| Wanita | 25 g per hari | American Heart Association |
| Tidak diisi | 50 g per hari | Kemenkes, batas maksimal untuk semua orang |

Target ini dipakai di ring Beranda, grafik mingguan, Riwayat, dan peringatan 80%. Jadi 20 g yang tadinya terbaca 40% bisa jadi 80% untuk wanita.

Pengguna tetap bisa mengubah angkanya sendiri. Rentangnya jadi 20 sampai 50 g, sebelumnya 40 sampai 60 g. Batas atasnya diturunkan supaya target pribadi tidak lewat dari anjuran Kemenkes.

Label status juga ganti, dari "Mendekati batas" dan "Melewati batas" jadi "Mendekati target" dan "Melewati target". Orang yang targetnya 25 g bisa lewat target tanpa lewat batas 50 g, jadi dua istilah itu perlu dipisah.

Survei kami tidak menanyakan jenis kelamin, jadi pembedaan ini belum punya bukti dari responden sendiri.

## 2. Input suara

Tombol mikrofon ada di Beranda (bagian Catat cepat) dan di kolom pencarian.

1. Ketuk mikrofon.
2. Sebut minuman dan ukurannya, contohnya "catat matcha latte 250 ml".
3. Cek nama, ukuran, dan gramnya, lalu simpan.

Kalau ukuran tidak disebut, aplikasi memakai porsi standar dan memberi tahu pengguna. Kalau minumannya tidak dikenali, suaranya tidak terdengar, atau mikrofon ditolak, pesannya berbeda-beda dan selalu ada pilihan untuk mengetik.

Pengenalan suaranya memakai Web Speech API dari browser. Di survei, 1 dari 7 responden memilih perintah suara, jadi fitur ini melengkapi pencarian dan pindai label.

## 3. Video call dihapus

Teks yang menyebut video call di SugarCircle dihapus. Interaksinya tetap lewat reaksi sekali ketuk dan voice note singkat.

## Versi Figma

[File Figma](https://www.figma.com/design/Nr14CS6Bj1vQIFIFlun5rZ) punya tiga alur: umum (50 g), wanita (25 g), dan pria (36 g). Suaranya simulasi, dan minuman yang bisa dicatat di alur baru cuma matcha latte 250 ml. Input manual, Fakta & berita, dan Bandingkan sampai 3 minuman cuma ada di versi HTML.

## Yang belum dites

- Suara asli di berbagai HP dan logat. Yang sudah dicek baru contoh kalimat dan kondisi mikrofon ditolak.
- Uji ulang ke responden.
