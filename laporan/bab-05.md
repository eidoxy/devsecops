# LAPORAN MATA KULIAH WORKSHOP DEVOPS
## BAB 5 — Database Service di Docker: PostgreSQL

**Adrian Sondang Irawan**
NRP. 3126640029

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc

Program Studi Sarjana Terapan Teknik Informatika
Departemen Teknik Informatika dan Komputer
Politeknik Elektronika Negeri Surabaya
2026

> **Catatan konversi:** Screenshot pada laporan asli disematkan tanpa label "Gambar N". Keterangan gambar di bawah ini **disimpulkan dari narasi sekitarnya**; harap verifikasi kecocokan tiap gambar dengan posisinya.

---

## Pendahuluan

Bab 5 membahas cara menjalankan database PostgreSQL di dalam Docker, dengan pgAdmin 4 sebagai antarmuka grafisnya. Berbeda dari web service pada bab sebelumnya yang stateless, database menyimpan data yang harus diperlakukan sebagai aset utama. Karena itu fokus bab ini bukan hanya menyalakan PostgreSQL, tetapi memastikan data tidak ikut hilang ketika container diganti.

Modul menegaskan tiga hal. Pertama, data database tidak boleh melekat pada umur container, sehingga ditempatkan di volume persisten. Kedua, image PostgreSQL resmi menjalankan file `.sql` dan `.sh` di `/docker-entrypoint-initdb.d` hanya ketika volume masih kosong. Ketiga, backup baru bernilai jika terbukti bisa dipulihkan lewat `pg_dump` dan `pg_restore`. Materi juga mengingatkan bahwa konfigurasi lewat environment variable dan healthcheck `pg_isready` perlu dilengkapi evidence agar keberhasilan sistem dapat dibuktikan.

Praktikum ini bertujuan menjalankan PostgreSQL dengan konfigurasi environment dan volume, menginisialisasi tabel dari file SQL, mengakses database lewat `psql` dan pgAdmin, melakukan backup dan restore, serta memasang healthcheck.

### 1. Peta Konsep Bagaimana Cara Menyimpan Kredensial yang Aman

![Peta Konsep — cara menyimpan kredensial yang aman (diagram)](assets/bab-05-gambar-01.png)

Dalam lab ini ada dua kredensial utama: password database `labuser` dan password login pgAdmin. Keduanya sekarang ada di `.env` dalam bentuk teks biasa.

**Cabang 1: jangan disimpan di mana.** Dilarang menyimpan credential di Dockerfile, image layer, atau repository.

- Isi image tersimpan di layer yang ikut tersebar ke siapa pun yang menarik image. Alasan ini adalah inferensi dari Bab 4, bukan pernyataan eksplisit materi.
- Repository menyimpan riwayat commit, sehingga password yang pernah masuk tetap ada walau file sudah dihapus. Ini pengetahuan umum, di luar materi.

**Cabang 2: dipasang saat runtime.** Compose mendukung secret yang dipasang sebagai file saat runtime, sedangkan environment variable lebih mudah terekspos lewat konfigurasi efektif, proses, atau log.

- Alurnya: sumber nilai, lalu file secret, lalu dibaca container.
- Di lab, sumbernya cukup berupa file lokal di luar Git dengan izin ketat.

**Cabang 3: perkecil dampak jika bocor.** Credential yang aman tetap bisa bocor, jadi kerusakannya perlu dibatasi.

- Prinsip least privilege memisahkan role migrasi, runtime read-write, runtime read-only, backup, dan observability.
- Akun administrasi tidak dipakai aplikasi sehari-hari. Di lab, user `labuser` adalah superuser sekaligus dipakai untuk semua keperluan, sehingga ini celah nyata.
- Database sebaiknya berada di network internal dan tidak dipublikasikan ke semua interface.
- TLS diperlukan bila trafik melewati jaringan yang tidak sepenuhnya dipercaya.

**Cabang 4: siklus hidup.** Melakukan rotasi empat langkah: buat nilai baru, perbarui consumer, cabut nilai lama, dan verifikasi bahwa koneksi aktif tidak mempertahankan akses tanpa batas.

## Percobaan Praktikum

### 1. Membuat direktori awal bab 5

Membuat folder bab sekaligus empat subfoldernya dengan perintah `mkdir -p ./docker-lab/bab-5/{init,backup,pgadmin,scripts}`. Tanda kurung kurawal (brace expansion) menghemat empat kali mengetik `mkdir`, dan opsi `-p` membuat folder induk bila belum ada serta tidak error bila folder sudah ada. Selanjutnya membuat file kosong sekaligus dengan satu perintah `touch`. Kemudian memeriksa isi tiap subfolder untuk memastikan `01-schema.sql`, `servers.json`, `backup.sh`, dan `restore-test.sh` sudah terbuat.

### 2. Membuat environment variable

Pada file `.env.example`, tiga yang pertama mengatur database awal PostgreSQL, dua terakhir menjadi akun login pgAdmin. Nilainya sintetis dan hanya untuk laptop lab. Fungsi file ini adalah template yang aman untuk dibagikan, sedangkan nilai aktif ada di `.env`. Template disalin menjadi `.env` dengan `cp .env.example .env`, lalu `chmod 600 .env` dijalankan agar hanya pemilik file yang bisa membaca dan menulis. `ls -al` dipakai untuk memastikan file pada folder ini sudah lengkap.

### 3. Mengisi file .gitignore

File `.gitignore` berisi `.env`, `backup/*.dump`, `backup/*.sha256`, dan `backup/*.log`. Tujuannya mencegah credential dan hasil dump ikut terkirim ke Git. `.env.example` sengaja tidak dimasukkan karena hanya template.

### 4. Penjelasan file compose.yaml

File `compose.yaml` mendefinisikan dua service. Pada service `postgres-db`: image `postgres:16-alpine`; nilai `POSTGRES_*` diambil dari `.env` lewat interpolasi `${...}`; port `127.0.0.1:5432:5432` hanya terbuka di loopback host; `pg-data` dipasang ke `/var/lib/postgresql/data` untuk data; folder `./init` dipasang read-only (`:ro`) ke `/docker-entrypoint-initdb.d`; dan network `data-net`. Healthcheck memakai `pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}`.

### 5. Membuat skema database

Schema awal ditulis di file `init/01-schema.sql`. Tabel `students` memiliki `id BIGSERIAL PRIMARY KEY`, `nrp VARCHAR(20) UNIQUE NOT NULL`, `name TEXT NOT NULL`, dan `created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP`. Dua baris awal dimasukkan dengan `ON CONFLICT (nrp) DO NOTHING`, sehingga bila script terpaksa berjalan lagi tidak akan error karena NRP ganda. Terakhir dibuat indeks `idx_students_name`.

![Isi file compose.yaml dengan service postgres-db dan pgadmin](assets/bab-05-gambar-02.png)

![Isi init/01-schema.sql: tabel students dan indeks idx_students_name](assets/bab-05-gambar-03.png)

### 6. Mendaftarkan database PostgreSQL ke pgAdmin

File `pgadmin/servers.json` mendaftarkan server "PostgreSQL Bab 5" ke pgAdmin dengan Host `postgres-db`, Port `5432`, MaintenanceDB `labdb`, dan Username `labuser`. Hostnya bukan `localhost` karena pgAdmin berjalan di container berbeda. Di dalam container pgAdmin, `localhost` berarti pgAdmin itu sendiri.

![Isi pgadmin/servers.json dan script backup/restore](assets/bab-05-gambar-04.png)

### 7. Membuat file scripts Backup

Script `backup.sh` diawali `set -Eeuo pipefail` agar berhenti saat ada perintah gagal, variabel kosong, atau error di tengah pipe. `cd "$(dirname "$0")/.."` memindahkan eksekusi ke root bab sehingga script bisa dipanggil dari mana saja. Script memeriksa keberadaan `.env`, lalu memuatnya dengan `set -a; source .env`. Nama file dibentuk dari `${POSTGRES_DB}-${timestamp}.dump` dengan timestamp UTC. Dump dibuat oleh `docker compose exec -T postgres-db pg_dump --format custom --no-owner --no-privileges`, dan keluarannya diarahkan (`>`) ke file di host.

### 8. Membuat file scripts Restore

Script `restore-test.sh` menerima nama file dump sebagai argumen pertama, menetapkan database tujuan `${POSTGRES_DB}_restore_test`, memeriksa checksum bila berkas `.sha256` ada, lalu menjalankan `dropdb --if-exists`, `createdb`, `pg_restore`, dan `SELECT COUNT(*)`. Script ini untuk menguji restore backup.

### 9. Validasi dan menjalankan stack

`chmod +x` memberi izin eksekusi pada kedua script. Lalu `docker compose config` memvalidasi sintaks dan menampilkan konfigurasi efektif setelah interpolasi. Tidak ada error, dan terlihat bahwa pgadmin memiliki `depends_on` postgres-db dengan `condition: service_healthy` serta port dibatasi ke `host_ip: 127.0.0.1`.

![Validasi docker compose config dan menjalankan stack](assets/bab-05-gambar-05.png)

Stack dijalankan dengan `docker compose up -d`. Image `dpage/pgadmin4:latest` ditarik (13,4 detik), network `bab-5_data-net` dan volume `bab-5_pgadmin-data` serta `bab-5_pg-data` dibuat, `postgres-db-1` berstatus Healthy (6,8 detik), dan `pgadmin-1` Started.

Namun `docker compose ps` menunjukkan masalah: pgadmin berstatus `Restarting (1) Less than a second ago`, sedangkan postgres-db `Up 9 seconds (healthy)` di `127.0.0.1:5432->5432/tcp`. Untuk melihat log service yang bermasalah saja, dijalankan `docker compose logs pgadmin --tail 10`. Pesan yang berulang adalah: *"admin@example.local does not appear to be a valid email address. Please reset the PGADMIN_DEFAULT_EMAIL environment variable and try again"*. Artinya pgAdmin menolak domain `.local` sebagai nama khusus yang tidak boleh dipakai pada email.

![docker compose ps: pgadmin Restarting dan log penyebabnya](assets/bab-05-gambar-06.png)

Perbaikannya dilakukan di `.env`, yaitu email aktif diubah menjadi `admin@example.com`.

![Perbaikan PGADMIN_DEFAULT_EMAIL menjadi admin@example.com di .env](assets/bab-05-gambar-07.png)

Setelah itu dijalankan `docker compose down -v`, yang menghapus dua container, dua volume, dan network. Dilanjutkan `docker compose up -d`: volume dan network dibuat ulang, `postgres-db-1` Healthy dalam 5,8 detik, dan `pgadmin-1` Started. `docker compose ps` sekarang menunjukkan pgadmin `Up 10 seconds` dengan `127.0.0.1:5050->80/tcp` (port 443/tcp tidak dipublikasikan), dan postgres tetap healthy.

![docker compose down -v lalu up -d: pgadmin akhirnya Up](assets/bab-05-gambar-08.png)

pgAdmin kemudian dapat dibuka di `http://localhost:5050` dan menampilkan halaman login pgAdmin 4 dengan pesan "You must sign in to view this resource".

![Halaman login pgAdmin 4 di http://localhost:5050](assets/bab-05-gambar-09.png)

### 10. Pengujian skema, persistensi, backup dan restore

Schema diuji dengan `docker compose exec -T postgres-db psql -U labuser -d labdb -c "\dt"`. Hasilnya mengembalikan dua baris, `31230001 Mahasiswa Satu` dan `31230002 Mahasiswa Dua`.

Untuk menguji persistensi, ditambahkan satu record dengan `INSERT INTO students(nrp, name) VALUES ('31230003', 'Mahasiswa Tiga') ON CONFLICT DO NOTHING;`. Respons `INSERT 0 1` berarti satu baris masuk. `SELECT` berikutnya menampilkan tiga baris, dan `created_at` baris ketiga (13:04:04) berbeda dari dua baris awal karena dibuat belakangan.

![Pengujian skema \dt dan INSERT record ketiga](assets/bab-05-gambar-10.png)

Container lalu dihapus dan dibuat ulang tanpa menghapus volume: `docker compose down` menghapus dua container dan network, kemudian `docker compose up -d` membuat network lagi dan postgres Healthy dalam 5,8 detik. Query `SELECT nrp, name` menunjukkan ketiga record, termasuk `31230003`.

![Persistensi: setelah down lalu up (tanpa -v), ketiga record bertahan](assets/bab-05-gambar-11.png)

Backup dijalankan dengan `./scripts/backup.sh`. Keluarannya `[PASS] Backup` dan `[PASS] Checksum` untuk berkas `backup/labdb-20261010T130700Z.dump`. `ls -lh backup/` menunjukkan dump berukuran 3,4 KB dan berkas checksum 101 byte. `sha256sum --check` mengembalikan OK, jadi berkasnya tidak kosong dan integritasnya terverifikasi.

![Menjalankan backup.sh: [PASS] Backup dan [PASS] Checksum](assets/bab-05-gambar-12.png)

![ls -lh backup/ dan verifikasi checksum sha256sum --check OK](assets/bab-05-gambar-13.png)

Pada uji restore, dijalankan `TRUNCATE TABLE students RESTART IDENTITY CASCADE;` dan `SELECT` yang mengembalikan 0 baris. Kedua perintah ini diarahkan ke database `labdb_restore_test`, bukan `labdb`. Dump terbaru dipilih dengan `find backup -maxdepth 1 -name '*.dump' -type f | sort | tail -n 1`, lalu `./scripts/restore-test.sh "$latest_dump"` dijalankan. Script memverifikasi checksum (OK), mencetak `total_students = 3`, dan `[PASS] Restore berhasil ke database: labdb_restore_test`. `SELECT nrp, name` pada database itu kemudian menampilkan ketiga record.

## Analisis Praktikum

### 1. Masalah yang muncul dan cara diagnosanya

Masalahnya adalah container pgAdmin yang terus berstatus `Restarting (1)` sehingga `http://localhost:5050` tidak bisa dibuka. Diagnosis dijalankan berurutan:

- `docker compose ps` menunjukkan status `Restarting`, bukan `Exited`. Artinya prosesnya mati berulang dan Docker menyalakannya lagi, sesuai `restart: unless-stopped` pada Compose.
- `postgres-db` tetap healthy, jadi masalah terisolasi di pgAdmin dan bukan di database atau network.
- `docker compose logs --tail 10` tanpa nama service tercampur dan hanya berisi pgAdmin; dipersempit dengan `docker compose logs pgadmin --tail 10`.
- Log menyebut `PGADMIN_DEFAULT_EMAIL` tidak valid karena bagian setelah tanda `@` adalah special-use atau reserved name. Jadi akar masalahnya adalah domain `.local` pada `.env`.
- Perbaikan: mengganti email menjadi `admin@example.com`, lalu menjalankan ulang stack. Setelah itu pgAdmin berstatus `Up` dan login dapat dibuka.

### 2. Risiko keamanan atau operasional yang relevan

- **Credential di environment variable.** Password tersimpan plaintext di `.env`, dan `docker compose config` mencetak `PGADMIN_DEFAULT_PASSWORD: admin123` ke terminal. Ini contoh nyata bahwa environment variable dapat dengan mudah terekspos lewat konfigurasi efektif.
- **Satu akun superuser untuk semua keperluan.** `labuser` adalah user awal sekaligus superuser container, dan dipakai untuk pgAdmin, backup, serta pengujian. Tidak ada pemisahan role migrasi, runtime, dan backup, sehingga prinsip least privilege belum diterapkan. Uji akses yang seharusnya ditolak juga belum ada.
- **Backup dan data berada di host yang sama.** Dump disimpan di folder `backup/` pada mesin yang sama dengan volume, tanpa enkripsi, tanpa salinan di lokasi lain, dan dijalankan manual.

### 3. Rekomendasi perbaikan untuk production-like environment

- **Credential.** Pindahkan password ke Compose secrets atau secret manager, bukan environment variable biasa. Tambahkan prosedur rotasi: buat nilai baru, perbarui consumer, cabut nilai lama, lalu verifikasi.
- **Role.** Pisahkan role migrasi, runtime read-write, runtime read-only, dan backup. Uji bahwa operasi sah diterima dan operasi di luar kewenangan ditolak.
- **Jaringan.** Jika hanya pgAdmin yang mengakses database, hapus published port 5432 sehingga database tidak terbuka ke host. Akses pgAdmin dibatasi dan, bila melewati jaringan tidak tepercaya, dilindungi TLS.
- **Backup dan restore.** Tetapkan RPO/RTO, jadwalkan backup periodik, enkripsi dump, simpan salinan di lokasi berbeda, dan lakukan latihan restore yang mengukur waktu aktual.
- **Operasional.** Tetapkan batas resource container dan pantau jumlah koneksi, lock, pertumbuhan disk, dan latensi query. Gunakan `docker compose down` untuk keperluan biasa, dan `down -v` hanya setelah backup terverifikasi.

## Evaluasi & Latihan Mandiri

**1. Mengapa init script tidak dijalankan ulang saat volume lama masih ada?**

Image PostgreSQL resmi hanya mengeksekusi file `.sql` dan `.sh` di `/docker-entrypoint-initdb.d` ketika direktori data masih kosong. Jika volume sudah berisi database, proses inisialisasi dianggap sudah selesai dan dilewati, sehingga perubahan pada init script tidak berpengaruh. Pada praktikum ini, init script berjalan pertama kali setelah `down -v` karena volume dibuat baru dan kosong. Sebaliknya, setelah `down` biasa volume tetap terisi, sehingga data `31230003` bertahan.

**2. Apa risiko menaruh password database pada docker-compose.yml?**

File Compose biasanya disimpan di repository, sehingga password ikut tersebar ke siapa pun yang bisa membaca repository tersebut, termasuk riwayat commit lama. Modul juga melarang credential berada di Dockerfile, image layer, atau repository. Pada praktikum ini sudah mengurangi risikonya dengan memindahkan nilai ke `.env` yang masuk `.gitignore`, tetapi `.env` tetap plaintext. Bahkan `docker compose config` mencetak password pgAdmin apa adanya. Untuk produksi, password sebaiknya dipasang sebagai secret berbentuk file saat runtime atau dikelola secret manager, dan dirotasi secara berkala.

**3. Bagaimana cara membuktikan backup dapat dipulihkan?**

Dengan benar-benar me-restore-nya, bukan hanya memeriksa bahwa file dump ada. Langkah di praktikum ini: verifikasi checksum (OK), restore ke database terpisah `labdb_restore_test`, hitung baris (`total_students = 3`), lalu bandingkan isi (`31230001`, `31230002`, `31230003`) dengan database sumber. Bukti yang kuat juga mencakup pencatatan versi PostgreSQL dan idealnya restore ke instance terpisah, serta pengukuran waktu pemulihan.

**4. Apa bedanya logical backup pg_dump dan backup filesystem volume mentah?**

`pg_dump` adalah logical backup: ia membaca database lewat PostgreSQL dan menghasilkan berkas yang berisi definisi dan data, yang bisa dipulihkan dengan `pg_restore`. Sedangkan backup volume mentah menyalin berkas data PostgreSQL apa adanya.

**5. Apa dampak docker compose down -v terhadap database?**

Opsi `-v` menghapus named volume yang dideklarasikan di Compose, sehingga `pg-data` dan `pgadmin-data` hilang bersama seluruh isinya. Pada percobaan praktikum keduanya tampak Removed; setelah `up -d`, database dibuat ulang dari nol oleh init script.

---

> **Catatan penulis:** AI digunakan untuk meng-enhance teks pada percobaan praktikum serta membuat peta konsep beserta penjelasannya. Seluruh output dari AI sudah di-cross check.
