# Analisis Survei SugarTrack

Dikerjakan buat materi Sesi 9 (Data Analysis, Interpretation and Presentation). Survei disebar lewat Google Form ke mahasiswa BINUS, dengan teknik convenience sampling.

Angka di bawah memakai snapshot data per 22 November 2026. Form-nya masih terbuka setelah tanggal itu, jadi jumlah respon di sheet aslinya sekarang sudah lebih banyak. Versi CSV dari tabel-tabel ini ada di [data/](../data/).

## Data cleansing

Ada 10 respon yang masuk. Tiga di antaranya menjawab "Tidak" di pertanyaan syarat (mahasiswa aktif BINUS, usia 18 tahun ke atas), jadi kami keluarkan. Sisanya 7 respon, semuanya usia 20-21 tahun, dan 6 orang kuliah di kampus Kemanggisan.

Tujuh itu kecil. Karena itu semua hasil kami tulis sebagai "x dari 7". Kalau ditulis "86%", kesannya seperti hasil survei besar, padahal itu cuma 6 orang.

## Angka-angka

Kebiasaan minum:

| | Jumlah |
|---|---|
| Minum minuman manis 1-3 kali per minggu | 6 dari 7 |
| Minum 4-7 kali per minggu | 1 dari 7 |
| Paling sering: kopi susu, boba, matcha | masing-masing 3 dari 7 |
| Teh kemasan, minuman sachet, jus, isotonik | masing-masing 2 dari 7 |
| Beli di minimarket / kafe / pesan antar | 3 / 2 / 2 dari 7 |

Soal gula dan aplikasi:

| | Jumlah |
|---|---|
| Belum tahu batas gula harian yang dianjurkan | 4 dari 7 |
| Belum pernah pakai aplikasi pencatat makanan atau minuman | 6 dari 7 |
| Mau meluangkan maksimal 30 detik buat nyatet 1 minuman | 6 dari 7 |
| Lebih gampang paham gram daripada persen | 5 dari 7 |

Satu-satunya responden yang pernah pakai aplikasi pencatat berhenti karena prosesnya ribet dan dia sering lupa nyatet. Ini sejalan dengan keputusan kami bikin alur catat cukup 3 langkah.

Cara mencatat yang diinginkan (boleh pilih lebih dari satu): pindai label 5, ketik manual 3, pilih dari menu kafe 2, suara 1.

Fitur yang paling diinginkan (maksimal 2 pilihan): peringatan saat mendekati batas 6, dashboard harian 5, riwayat 2, bandingkan 1.

Skala 1-5:

| | Mean | Median |
|---|---|---|
| Seberapa sering baca label gizi | 3,43 | 4 |
| Grafik 7 hari membantu | 4,57 | 5 |
| Minat ikut tantangan bareng teman | 4,43 | |

## Usability testing prototipe v1

Responden yang sama mencoba prototipe v1 lalu menilai tiap bagian (skala 1-5).

| Aspek | Mean | Median |
|---|---|---|
| Alur catat 3 langkah | 4,29 | 4 |
| Pilihan per sajian vs per kemasan | 4,29 | 4 |
| Grafik "Minggu ini" | 4,43 | 4 |
| Fitur Bandingkan | 4,00 | 4 |
| Karakter Sipi, Kubi, Geli | 4,00 | 4 |

Sekilas semuanya bagus. Tapi Bandingkan punya satu skor 2, dari responden yang bilang fiturnya "agak sempit satu sama lain". Dengan n = 7, satu skor ekstrem sudah cukup menarik mean ke bawah. Karena itu median lebih jujur buat dibaca di sini, dan skor 2 itu kami perlakukan sebagai sinyal, bukan noise.

## Jawaban terbuka (affinity diagram)

Jawaban isian kami kelompokkan berdasarkan kemiripan.

Kenapa susah ngurangin minuman manis:

- Rasanya enak dan susah ditahan (3 orang). Ada yang nulis "minuman manis seenak itu", ada yang menyebut craving waktu menstruasi.
- Beli tanpa rencana (2 orang).
- Buat naikin mood (1 orang).
- Belum kepikiran soal jumlah gulanya (1 orang).

Masukan buat prototipe:

- Tampilan beberapa fitur terasa sempit.
- Pengen bisa bandingin lebih dari 2 minuman.
- Ada bug waktu milih jenis minuman.
- Warna putih kurang nyaman buat mata silinder, disarankan krem atau cokelat muda.
- Tiga orang bilang sudah oke dan nggak nambahin catatan.

Yang menarik, hambatan terbesarnya ternyata bukan kurang informasi, tapi craving dan kebiasaan beli spontan. Aplikasi pencatat nggak bisa menghapus craving, jadi di v2 kami fokus ke dua hal: peringatan sebelum kelewatan, dan saran versi less sugar, bukan larangan.

## Kelemahan analisis ini

- Tujuh responden, semuanya mahasiswa BINUS umur 20-21, hampir semua dari satu kampus. Hasilnya belum bisa dipakai buat ngomong soal "anak muda Jakarta" secara umum.
- Sampelnya convenience, jadi kemungkinan besar yang ngisi orang-orang di lingkaran kami sendiri. Bisa jadi mereka lebih ramah waktu menilai prototipe.
- Pertanyaan fitur yang diinginkan kami susun sendiri, jadi pilihannya sudah terarah ke fitur yang memang kami rencanakan.
- Rencananya ada survei lanjutan ke pekerja muda sebagai triangulasi, supaya kami nggak cuma nyari data yang membenarkan ide awal. Ini belum dikerjakan.
