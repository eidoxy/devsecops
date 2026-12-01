# LAPORAN MATA KULIAH WORKSHOP DEVOPS
## BAB 3 — Docker Network, Volume, Bind Mount, tmpfs, dan Compose

**Adrian Sondang Irawan**
NRP. 3126640029

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc

Program Studi Sarjana Terapan Teknik Informatika
Departemen Teknik Informatika dan Komputer
Politeknik Elektronika Negeri Surabaya
2026

---

## Percobaan Praktikum

### 1. User-Defined Bridge Network dan Named Volume

Network `lab-net` berhasil menghubungkan `server-a` dan `server-b`. Request dari `server-a` ke `http://server-b` membuktikan bahwa nama service dapat di-resolve oleh DNS internal Docker tanpa mencatat alamat IP secara manual. Named volume `data-vol` juga diuji dengan menulis log, menghapus container writer, kemudian membaca kembali file dari container baru. Data tetap tersedia karena lifecycle volume tidak mengikuti lifecycle container.

![Gambar 1. User-defined bridge network dan komunikasi antar kontainer berdasarkan nama](assets/bab-03-gambar-01.png)

![Gambar 2. Data pada named volume tetap tersedia setelah container writer dihapus](assets/bab-03-gambar-02.png)

### 2. Backup Volume, Bind Mount, dan tmpfs

Volume `data-vol` berhasil diarsipkan dan dipulihkan ke `restore-vol`. Percobaan bind mount memperlihatkan bahwa perubahan `index.html` pada host langsung terlihat melalui Nginx tanpa rebuild image. Percobaan tmpfs telah merekam kondisi sebelum dan sesudah restart, tetapi screenshot yang tersedia masih menampilkan data-sementara setelah restart sehingga verifikasi bahwa data hilang belum konklusif dan perlu diulang. Ketiga mekanisme ini tetap menunjukkan bahwa pemilihan storage harus mengikuti kebutuhan persistensi, portabilitas, dan sensitivitas data.

![Gambar 3. Backup named volume dan restore data ke volume baru](assets/bab-03-gambar-03.png)

![Gambar 4. Perubahan file host langsung terlihat pada container melalui bind mount read-only](assets/bab-03-gambar-04.png)

![Gambar 5. Pengujian data tmpfs sebelum dan sesudah restart; hasil kehilangan data masih perlu diverifikasi](assets/bab-03-gambar-05.png)

### 3. Compose Multi-Container Nginx–Flask–PostgreSQL

Compose digunakan untuk mendefinisikan tiga service dalam satu stack. Service `web` berada pada network `frontend` dan meneruskan request ke `app`. Service `app` terhubung ke `frontend` dan `backend`, sedangkan `db` hanya berada pada `backend` sehingga database tidak dipublikasikan ke host. Named volume `pg-data` digunakan untuk menyimpan data PostgreSQL, sementara healthcheck `pg_isready` memastikan database telah siap sebelum `app` dijalankan.

![Gambar 6. Build dan docker compose ps menunjukkan web, app, dan db berjalan; db berstatus healthy](assets/bab-03-gambar-06.png)

![Gambar 7. Log Compose menunjukkan PostgreSQL siap menerima koneksi dan service berjalan](assets/bab-03-gambar-07.png)

![Gambar 8. curl membuktikan halaman Nginx dan endpoint health Flask mengembalikan status database ok](assets/bab-03-gambar-08.png)

![Gambar 9. Query /api/items mengembalikan data yang tersimpan pada PostgreSQL](assets/bab-03-gambar-09.png)

Endpoint `/api/items` juga mengembalikan data yang tersimpan pada PostgreSQL. Dengan demikian, alur Nginx → Flask → PostgreSQL tidak hanya menunjukkan container hidup, tetapi juga membuktikan komunikasi antar network dan query database berhasil.

## Analisis Masalah, Keamanan, dan Rekomendasi

### 1. Diagnosis Masalah Teknis (Troubleshooting Case Study)

Masalah yang diuji secara terkendali adalah terputusnya database. Service `db` dihentikan menggunakan `docker compose stop db`, kemudian endpoint `/health` diuji kembali. Flask mengembalikan HTTP 503 karena koneksi database tidak tersedia. Diagnosis dilakukan berlapis: memeriksa status service, membaca log `app` dan `db`, lalu menguji endpoint setelah database dinyalakan kembali. Setelah `docker compose start db` dijalankan dan PostgreSQL kembali ready, endpoint `/health` kembali menghasilkan HTTP 200 dengan status database ok.

![Gambar 10. Database dihentikan, endpoint health gagal, dan log digunakan untuk mendiagnosis gangguan](assets/bab-03-gambar-10.png)

### 2. Analisis Risiko Keamanan dan Operasional

Risiko keamanan utama berasal dari credential PostgreSQL yang ditulis langsung pada file Compose, hak akses container yang belum dinyatakan non-root, serta potensi publikasi port ke interface yang lebih luas daripada kebutuhan. Bind mount juga dapat memberi container kemampuan mengubah file host apabila opsi read-only tidak digunakan. Dari sisi operasional, named volume tetap menyimpan data setelah container dihapus, tetapi dapat ikut terhapus oleh `docker compose down -v`. Backup, retensi, dan uji restore karena itu harus diperlakukan sebagai bagian dari pengelolaan database, bukan langkah tambahan yang dilakukan setelah terjadi insiden.

### 3. Rekomendasi Menuju Production-like Environment

Untuk production-like environment, gunakan Docker secrets atau secret manager untuk password, jalankan proses aplikasi sebagai user non-root, batasi port publik pada reverse proxy, pisahkan network `frontend` dan `backend`, gunakan mount read-only bila memungkinkan, tetapkan batas CPU dan memori, serta tambahkan logging terpusat dan monitoring health check. Image perlu dipindai, dipin ke digest, dan diperbarui melalui proses yang dapat diaudit. Sebelum menjalankan `down -v`, lakukan backup dan verifikasi restore.
