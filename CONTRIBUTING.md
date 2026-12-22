# Cara anggota kelompok mengunggah pekerjaan

## Sebelum mulai

1. Terima undangan kolaborator dari pemilik repo, lalu masuk dengan akun GitHub sendiri.
2. Buka tab **Issues**. Buat issue untuk tugas yang benar-benar akan kamu kerjakan dan isi **Assignees** dengan akunmu. Cek dulu apakah anggota lain sudah mengambil tugas yang sama.
3. Untuk eksperimen, sertakan kode run pada judul issue, misalnya **Validasi model B dengan seed 43**.

## Unggah dari browser

1. Dari tab **Code**, buka cabang `main`. Klik pemilih cabang di kiri atas, ketik nama cabang baru seperti `nama-anggota/b43`, lalu buat cabang dari `main`.
2. Di cabang baru, masuk ke folder tujuan. Gunakan **Add file → Upload files** atau **Create new file**. Misalnya, unggah ringkasan `B43.json` di `results/replications/`. Untuk naskah LaTeX, unggah berkas sumber yang sudah diekstrak agar perubahan teks mudah dibandingkan.
3. Isi pesan commit yang menjelaskan pekerjaan, misalnya `Tambahkan ringkasan validasi B43 dan log 100 epoch`. Periksa cabang tujuan sebelum mengeklik **Commit changes**.
4. Buka **Pull requests → New pull request**. Pilih `main` sebagai base dan cabangmu sebagai compare. Periksa tab **Files changed**. Isi ringkasan dan cantumkan `Closes #12` jika nomor issue kamu 12.
5. Minta anggota lain memeriksa hasilnya. Setelah disetujui, gunakan **Create a merge commit** jika tersedia agar commit asli tetap tercatat di riwayat `main`.

## Supaya kontribusi tercatat

- Gunakan akun masing-masing. Jika bekerja dari laptop dengan Git, cek `git config user.name` dan `git config user.email`. Gunakan email yang terhubung dengan akunmu atau alamat noreply dari pengaturan GitHub.
- Untuk hasil yang dikerjakan bersama, jelaskan kontribusi masing-masing pada pull request. Hindari mengunggah ulang file identik hanya untuk menambah jumlah commit.
- Gunakan tab **Pull requests** untuk melihat diskusi dan peninjauan. Commit di cabang kerja akan masuk ke riwayat utama setelah digabung ke `main`. Aktivitas repo privat tidak selalu terlihat oleh orang yang tidak memiliki akses.
- Periksa isi unggahan secara manual. GitHub melalui browser tidak menerapkan aturan `.gitignore` milik laptop. Hindari token, kredensial, data mentah, file bobot, komentar pribadi reviewer dan berkas berisi data pribadi.
- Sebelum mengunggah notebook, cek output dan isi sel. Notebook Tahap 7, 8 dan 10 dapat memuat label terkompresi. Pastikan hak akses sesuai.

## Rujukan GitHub

- [Menambahkan berkas ke repo](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)
- [Menelusuri kontribusi yang belum muncul](https://docs.github.com/en/account-and-profile/how-tos/contribution-settings/troubleshooting-missing-contributions)
