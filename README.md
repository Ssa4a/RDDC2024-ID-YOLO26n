# Road damage detection with YOLO26n on RDDC2024-ID

Proyek Visi Komputer Kelompok 08, Telkom University Surabaya.

Kami meneliti pengaruh augmentasi saat melatih YOLO26n untuk mendeteksi kerusakan jalan di Indonesia. Lima kelas yang digunakan adalah *longitudinal crack*, *lateral crack*, *alligator crack*, *pothole* dan *other*.

**Untuk anggota kelompok**, baca [cara mengunggah pekerjaan](CONTRIBUTING.md) dan [daftar eksperimen](docs/eksperimen.md) sebelum mulai. Gunakan akun GitHub masing-masing.

## Struktur proyek

| Folder | Isi |
| --- | --- |
| [split](split/) | Manifest serta daftar gambar latih, validasi dan uji |
| [notebooks](notebooks/) | Notebook persiapan data, pelatihan dan evaluasi |
| [configs](configs/) | Parameter pelatihan dan versi perangkat lunak |
| [scripts](scripts/) | Kode untuk analisis, pengukuran dan demo |
| [results](results/) | Log dan hasil eksperimen yang dapat diperiksa |
| [paper](paper/) | Sumber naskah IEEE, gambar dan PDF |
| [slides](slides/) | Materi presentasi dan catatan pembicara |
| [docs](docs/) | Protokol, petunjuk reproduksi dan catatan revisi |

## Data dan rancangan eksperimen

Sumber gambar berasal dari [RDDC2024-ID, Endurance Challenge Indonesia](https://github.com/endurancechallengeindonesia/RDDC2024-ID). Pembagian Tahap 4 menggunakan seed 42 untuk 5.877 gambar latih, 1.259 gambar validasi dan 1.259 gambar uji. Anotasi yang direvisi dengan bantuan AI masih memerlukan pemeriksaan manusia.

Model A dilatih tanpa augmentasi acak. Model B menggunakan augmentasi. Model C dirancang untuk menguji pengaruh MixUp dengan menonaktifkannya pada konfigurasi B. Semua kondisi memakai YOLO26n. YOLOv8n hanya digunakan dalam pilot pemilihan arsitektur.

Gunakan data validasi untuk memilih checkpoint. Pisahkan hasil uji akhir dari hasil validasi. Simpan citra mentah dan bobot di penyimpanan terpisah. Tambahkan tautan akses yang disetujui kelompok ke dokumentasi reproduksi.

## Riwayat kontribusi

Lihat [pull request](https://github.com/Ssa4a/RDDC2024-ID-YOLO26n/pulls?q=is%3Apr), [riwayat commit](https://github.com/Ssa4a/RDDC2024-ID-YOLO26n/commits/main/) dan [kontributor](https://github.com/Ssa4a/RDDC2024-ID-YOLO26n/graphs/contributors). Sertakan alasan perubahan dan cara memeriksanya pada setiap pull request.
