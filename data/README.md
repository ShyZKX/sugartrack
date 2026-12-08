# data/

Ringkasan hasil survei SugarTrack dalam bentuk CSV, snapshot per 22 November 2026.

- `ringkasan-survei.csv`: jumlah jawaban per pilihan. Kolom `n` itu jumlah responden yang jadi penyebut (10 untuk tahap cleansing, 7 sesudahnya).
- `skala-likert.csv`: mean dan median pertanyaan skala 1-5, termasuk hasil usability testing v1. Median untuk minat tantangan bareng teman tidak tercatat di snapshot kami, jadi kolomnya kosong.

Yang sengaja tidak kami taruh di sini: jawaban per responden dan isian terbuka apa adanya. Dengan cuma 7 orang dari lingkaran yang sama, kombinasi usia, kampus, dan jawaban terbuka masih bisa ditebak orangnya. Angka di sini sudah cukup buat ngecek ulang semua tabel di `docs/analisis-survei.md`.

Form survei masih menerima jawaban setelah tanggal snapshot, jadi sheet aslinya sekarang sudah punya lebih banyak respon dari yang tercatat di sini.

Desimal pakai titik di CSV supaya gampang dibaca spreadsheet dan Python. Di dokumen kami pakai koma.
