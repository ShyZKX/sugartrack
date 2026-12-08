# Persona dan User Stories

## Nadia, 20 tahun

<img src="../assets/karakter/avatar-nadia.svg" width="72" alt="Avatar Nadia">

Mahasiswi BINUS di kampus Kemanggisan. Nadia bukan orang sungguhan, dia gabungan dari 7 responden survei.

> "Minuman manis seenak itu."

Kalimat di atas diambil dari salah satu jawaban survei, dan menurut kami paling pas menggambarkan masalahnya. Nadia tahu minuman manis nggak terlalu sehat. Dia cuma suka, dan beli es kopi susu sepulang kelas itu sudah jadi kebiasaan.

Seminggu dia minum minuman manis sekitar 1-3 kali, biasanya kopi susu, boba, atau matcha, belinya di minimarket atau kafe dekat kampus. Kadang dia lihat label gizi, tapi jarang benar-benar dibaca. Batas gula harian dia nggak tahu, dan aplikasi pencatat belum pernah dia pakai.

**Goals**

- Nyatet 1 minuman nggak lebih dari 30 detik
- Tahu total gula hari ini dalam gram
- Dikasih tahu sebelum kelewat batas, bukan sesudahnya
- Punya patokan batas gula harian yang jelas

**Pain points**

- Craving dan beli spontan, susah ditahan
- Bingung beda gula per sajian dan per kemasan, padahal satu botol bisa isi 2 sajian
- Khawatir aplikasinya ribet, ujung-ujungnya lupa nyatet
- Minuman kafe nggak ada labelnya

### Persona awal yang salah tebak

Sebelum survei, tim sempat bikin versi Nadia yang minum es kopi susu hampir tiap hari. Ternyata 6 dari 7 responden cuma minum 1-3 kali seminggu. Persona awalnya masih kami simpan di slide sebagai pengingat bahwa tebakan tim nggak selalu sama dengan data.

## User stories

Formatnya: Sebagai [pengguna], saya ingin [aksi], supaya [manfaat]. Prioritas ditentukan dari berapa responden yang butuh dan hasil usability testing v1.

| ID | User story | Dasarnya | Prioritas | Di v2 |
|---|---|---|---|---|
| US1 | Sebagai mahasiswi yang sibuk, saya ingin mencatat 1 minuman dalam 30 detik atau kurang, supaya saya nggak malas mencatat. | 6 dari 7 mau maksimal 30 detik | Tinggi | Alur 3 langkah, catat cepat di Beranda |
| US2 | Sebagai pembeli minuman kemasan, saya ingin memindai label gizi, supaya kadar gulanya terisi otomatis. | 5 dari 7 pilih pindai label | Tinggi | Masih simulasi |
| US3 | Sebagai pengguna, saya ingin melihat total gula harian dalam gram di Beranda, supaya saya tahu posisi saya hari ini. | 5 dari 7 pilih gram, 5 dari 7 mau dashboard | Tinggi | Ada, gram dan persen |
| US4 | Sebagai pengguna yang sering craving, saya ingin peringatan saat gula mendekati batas, supaya saya bisa berhenti sebelum kelewatan. | 6 dari 7 mau peringatan | Tinggi | Muncul di 80% |
| US5 | Sebagai pengguna yang belum tahu batas gula, saya ingin melihat batas harian yang dianjurkan, supaya saya punya patokan. | 4 dari 7 belum tahu | Sedang | Kartu batas 50 g |
| US6 | Sebagai pembeli kopi di kafe, saya ingin memilih dari riwayat, menu kafe, atau input manual, supaya minuman tanpa label tetap tercatat. | Ketik manual 3, menu kafe 2 | Sedang | Input manual dan sugar level |
| US7 | Sebagai pengguna, saya ingin membandingkan lebih dari 2 minuman, supaya bisa milih yang gulanya paling rendah. | Feedback testing, skor 2 di Bandingkan | Sedang | Sampai 3 minuman |
| US8 | Sebagai pengguna, saya ingin ikut tantangan kurangi gula bareng teman tanpa ranking, supaya tetap semangat tanpa merasa dihakimi. | Minat mean 4,43 | Rendah | Simulasi di SugarCircle |

US2 kelihatan aneh: prioritasnya tinggi tapi masih simulasi. Memang begitu. Pindai label beneran butuh OCR dan database produk, dan itu di luar yang bisa kami kerjakan buat tugas ini.
