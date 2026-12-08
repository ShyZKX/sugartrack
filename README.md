# SugarTrack

Prototipe aplikasi pencatat gula dari minuman manis. Dibuat untuk proyek AOL mata kuliah Human and Computer Interaction (Grup 1, kelas LA06, BINUS University).

**Coba prototipenya:** https://shyzkx.github.io/sugartrack/

Prototipe ini satu file HTML tanpa build. Buka `index.html` di browser, atau langsung lewat link di atas. Di layar lebar tampil dalam bingkai HP, di HP tampil layar penuh.

## Isi repo

| Path | Isi |
|---|---|
| `index.html` | Prototipe interaktif versi 2 (versi terbaru) |
| `versions/v1/index.html` | Prototipe versi 1, sebelum revisi dari survei |
| `mockup/` | Mockup revisi v2: 5 layar dalam satu gambar beserta file HTML-nya |
| `assets/karakter/` | Karakter Sipi, Kubi, Geli, avatar, dan ikon kubus gula (SVG) |
| `docs/analisis-survei.md` | Ringkasan analisis data survei (Sesi 9) |
| `docs/persona-dan-user-stories.md` | User persona dan 8 user stories |
| `docs/evaluasi-dan-revisi-v2.md` | Temuan uji prototipe dan perubahan di versi 2 |

## Fitur versi 2

- Catat minuman dalam 3 langkah: pilih minuman, pilih porsi, cek lalu simpan.
- Gram gula bisa diubah manual kalau angkanya beda dengan label.
- Pilihan per sajian vs per kemasan, plus penjelasan dari Kubi.
- Input manual untuk produk yang belum ada, termasuk sugar level, ukuran, dan topping untuk minuman kafe.
- Bandingkan sampai 3 minuman, dengan penanda gula paling rendah.
- Beranda dengan total harian dalam gram dan persen, peringatan di 80% batas, dan catat cepat.
- Riwayat harian dan mingguan, edit dan hapus catatan.
- Fakta dan berita seputar gula, lengkap dengan sumber.
- SugarCircle: tantangan bareng teman tanpa ranking (simulasi).
- Palet krem yang lebih nyaman untuk mata silinder.

## Karakter

- **Sipi** (gelas): menyapa di Beranda dan menemani layar kosong.
- **Kubi** (kubus gula): menjelaskan porsi, sajian, dan label.
- **Geli** (botol): menemani pindai label.

Maksimal satu karakter per layar, dan tidak ada perayaan saat gula naik atau turun.

## Catatan data

- Batas 50 g gula per hari mengikuti anjuran Kemenkes (sumber ditautkan di aplikasi).
- Teh lemon botol dan soda jeruk botol adalah produk fiktif untuk contoh.
- Angka produk bermerek diambil dari label atau uji yang dikutip media; sumbernya tercantum di aplikasi.
- Angka minuman kafe dan sugar level di bawah 100% adalah perkiraan.
- Semua data di prototipe adalah data contoh dan tidak disimpan ke server mana pun.
