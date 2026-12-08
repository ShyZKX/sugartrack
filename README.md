# SugarTrack

Aplikasi buat nyatet gula dari minuman manis: es kopi susu, boba, teh botol, apa pun yang lagi kamu minum. Ini prototipe, bukan aplikasi yang sudah rilis.

**Coba langsung:**
[versi 2 (terbaru)](https://shyzkx.github.io/sugartrack/) ·
[versi 1 (sebelum revisi)](https://shyzkx.github.io/sugartrack/versions/v1/)

Buka keduanya di tab sebelahan kalau mau lihat bedanya. Di laptop prototipe tampil dalam bingkai HP, di HP langsung layar penuh.

![Tiga layar SugarTrack v2: Beranda, pilih porsi, dan Bandingkan](docs/img/v2-sekilas.png)

## Proyek apa ini

Tugas kelompok (AOL) mata kuliah Human and Computer Interaction di BINUS University, kelas LA06, Grup 1, tahun 2026. Anggotanya Praya, Catherine, dan Kenneth.

Masalah yang kami angkat: orang jarang tahu berapa gram gula di minuman yang mereka beli, apalagi bedanya gula per sajian dan per kemasan. Dari situ kami bikin survei, persona, user stories, terus prototipe ini. Setelah prototipe pertama dites ke responden, kami revisi jadi versi 2.

## Apa yang berubah dari v1 ke v2

Waktu usability testing, ada tiga hal yang paling bikin responden mentok.

Yang pertama layar porsi. Label perkiraan gula di v1 ketutup tombol Kembali/Lanjut, dan angka gramnya nggak bisa diubah. Satu responden sampai bilang mending gramnya bisa diedit, karena minuman yang dia mau nggak ada dan dia terpaksa milih yang gulanya paling mirip.

![Layar porsi v1 vs v2](docs/img/porsi-v1-vs-v2.png)

Yang kedua pencarian. Responden yang sama nyari "fruit tea blackcurrant", nggak ketemu, dan v1 cuma nyaranin pindai label (yang waktu itu belum jalan). Di v2, layar kosongnya langsung ngasih jalan keluar: input manual, atau pilih minuman mirip terus ubah gramnya.

![Layar cari v1 vs v2](docs/img/cari-v1-vs-v2.png)

Yang ketiga Bandingkan. Ini fitur dengan skor terendah (ada yang ngasih 2 dari 5) karena kartunya sempit dan cuma muat 2 minuman. Di v2 bisa sampai 3, layoutnya lebih lega, dan yang gulanya paling rendah ditandai.

![Layar Bandingkan v1 vs v2](docs/img/bandingkan-v1-vs-v2.png)

Selain itu warna latar diganti jadi krem karena ada responden bermata silinder yang merasa putih terang bikin silau. Beranda juga dapat peringatan di 80% batas harian dan tombol catat cepat. Rincian lengkapnya ada di [docs/evaluasi-dan-revisi-v2.md](docs/evaluasi-dan-revisi-v2.md).

## Karakter

Angka gram itu abstrak. "24 g gula" susah dibayangin, tapi 6 kubus gula di atas meja langsung kebayang. Itu sebabnya kartu porsi nampilin kubus (1 kubus ≈ 4 g), dan karakter yang jelasin soal porsi bentuknya kubus gula juga.

| | Nama | Muncul di |
|:---:|---|---|
| <img src="assets/karakter/sipi-senyum.svg" width="64" alt="Sipi"> | Sipi | Beranda dan layar kosong. Gelas yang nyapa kamu tiap buka aplikasi. |
| <img src="assets/karakter/kubi-jelasin.svg" width="64" alt="Kubi"> | Kubi | Layar porsi. Jelasin beda sajian dan kemasan, juga muncul kalau minuman nggak ketemu. |
| <img src="assets/karakter/geli-pindai.svg" width="64" alt="Geli"> | Geli | Layar pindai label. |
| <img src="assets/karakter/ikon-kubus-gula.svg" width="64" alt="Ikon kubus gula"> | Kubus gula | Ikon di kartu porsi, 1 kubus ≈ 4 g. |

Aturan yang kami pegang: maksimal satu karakter per layar, dan nggak ada animasi perayaan waktu gula naik atau turun. Kami nggak mau aplikasinya terasa menghakimi atau malah bikin orang ngejar angka.

Semua varian karakter (kedip, lambai, bingung, avatar teman di SugarCircle) ada di [assets/karakter/](assets/karakter/).

## Isi repo

```
index.html               prototipe v2, ini yang dibuka di link "versi 2"
versions/v1/index.html   prototipe v1, disimpan buat pembanding
mockup/                  gambar mockup revisi v2 (lihat mockup/README.md)
assets/karakter/         SVG karakter, avatar, dan ikon
docs/                    analisis survei, persona, user stories, evaluasi
docs/img/                screenshot yang dipakai di README
data/                    ringkasan hasil survei dalam CSV
```

Prototipe ini cuma satu file HTML, CSS dan JavaScript-nya ada di dalam. Nggak perlu install apa-apa, buka aja `index.html` di browser.

## Dokumen riset

- [Analisis survei](docs/analisis-survei.md): data cleansing, angka-angka, affinity diagram
- [Persona dan user stories](docs/persona-dan-user-stories.md)
- [Evaluasi dan revisi v2](docs/evaluasi-dan-revisi-v2.md)
- [Ringkasan data CSV](data/)

## Soal data di prototipe

Semua data di prototipe ini statis dan ditulis langsung di dalam `index.html`. Nggak ada server, nggak ada akun, dan catatan kamu hilang begitu halaman di-refresh.

- Teh lemon botol dan soda jeruk botol itu produk fiktif, cuma buat contoh.
- Angka produk bermerek (Teh Pucuk Harum, Teh Botol Sosro, es teh warung) diambil dari label atau uji lab yang dikutip media. Sumbernya ada di aplikasi.
- Batas 50 g gula per hari ngikutin anjuran Kemenkes, sumbernya juga ditautkan di aplikasi.
- Gula minuman kafe dan hasil sugar level di bawah 100% itu perkiraan, bukan angka resmi gerai.

## Batasan yang kami tahu

Supaya jelas mana yang beneran jalan dan mana yang masih pura-pura:

- Pindai label itu simulasi. Kamera nggak nyala, dan hasil scan selalu teh lemon botol. Kami nggak sempat masuk ke OCR beneran.
- Katalognya cuma 9 minuman, ditambah input manual. Database menu kafe yang lengkap belum dikerjakan.
- Tanggal dan grafik "Minggu ini" statis. Hari ini selalu Sabtu, 21 Nov, dan angka Senin sampai Jumat sudah diisi dari awal.
- SugarCircle, voice note, dan reaksi teman cuma simulasi. Belum ada akun atau backend.
- Pengingat di Profil cuma toggle. Belum ada notifikasi yang beneran terkirim.
- Sugar level dihitung lurus. 50% dianggap setengah gramnya, padahal tiap gerai bisa beda.
- Nutri-Level di aplikasi cuma lihat gula per 100 ml. Label BPOM yang asli juga menghitung garam dan lemak.
- Paling banyak dites di Chrome, di layar 390 × 844 dan di laptop. Safari iOS dan layar sempit sekitar 320 px belum kami cek.
- Revisi v2 belum diuji ulang ke responden. Perubahannya diambil dari feedback v1, tapi belum ada yang nyobain versi barunya.

Satu lagi soal proses: rencana awalnya prototipe dibikin di Figma. Di tengah jalan kuota Figma MCP di paket Starter habis, jadi prototipe interaktifnya pindah ke HTML. File Figma kami masih versi lama, dan mockup v2 di folder `mockup/` dibikin terpisah.
