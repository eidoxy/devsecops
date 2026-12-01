# LAPORAN MATA KULIAH WORKSHOP DEVOPS
## BAB 2 — Konsep Container dan Instalasi Docker

**Adrian Sondang Irawan**
NRP. 3126640029

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc

Program Studi Sarjana Terapan Teknik Informatika
Departemen Teknik Informatika dan Komputer
Politeknik Elektronika Negeri Surabaya
2026

---

## Percobaan Praktikum

### 1. Penyiapan Lingkungan

Workspace dibuat pada direktori `docker-lab/bab-2` agar berkas dan hasil praktikum terpisah dari bab lain. Setelah pengguna ditambahkan ke group `docker` dan sesi group diperbarui dengan `newgrp`, perintah `docker version` menampilkan Docker Client dan Server 29.8.0. Hasil ini membuktikan bahwa CLI dapat berkomunikasi dengan daemon pada lingkungan praktikum.

![Gambar 1. Pembuatan workspace docker-lab/bab-2 dan verifikasi direktori kerja](assets/bab-02-gambar-01.png)

![Gambar 2. Verifikasi Docker Client dan Server setelah konfigurasi group docker](assets/bab-02-gambar-02.png)

![Gambar 3. Pengujian image hello-world berhasil menarik image dan menjalankan container](assets/bab-02-gambar-03.png)

### 2. Container Nginx

![Gambar 4. Nginx 1.26 berjalan sebagai web-public pada port host 8080 disertai status dan log container](assets/bab-02-gambar-04.png)

![Gambar 5. Respons HTML Nginx dari curl http://localhost:8080](assets/bab-02-gambar-05.png)

### 3. Container Ubuntu

![Gambar 6. Ubuntu 22.04 dijalankan secara interaktif lalu container web-public dan ubuntu-test dihapus](assets/bab-02-gambar-06.png)

### 4. Dockerfile dan Image Web Custom

Image `pens-web:1.0` dibangun dari `nginx:1.26-alpine`. Dockerfile menyalin `index.html` ke direktori web Nginx, mendokumentasikan port 80 melalui `EXPOSE`, dan menjalankan Nginx sebagai proses utama. Container `pens-app` kemudian memublikasikan port 9090 pada host dan `curl` mengembalikan isi halaman yang dibuat.

![Gambar 7. Pembuatan index.html dan Dockerfile serta proses build image pens-web:1.0](assets/bab-02-gambar-07.png)

![Gambar 8. Container pens-app berjalan dan memberikan respons pada localhost:9090](assets/bab-02-gambar-08.png)

## Analisis Masalah, Keamanan, dan Rekomendasi

### 1. Diagnosis Masalah Teknis (Troubleshooting Case Study)

Pada saat menjalankan layanan kustom `pens-app`, jika pengguna secara tidak sengaja memetakan port yang sama dengan port yang sedang aktif digunakan oleh kontainer lain atau service host (misalnya port 8080 yang sebelumnya digunakan oleh `web-public`), Docker Engine akan menolak inisiasi kontainer dengan pesan galat sistem.

![Gambar 9. Bukti diagnosis error port collision dan identifikasi kontainer yang memblokir port](assets/bab-02-gambar-09.png)

### 2. Analisis Risiko Keamanan dan Operasional

Berdasarkan arsitektur dan konfigurasi praktikum pada Bab 2, diidentifikasi beberapa risiko kritikal:

a. **Eskalasi Hak Akses Root via Docker Socket (docker Group Vulnerability):** Memasukkan pengguna biasa ke dalam grup `docker` (`usermod -aG docker $USER`) memberikan akses baca-tulis penuh ke UNIX domain socket `/var/run/docker.sock`. Di lingkungan multi-user, hal ini secara de facto setara dengan akses root (root-equivalent). Penyerang lokal dapat mengeksekusi `docker run -v /:/host-root --privileged alpine chroot /host-root` dan mengambil alih kendali penuh atas filesystem dan kernel mesin host.

b. **Eksekusi Kontainer Sebagai User Default root (UID 0):** Pada berkas Dockerfile yang dibangun, tidak didefinisikan instruksi `USER`. Akibatnya, proses Nginx master di dalam kontainer berjalan dengan UID 0 (root). Apabila terjadi kerentanan Remote Code Execution (RCE) atau Container Breakout pada Nginx/Alpine, payload penyerang otomatis memiliki wewenang root di dalam namespace tersebut.

c. **Ketiadaan Pembatasan Sumber Daya (No Resource Limits / cgroups unconstrained):** Perintah `docker run` dijalankan tanpa flag alokasi cgroup seperti `--memory` dan `--cpus`. Apabila kontainer mengalami kebocoran memori (memory leak) atau serangan Denial of Service (DoS), kontainer dapat menyedot seluruh RAM host hingga memicu kernel Linux Out-Of-Memory (OOM) Killer yang dapat mematikan proses sistem kritikal lainnya (noisy neighbor problem).

d. **Eksposur Antarmuka Jaringan Publik (0.0.0.0 Binding):** Opsi `-p 9090:80` secara default melakukan binding ke seluruh antarmuka jaringan 0.0.0.0. Hal ini membuka port 9090 ke jaringan eksternal/LAN tanpa enkripsi TLS (masih plain HTTP) dan tanpa proteksi firewall terpusat.

### 3. Rekomendasi Menuju Production-like Environment

a. **Menerapkan Docker Rootless Mode dan User Non-Root:** Menjalankan Docker daemon tanpa hak akses root serta menambahkan instruksi `USER` non-admin pada Dockerfile agar proses aplikasi tidak berjalan dengan identitas superuser (UID 0).

b. **Menerapkan Pemindaian Kerentanan Image Secara Berkala:** Melakukan pemindaian image menggunakan alat pemindai keamanan (seperti Trivy atau Docker Scout) serta menyematkan digest hash (SHA256) untuk memastikan image yang digunakan valid dan aman.

c. **Menetapkan Batasan Sumber Daya (Resource Quotas):** Menambahkan konfigurasi batas penggunaan memori dan CPU (misal `--memory` dan `--cpus`) guna menjaga stabilitas sistem dan mencegah gangguan antarlayanan.

d. **Membatasi Akses Port dan Menggunakan Reverse Proxy:** Membatasi publikasi port hanya pada jaringan internal/localhost dan menempatkan layanan di balik Reverse Proxy yang dilengkapi sertifikat enkripsi SSL/TLS (HTTPS).
