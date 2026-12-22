# Catatan eksperimen YOLO26n

Pembagian data Tahap 4 tetap sama untuk semua pelatihan. Angka setelah huruf model menunjukkan seed pelatihan. Gunakan 100 epoch, ukuran masukan 640 × 640, batch 16 dan checkpoint dengan mAP50–95 validasi tertinggi.

| Kondisi | Seed 42 | Seed 43 | Seed 44 |
| --- | --- | --- | --- |
| A tanpa augmentasi | A42 sudah dilatih | A43 | A44 |
| B dengan augmentasi | B42 sudah dilatih | B43 | B44 |
| C sama dengan B, tanpa MixUp | C42 | C43 | C44 |

Buat satu issue per run yang belum dikerjakan. Simpan keluaran JSON asli masing-masing di `results/replications/`. Simpan arsip lengkap dan checkpoint terpisah. Tulis perangkat, durasi dan tautan arsip yang dapat diakses kelompok di pull request.

Rekap tiga seed menggunakan log validasi. A42 dan B42 berasal dari log asli. Bandingkan B dengan C untuk pengaruh MixUp. Pengujian attention pada bobot B yang dibekukan merupakan analisis terpisah. Pertahankan hasil uji Tahap 8 sebagai hasil uji seed 42.

## Sebelum pengumpulan

- [ ] Dokumentasikan lingkungan dan cara menjalankan eksperimen dari awal.
- [ ] Cocokkan tabel paper dengan log asli, data validasi dan hasil uji.
- [ ] Periksa ulang akses dosen ke repo, dataset dan bobot.
- [ ] Pasang tautan repo di paper dan QR pada slide 14.
- [ ] Periksa semua penanda isian, keterbacaan gambar, sitasi dan jumlah halaman.
