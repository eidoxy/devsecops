# LAPORAN MATA KULIAH WORKSHOP DEVOPS
## BAB 6 — Centralized Logging dengan Fluent Bit dan PostgreSQL

**Adrian Sondang Irawan**
NRP. 3126640029

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc

Program Studi Sarjana Terapan Teknik Informatika
Departemen Teknik Informatika dan Komputer
Politeknik Elektronika Negeri Surabaya
2026

> **Catatan konversi:** Screenshot pada laporan asli disematkan tanpa label "Gambar N" dan tanpa keterangan. Keterangan gambar di bawah ini **disimpulkan dari narasi di sekitarnya** dan ditempatkan menurut halaman kemunculannya di PDF; harap verifikasi kecocokan tiap gambar. Lihat ringkasan aset di akhir untuk daftar yang perlu diperiksa.

---

## Pendahuluan

Bab 6 membahas centralized logging, yaitu cara mengumpulkan log dari banyak container ke satu tempat agar mudah dicari, dianalisis, dan diaudit. Container sering dibuat dan dihapus dengan cepat. Jika log hanya tersimpan di dalam container, bukti kejadian ikut hilang ketika container hilang. Karena itu, materi memindahkan log ke satu penyimpanan terpusat.

Alur yang dipakai pada bab ini terdiri atas tiga bagian. Container menulis log ke stdout dan stderr. Docker fluentd logging driver meneruskan log tersebut ke Fluent Bit, yaitu collector yang ringan. Fluent Bit lalu menyimpannya ke PostgreSQL dalam kolom JSONB sehingga isi log dapat dicari dengan SQL. Materi juga mengingatkan bahwa database relasional belum tentu cocok untuk log berukuran sangat besar. Untuk produksi, materi menyebut Loki, OpenSearch, dan ClickHouse sebagai pilihan yang perlu dievaluasi.

Praktikum dibagi menjadi dua bagian. Bagian pertama mengikuti cheatsheet: membangun pipeline dari awal dengan Docker Compose yang berisi PostgreSQL, Fluent Bit, dan tiga container generator log, lalu menguji buffering saat PostgreSQL dihentikan sementara. Bagian kedua memakai paket project PMB DevSecOps Lab (README dan SCENARIO), yaitu aplikasi Penerimaan Mahasiswa Baru dengan enam service: `registration-api`, `auth-service`, `verification-worker`, `app-db`, `fluent-bit`, dan `log-db`. Pada bagian ini praktikan berperan sebagai tim operasi dan keamanan yang harus menemukan penyebab pendaftaran yang gagal berdasarkan log terpusat, bukan berdasarkan status container. Skenarionya terdiri atas empat tahap: baseline (A), failure injection (B), recovery (C), dan resilience logging (D).

Pendahuluan ini merangkum materi dalam dua peta konsep:

1. Peta konsep jalur log dari container sampai PostgreSQL.
2. Peta konsep log sebagai evidence.

### 1. Peta Konsep Jalur Log dari Container sampai PostgreSQL

![Peta Konsep 1 — jalur log dari container sampai PostgreSQL (diagram)](assets/bab-06-gambar-01.png)

**Sumber log.** Pusat peta konsep ini adalah log yang ditulis container ke stdout dan stderr. Materi menyarankan pola ini karena aplikasi tidak perlu tahu ke mana log akhirnya dikirim. Pemisahan tersebut membawa konsekuensi: harus ada keputusan tentang apa yang terjadi bila tujuan log lambat atau tidak tersedia, apakah record ditahan, dibuang, atau membuat aplikasi tertahan.

**Docker logging driver.** Yang mengirim log ke Fluent Bit adalah Docker Engine, bukan container. Karena itu, `fluentd-address` menunjuk port yang dipublikasikan di host (`127.0.0.1:24224`), bukan nama service Compose (cheatsheet). Opsi `fluentd-async: "true"` membuat Docker menyambung di latar belakang sehingga container tetap bisa berjalan walaupun collector belum siap. Buffer di sisi Docker terbatas dan berbeda dari buffer milik Fluent Bit.

**Fluent Bit.** Pipeline Fluent Bit terdiri atas input, parser, filter, buffer, dan output (materi). Pada lab ini dipakai input `forward` yang menerima log dari Docker, buffer di disk (`storage.type filesystem`), serta dua output: `pgsql` ke PostgreSQL dan `stdout` untuk pengamatan. Fluent Bit juga membuka endpoint HTTP di port 2020 untuk `/api/v1/health` dan `/api/v1/metrics`. Materi menyebut metrik seperti jumlah record masuk, retry, dan record yang dibuang sebagai bukti bahwa pipeline sehat.

**PostgreSQL.** Setiap log disimpan sebagai satu baris dengan tiga kolom: `tag` (asal log), `time` (waktu record), dan `data` (isi lengkap dalam JSONB). Cheatsheet mengoreksi contoh di materi: plugin PostgreSQL Fluent Bit tidak memakai `Schema` dan `Timestamp_Key`, sehingga schema `logs` dipilih lewat `search_path` milik akun Fluent Bit. Indeks pada `time`, `tag`, dan indeks GIN pada `data` mempercepat pencarian, sedangkan view `recent_logs` menampilkan log terbaru.

**Keandalan.** Materi membedakan buffer memori (cepat, tetapi hilang bila proses berhenti) dan buffer disk (lebih tahan, tetapi dapat memenuhi filesystem). Retry tanpa batas dapat menjadi loop tak berujung, sedangkan retry yang terlalu sedikit membuat data dibuang. Cheatsheet menegaskan bahwa uji pemulihan pada skala lab bukan bukti pengiriman exactly-once: retry dapat menghasilkan duplikat, sedangkan buffer penuh atau proses yang dihentikan paksa tetap dapat menyebabkan kehilangan event.

Secara singkat, peta konsep ini menunjukkan satu jalur searah dari container ke tabel `logs.fluentbit`. Setiap perpindahan menambah titik yang bisa gagal, sehingga keandalan harus dibuktikan lewat metrik dan query, bukan hanya lewat adanya satu baris log.

### 2. Peta Konsep Log sebagai Evidence

![Peta Konsep 2 — log sebagai evidence (diagram)](assets/bab-06-gambar-02.png)

**Struktur event.** Materi menyarankan structured logging dengan field yang konsisten: waktu dalam UTC, severity, service, jenis event, request_id, dan hasil. Pada aplikasi PMB setiap event ditulis sebagai satu baris JSON. JSON yang valid saja belum cukup: nama field, satuan, dan zona waktu harus seragam.

**Korelasi.** Correlation ID memungkinkan satu transaksi ditelusuri melalui banyak service. Materi menegaskan bahwa nilai dari client tidak boleh langsung dianggap tepercaya untuk audit tanpa validasi. Menurut README, setiap respons aplikasi PMB membawa header `X-Request-ID`, nilainya disimpan pada transaksi, dan ikut tercatat pada event log.

**Minimisasi data.** Hanya field yang diperlukan yang disimpan. Secret, token, password, session identifier, dan data pribadi tidak boleh dicatat secara default. Redaction sebaiknya dilakukan sedekat mungkin dengan sumber log, lalu diverifikasi lagi di collector (materi). README menyatakan bahwa hasil pengumpulan evidence tidak memuat nama dan email.

**Retensi dan akses.** Menyimpan semua log tanpa batas menambah biaya dan risiko privasi, tetapi menghapus terlalu cepat menghilangkan bukti insiden. Materi menyarankan akses analyst yang read-only, pemisahan credential penulis dan pembaca, serta kebijakan retensi yang eksplisit.

**Integritas dan forensik.** Adanya baris di database belum menjamin integritas log. Untuk kebutuhan forensik, ekspor log disertai rentang waktu, query, zona waktu, dan checksum supaya analisis dapat diulang (materi). Skrip `collect-evidence.sh` pada project mengikuti gagasan ini dengan menyimpan checksum konfigurasi.

**Pengujian dan batasnya.** Materi mendefinisikan PASS sebagai kondisi ketika field penting dapat dicari, waktu konsisten, secret tidak muncul, dan kegagalan pengiriman terlihat lewat metrik atau log internal. Penilaiannya meliputi completeness, timeliness, correctness, dan confidentiality. Hasil dari satu kali percobaan pada data sintetis tidak boleh dibaca sebagai jaminan.

Secara singkat, peta konsep ini menunjukkan bahwa log yang baik adalah data yang dirancang: strukturnya, isinya, siapa yang boleh membacanya, berapa lama disimpan, dan bagaimana keasliannya dibuktikan. Log yang baik bukan sekadar tumpukan teks dari stdout.

## Percobaan Praktikum

### 1. Membuat direktori awal bab 6

Perintah `mkdir -p ./docker-lab/bab-6` lalu `cd` membuat dan masuk ke direktori kerja Bab 6, dan `pwd` memastikan lokasinya. Direktori berada di `/mnt/d/.../Workshop DevOps/docker-lab/bab-6`, yaitu drive D Windows yang diakses dari WSL 2. Cheatsheet menyarankan `~/docker-lab/bab-6` di filesystem Linux agar bind mount lebih konsisten.

### 2. Membuat folder, file awal, dan mengisi initial file-nya

Perintah `mkdir -p {init,fluent-bit,queries,scripts}` membuat empat subdirektori sesuai struktur pada cheatsheet. File `.env.example` berisi lima variabel: nama database (`POSTGRES_DB`), akun admin PostgreSQL, dan akun khusus Fluent Bit beserta password sintetisnya. File ini disalin menjadi `.env` lalu diberi `chmod 600` supaya, pada sistem Linux biasa, hanya pemilik yang dapat membacanya. Cheatsheet menegaskan bahwa nilai ini hanya untuk laptop laboratorium dan bahwa `.env` bukan secret manager.

Hasil `ls -al` menampilkan `.env` dengan permission `-rwxrwxrwx`, padahal `chmod 600` sudah dijalankan. Artinya permission 600 tidak diterapkan pada drive Windows yang di-mount ke WSL. Pengamatan ini dipakai pada bagian analisis risiko. File `.gitignore` berisi `.env`, `*.log`, dan `reports/` supaya secret dan hasil pengujian lokal tidak ikut masuk repository.

![Pembuatan direktori kerja bab-6 dan verifikasi lokasi dengan pwd](assets/bab-06-gambar-03.png)

![Pembuatan subdirektori dan file .env.example serta .gitignore](assets/bab-06-gambar-04.png)

![Hasil ls -al: permission .env tetap -rwxrwxrwx pada drive Windows](assets/bab-06-gambar-05.png)

### 3. Membuat file compose.yaml

File `compose.yaml` mendefinisikan empat jenis service dalam satu project Compose:

1. `postgres-db` memakai `postgres:16-alpine`. Variabel lingkungan diambil dari `.env`, data disimpan di volume `pg-data`, dan folder `./init` di-mount read-only ke `/docker-entrypoint-initdb.d` agar skrip inisialisasi dijalankan saat database pertama kali dibuat. Healthcheck `pg_isready` berjalan setiap 5 detik sehingga service lain dapat menunggu sampai database benar-benar siap. Port database tidak dipublikasikan ke host.
2. `fluent-bit` memakai image `fluent/fluent-bit:4.2.8` dengan konfigurasi di-mount read-only dan volume `flb-storage` untuk buffer di disk. Port 24224 (penerima log) dan 2020 (monitoring) dipublikasikan hanya ke `127.0.0.1`. Service ini baru dijalankan setelah `postgres-db` berstatus sehat (`condition: service_healthy`).
3. `generator-auth`, `generator-api`, dan `generator-worker` memakai `alpine:3.20`. Masing-masing mencetak 20 baris JSON, satu baris per detik, dengan severity INFO, WARN, dan ERROR. Dengan begitu tersedia tiga sumber log dengan tingkat keparahan berbeda untuk pengujian.

Bagian `logging` pada generator memakai driver `fluentd` dengan `fluentd-address: "127.0.0.1:24224"`, `fluentd-async: "true"`, dan `tag: "docker.{{.Name}}"`. Karena driver dijalankan oleh Docker Engine, alamatnya adalah port yang dipublikasikan di host, bukan nama service Compose. Penulisan `$$` pada perintah generator adalah cara Compose mengirim tanda `$` apa adanya ke shell di dalam container. Hanya `postgres-db` dan `fluent-bit` yang dihubungkan ke network `logging-net`.

![Isi file compose.yaml (services postgres-db, fluent-bit, dan generator)](assets/bab-06-gambar-06.png)

### 4. Membuat file inisialisasi logging di folder init

Skrip `01-init-logging.sh` dijalankan otomatis oleh image PostgreSQL pada saat data directory masih kosong. Cheatsheet mencatat konsekuensinya: bila skrip diedit sesudah volume terbentuk, perubahan tidak dijalankan lagi kecuali volume dibuat ulang. Isi skrip:

1. Membuat role `fluentbit_user` bila belum ada. Nama dan password diambil dari variabel lingkungan, dan perintahnya dibuat dengan `format()` agar nama dan nilai diberi tanda kutip dengan benar.
2. Membuat schema `logs` dan tabel `logs.fluentbit` dengan kolom `tag` (TEXT), `time` (TIMESTAMP tanpa zona waktu), dan `data` (JSONB). Ketiga kolom sesuai kontrak plugin PostgreSQL Fluent Bit yang dijelaskan cheatsheet. Bentuk ini berbeda dari contoh di materi yang masih memakai kolom `id` dan VARCHAR.
3. Membuat tiga indeks: pada `time` (urut menurun), pada `tag`, dan indeks GIN pada `data` untuk pencarian di dalam JSONB.
4. Membuat view `logs.recent_logs` yang menampilkan 100 log terbaru dengan nama container tanpa karakter `/`, sumber (stdout atau stderr), dan pratinjau 200 karakter dari isi log.
5. Mengatur `search_path` role Fluent Bit ke `logs, public` supaya plugin menemukan tabel `fluentbit` tanpa parameter `Schema`, lalu memberi hak USAGE dan CREATE pada schema, SELECT dan INSERT pada tabel, serta SELECT pada view.

Hak CREATE pada schema diberikan karena plugin dapat membuat tabel sendiri. Cheatsheet menyarankan agar pada produksi proses pembuatan tabel dipisahkan dari akun yang menulis log.

![Isi skrip init/01-init-logging.sh (pembuatan role, schema, tabel, indeks, view, grant)](assets/bab-06-gambar-07.png)

### 5. Membuat file fluent-bit.conf

File `fluent-bit.conf` terdiri atas satu bagian SERVICE, satu INPUT, dan dua OUTPUT:

- **SERVICE:** `Flush 1` mengirim data setiap satu detik. `storage.path` menunjuk `/var/log/flb-storage` (volume `flb-storage`), `storage.checksum on` memeriksa keutuhan chunk di disk, dan `HTTP_Server On` pada port 2020 membuka endpoint monitoring.
- **INPUT forward:** mendengarkan `0.0.0.0:24224` di dalam container. `storage.type filesystem` menyimpan chunk di disk, sedangkan `Mem_Buf_Limit 10M` membatasi memori yang dipakai input.
- **OUTPUT pgsql:** menulis ke `postgres-db:5432`, tabel `fluentbit`. User, password, dan nama database dibaca dari variabel lingkungan (`${FLUENTBIT_DB_USER}` dan seterusnya) sehingga tidak ditulis langsung di berkas konfigurasi. `storage.total_limit_size 256M` membatasi antrean di disk untuk output ini.
- **OUTPUT stdout:** mencetak setiap record dalam format `json_lines` sebagai jalur observasi tambahan.

Dibandingkan contoh di materi, konfigurasi ini tidak memakai `Schema` dan `Timestamp_Key`, memakai `Flush 1` (bukan 5), dan menambahkan buffer filesystem serta monitoring. Perubahan tersebut sesuai koreksi pada cheatsheet. Cheatsheet juga mengingatkan bahwa output `stdout` dapat menambah volume log internal pada sistem yang sibuk.

![Isi file fluent-bit/fluent-bit.conf (SERVICE, INPUT forward, OUTPUT pgsql dan stdout)](assets/bab-06-gambar-08.png)

### 6. Membuat file analysis.sql

File `analysis.sql` berisi lima query analisis dan satu contoh retensi yang masih dikomentari:

1. Jumlah event beserta waktu event pertama dan terakhir.
2. Jumlah event per `tag` untuk melihat sumber log.
3. Metadata dari Docker logging driver (nama container, sumber, pratinjau log) pada 15 log terbaru.
4. Pencarian event dengan severity ERROR pada teks JSON yang masih berada di field `log`.
5. Jumlah log per menit untuk mengamati laju ingest.

Contoh perintah `DELETE` untuk retensi tujuh hari sengaja dibiarkan sebagai komentar karena penghapusan data harus ditinjau lebih dulu. Isi log aplikasi masih berupa teks JSON di dalam `data.log`, sehingga query nomor 4 memakai pencarian teks (`ILIKE`) dan belum membaca field severity secara terstruktur.

![Isi file queries/analysis.sql (lima query analisis)](assets/bab-06-gambar-09.png)

### 7. Membuat file generate-logs.sh

Skrip `generate-logs.sh` mengotomatiskan penyiapan pipeline. Langkahnya: memeriksa bahwa `.env` ada, menjalankan `postgres-db` dan `fluent-bit`, lalu memeriksa `http://127.0.0.1:2020/api/v1/health` sampai 30 kali (jeda 2 detik) sebelum menjalankan ketiga generator dengan `--force-recreate`. Dengan menunggu endpoint kesehatan terlebih dahulu, generator tidak mulai mengirim log sebelum collector siap.

![Isi skrip scripts/generate-logs.sh](assets/bab-06-gambar-10.png)

### 8. Membuat file test-buffering.sh

Skrip `test-buffering.sh` menguji perilaku buffer. Skrip membaca `.env`, menghitung jumlah baris `logs.fluentbit` sebelum pengujian, menghentikan `postgres-db`, menjalankan ulang ketiga generator, lalu menunggu 25 detik. Setelah itu PostgreSQL dijalankan kembali, skrip menunggu `pg_isready` (maksimal 30 kali), kemudian membandingkan jumlah baris sampai bertambah (maksimal 60 kali). Hasil PASS berarti jumlah baris bertambah setelah database pulih.

![Isi skrip scripts/test-buffering.sh](assets/bab-06-gambar-11.png)

### 9. Hasil direktorinya

Perintah `tree -aL 2` menampilkan struktur akhir: `.env`, `.env.example`, `.gitignore`, `compose.yaml`, serta folder `fluent-bit`, `init`, `queries`, dan `scripts` yang masing-masing berisi berkas yang dibuat. Totalnya 5 direktori dan 9 berkas.

![Struktur akhir direktori bab-6 dari tree -aL 2](assets/bab-06-gambar-12.png)

### 10. Memberi izin eksekusi

Perintah `chmod +x` memberi izin eksekusi pada skrip inisialisasi dan dua skrip uji. Perintah `bash -n` memeriksa sintaks tanpa menjalankan skrip, dan tidak adanya keluaran berarti sintaksnya valid. `ls -l` menampilkan ukuran masing-masing skrip (1701, 685, dan 1429 byte). Semua berkas tampil dengan permission `-rwxrwxrwx`, konsisten dengan pengamatan sebelumnya pada drive Windows.

![chmod +x dan bash -n pada skrip, serta ls -l ukuran skrip](assets/bab-06-gambar-13.png)

### 11. Memvalidasi berkas

Validasi dilakukan dalam dua tahap. Pertama, `docker compose config --quiet` memeriksa YAML dan interpolasi variabel tanpa mencetak hasilnya, dan tidak adanya keluaran berarti konfigurasi valid. Kedua, `docker compose run --rm --no-deps fluent-bit --dry-run --config=...` menguji konfigurasi Fluent Bit tanpa menjalankan seluruh stack. Compose terlebih dahulu membuat volume `bab-6_pg-data`, `bab-6_flb-storage`, dan network `bab-6_logging-net`, lalu menarik image `fluent/fluent-bit:4.2.8`. Hasil akhirnya `configuration test is successful`, jadi image versi ini mengenali opsi `--dry-run` dan konfigurasi tidak memakai opsi yang tidak didukung.

![docker compose config --quiet tanpa keluaran (valid)](assets/bab-06-gambar-14.png)

![docker compose run --dry-run Fluent Bit: configuration test is successful](assets/bab-06-gambar-15.png)

### 12. Memeriksa status container apakah sudah berjalan

Perintah `docker compose up -d postgres-db fluent-bit` menjalankan dua service. PostgreSQL berstatus Healthy dalam 5,9 detik dan Fluent Bit Started. Pada `docker ps`, `fluent-bit` memetakan `127.0.0.1:2020->2020/tcp` dan `127.0.0.1:24224->24224/tcp`, sedangkan `postgres-db` hanya `5432/tcp` tanpa panah sehingga tidak dipublikasikan ke host. Ini memenuhi kriteria verifikasi nomor 8 pada cheatsheet.

`docker ps` juga menampilkan `bab-5-postgres-db-1` yang masih berjalan dari praktikum Bab 5 dan memakai `127.0.0.1:5432`. Hal ini menunjukkan beberapa lab dapat berjalan bersamaan di komputer yang sama, dan menjadi relevan pada bagian skenario ketika dua lab memakai port yang sama.

![docker compose up dan docker ps: fluent-bit publish port, postgres-db internal](assets/bab-06-gambar-16.png)

### 13. Menghasilkan log dan mengeceknya

Setelah `generate-logs.sh` selesai, praktikan menunggu 25 detik. `docker compose ps --all` kemudian menampilkan ketiga generator berstatus `Exited (0)`. Status ini normal karena setiap generator hanya mencetak 20 baris lalu selesai, sebagaimana dijelaskan cheatsheet. `postgres-db` tetap healthy dan `fluent-bit` tetap Up.

![Menjalankan generate-logs.sh dan docker compose ps --all (generator Exited 0)](assets/bab-06-gambar-17.png)

![Status container setelah generator selesai](assets/bab-06-gambar-18.png)

### 14. Memeriksa monitoring Fluent Bit

Dua endpoint monitoring Fluent Bit diuji dengan curl. `/api/v1/health` mengembalikan JSON yang memuat versi 4.2.8 dan edisi Community. `/api/v1/metrics` menampilkan statistik pipeline: input `forward.0` menerima 60 record (14.233 byte), output `pgsql.0` memproses 60 record dengan `errors`, `retries`, `retries_failed`, dan `dropped_records` bernilai 0, dan output `stdout.1` juga memproses 60 record. Angka 60 sesuai dengan tiga generator yang masing-masing mencetak 20 baris. Metrik ini menunjukkan tidak ada record yang dibuang dan tidak ada retry pada kondisi normal, dan menjadi pembanding untuk pengujian gangguan.

![curl /api/v1/health dan /api/v1/metrics Fluent Bit](assets/bab-06-gambar-19.png)

![JSON health dan metrics Fluent Bit (tampilan terstruktur di browser)](assets/bab-06-gambar-20.png)

![JSON metrics Fluent Bit di browser: 60 record, dropped_records 0](assets/bab-06-gambar-21.png)

### 15. Memverifikasi record PostgreSQL

Query pada `analysis.sql` dijalankan lewat `docker compose exec -T postgres-db psql ... < queries/analysis.sql` setelah variabel `.env` dimuat. Hasilnya: total 60 event, event pertama pukul 17:11:33 dan terakhir pukul 17:11:53 (rentang 20 detik, sesuai satu baris per detik). Distribusi per tag menunjukkan tiga sumber yang masing-masing 20 record, yaitu `docker.bab-6-generator-api-1`, `docker.bab-6-generator-auth-1`, dan `docker.bab-6-generator-worker-1`. Query pencarian severity ERROR menghasilkan 20 baris yang semuanya berasal dari `generator-worker`, dan ringkasan per menit menunjukkan seluruh 60 record berada pada menit 17:11. Waktu eksekusi setiap query hanya beberapa milidetik karena datanya kecil. Hasil ini memenuhi kriteria cheatsheet: tiga tag generator terlihat dan field log terisi.

![Hasil menjalankan analysis.sql: 60 event, distribusi per tag, severity ERROR](assets/bab-06-gambar-22.png)

### 16. Menguji buffering dan pemulihan

Pengujian buffering dimulai dengan `./scripts/test-buffering.sh`. Skrip mencatat jumlah awal 60 record, menghentikan `postgres-db` (Stopped), lalu membuat ulang ketiga generator dan menampilkan pesan bahwa PostgreSQL berhenti selama 25 detik. Tangkapan layar berhenti sebelum skrip selesai, sehingga hasil akhirnya (jumlah record sesudah pemulihan dan status PASS) tidak terlihat.

Satu hal perlu dicatat dari output tersebut. Pada daftar up 5/5, `bab-6-postgres-db-1` muncul kembali dengan status Healthy (5,7 detik). Penulis menduga Compose menyalakan lagi PostgreSQL saat membuat ulang generator, karena generator bergantung pada `fluent-bit` yang bergantung pada `postgres-db`. Bila dugaan ini benar, database tidak benar-benar mati selama 25 detik, dan pengujian ini kurang menggambarkan gangguan yang sesungguhnya. Pada skenario PMB Tahap D, database log dihentikan dengan `docker compose stop log-db` tanpa menjalankan ulang service lain, supaya kondisi gangguan terjaga.

![Menjalankan test-buffering.sh: postgres-db Stopped lalu up 5/5 Healthy](assets/bab-06-gambar-23.png)

## Percobaan Skenario Awal Program PMB

### 1. Quick Start

Bagian ini mengikuti README project. `setup.sh` membuat `.env` dengan credential acak dan mencetak akun login laboratorium (student). `validate.sh` memeriksa skrip Bash, melakukan kompilasi Python, memastikan `compose.yaml` dapat dibaca dan memuat enam service, menjalankan tiga unit test, lalu memvalidasi Compose. Pesan `Can't list 'tests'` muncul kemungkinan karena folder `tests` berada di dalam `app/`, bukan di root project. Validasi tetap berlanjut dan seluruh pemeriksaan berstatus PASS.

Tiga unit test yang lulus adalah `test_invalid_request_id_is_replaced`, `test_sensitive_fields_are_redacted`, dan `test_valid_request_id_is_preserved`. Ketiganya menguji kontrol yang dibahas di materi: request ID yang tidak valid diganti, request ID yang valid dipertahankan, dan field sensitif disamarkan.

Setelah stack dijalankan, `docker compose ps` menampilkan enam service. `app-db`, `auth-service`, `log-db`, dan `registration-api` berstatus healthy. `fluent-bit` dan `verification-worker` hanya Up karena tidak memiliki healthcheck. Kolom PORTS pada hasil awal tidak menampilkan pemetaan ke host, dan hal ini menjadi masalah pada langkah berikutnya: `curl` ke `127.0.0.1:8080` gagal padahal `docker compose ps` menuliskan healthy.

Solusinya menghapus semua service dari `bab-06` dan `bab-06-cs` yang container-nya masih berjalan dari praktikum sebelumnya.

![setup.sh membuat .env dan mencetak akun lab; validate.sh PASS](assets/bab-06-gambar-24.png)

![docker compose ps: enam service, sebagian healthy, PORTS belum terpetakan](assets/bab-06-gambar-25.png)

Gejalanya: `curl` ke `http://127.0.0.1:8080/healthz` gagal dengan pesan `(7) Failed to connect`, padahal semua container berstatus healthy. Status healthy berasal dari healthcheck yang dijalankan dari dalam container, sehingga tidak membuktikan port dapat diakses dari host. Petunjuk pertama ada pada kolom PORTS: `registration-api` hanya menampilkan `8080-8081/tcp` dan `fluent-bit` hanya `2020/tcp, 24224/tcp`, tanpa pemetaan `127.0.0.1:...->...`. Artinya port belum dipublikasikan ke host.

Praktikan menghentikan dan menghapus service dari praktikum Bab 6 sebelumnya (`bab-06` dan `bab-06-cs`) yang masih berjalan. Lab cheatsheet mempublikasikan `127.0.0.1:2020` dan `127.0.0.1:24224`, sama dengan project PMB, sehingga kedua lab tidak dapat berjalan bersamaan. Setelah stack lama dihapus dan stack PMB dijalankan ulang, `docker compose ps` menampilkan `127.0.0.1:8080->8080/tcp` pada `registration-api` serta `127.0.0.1:2020->2020/tcp` dan `127.0.0.1:24224->24224/tcp` pada `fluent-bit`. `curl` ke `/healthz` mengembalikan `{"service":"registration-api","status":"ok"}`, dan endpoint kesehatan Fluent Bit juga merespons.

![Setelah stack lama dihapus: PORTS terpetakan dan /healthz mengembalikan ok](assets/bab-06-gambar-26.png)

![curl /healthz dan health Fluent Bit merespons setelah konflik port diatasi](assets/bab-06-gambar-27.png)

### 2. Skenario 1 — Alur Normal

`./scripts/demo-normal.sh` menjalankan satu alur normal. Skrip menunggu portal siap (`healthz`), mengatur mode ke `none`, lalu melakukan login, mengambil token CSRF, dan mengirim formulir pendaftaran berisi data sintetis. Skrip mencetak request ID dari header `X-Request-ID`, yaitu `REQ-e041d90d9b1949089538169656856f1a`, menunggu 5 detik, lalu membaca tabel `registrations`. Hasilnya VERIFIED dengan attempt 1 dan tanpa `failure_code`, sesuai alur yang diharapkan README: `login_success`, `registration_submitted`, `verification_started`, lalu `verification_completed`.

![demo-normal.sh: alur normal berakhir VERIFIED attempt 1](assets/bab-06-gambar-28.png)

### 3. Skenario 2 — Timeout Dependency

`./scripts/demo-incident.sh` mengatur mode ke `timeout`, mengirim pendaftaran baru (`REQ-c55e3d864d0b4a0e91b11c6acfcb8499`), menunggu 8 detik, lalu membaca statusnya. Hasilnya FAILED dengan attempt 3 dan `failure_code` `VERIFY-TIMEOUT`. README menyatakan bahwa mode `timeout` adalah simulasi timeout dependency yang deterministik dan bukan pengganti chaos testing.

Transaksi ini memiliki `public_id` `80d0ea27-f2bd-47f4-9786-34f6e37b6f25`, yaitu UUID transaksi, yang berbeda dari request ID. Perbedaan kedua pengenal ini penting pada langkah berikutnya.

![demo-incident.sh: mode timeout, transaksi FAILED attempt 3 VERIFY-TIMEOUT](assets/bab-06-gambar-29.png)

![public_id transaksi berbeda dari request ID](assets/bab-06-gambar-30.png)

### 4. Menelusuri Request ID

Pada percobaan awal, `investigated_request_id` keliru diisi dengan `public_id` `80d0ea27-f2bd-47f4-9786-34f6e37b6f25`, bukan request ID berformat `REQ-...`.

![Percobaan menelusuri dengan request ID yang keliru (public_id)](assets/bab-06-gambar-31.png)

![Query incident-analysis.sql dijalankan ke log-db](assets/bab-06-gambar-32.png)

![Hasil query kronologi 0 baris karena nilai yang dibandingkan adalah public_id](assets/bab-06-gambar-33.png)

Langkah ini menelusuri transaksi melalui database aplikasi dan log terpusat. Query pertama menampilkan isi tabel `registrations` dari yang terbaru: satu transaksi FAILED (`VERIFY-TIMEOUT`, attempt 3) dan satu VERIFIED (attempt 1). Selanjutnya `queries/incident-analysis.sql` dijalankan ke `log-db`. Hasilnya:

![Isi tabel registrations dan hasil incident-analysis.sql](assets/bab-06-gambar-34.png)

1. **Jumlah event per tag:** `registration-api` 536, `auth-service` 259, dan `verification-worker` 8. Ketiga service muncul, sehingga kriteria centralized log terpenuhi. Jumlah event `registration-api` dan `auth-service` jauh lebih besar daripada worker, padahal baru dua transaksi dibuat.
2. **Event WARN dan ERROR:** `verification-worker` WARN 3 dan ERROR 1, serta `registration-api` WARN 1. Tiga WARN dan satu ERROR dari worker cocok dengan tiga retry dan satu timeout pada insiden. WARN dari `registration-api` tidak dianalisis lebih lanjut, kemungkinan berasal dari respons HTTP berstatus 400 ke atas.
3. **Query nomor 4 (kronologi satu transaksi) menghasilkan 0 baris.** Pada tangkapan layar, nilai `investigated_request_id` diisi `80d0ea27-f2bd-47f4-9786-34f6e37b6f25` (dengan spasi di akhir). Nilai itu adalah `public_id`, bukan `request_id`, padahal query membandingkan field `request_id` di log yang berformat `REQ-...`. Karena itu tidak ada baris yang cocok. Nilai yang benar adalah `REQ-c55e3d864d0b4a0e91b11c6acfcb8499`. Kronologi yang benar disusun pada Tahap B.
4. **Laju ingest per menit** berada pada kisaran 34 sampai 38 event pada menit biasa, lalu naik menjadi 51 (19:36) dan 56 (19:38) pada menit ketika demo normal dan demo insiden dijalankan. Level dasar sekitar 36 event per menit muncul tanpa ada transaksi. Kemungkinan besar sumbernya healthcheck setiap 5 detik pada `registration-api` dan `auth-service`.

### 5. Pengujian Pipeline

`./scripts/verify.sh` memeriksa status container, endpoint kesehatan Fluent Bit dan portal, jumlah pendaftaran (2) dan jumlah record log (856), kemudian mencari pola kata sensitif di log (`password`, `authorization`, `bearer`, `cookie`, `session_secret`, dan `api_key`). Skrip berakhir `[PASS]` dengan pesan bahwa pemeriksaan secret bersih. Pemeriksaan ini berbasis pola teks, sehingga hanya membuktikan pola tersebut tidak ditemukan, bukan ketiadaan semua jenis kebocoran.

![verify.sh: status, jumlah pendaftaran dan log, pemeriksaan secret [PASS]](assets/bab-06-gambar-35.png)

### 6. Evidence

`./scripts/collect-evidence.sh` membuat folder `reports/` yang menurut README berisi status container, metrik Fluent Bit, status transaksi tanpa nama dan email, hasil `incident-analysis.sql`, serta checksum SHA-256 konfigurasi. File `.env` tidak disertakan. Skrip berakhir `[PASS]`. Isi berkas hasilnya tidak ditampilkan pada tangkapan layar.

![collect-evidence.sh membuat folder reports/ dan berakhir [PASS]](assets/bab-06-gambar-36.png)

## Percobaan Skenario (docs/SCENARIO.md)

Bagian ini mengerjakan skenario pengajaran pada `docs/SCENARIO.md`. Narasinya: portal PMB menerima keluhan bahwa beberapa pendaftaran berhenti pada status PROCESSING, padahal semua container masih hidup. Praktikan berperan sebagai tim operasi dan keamanan yang harus membuktikan apakah autentikasi, API, database transaksi, atau worker menjadi sumber gangguan, berdasarkan event pada centralized log dan bukan berdasarkan status container. Tahapnya adalah A (baseline), B (failure injection), C (recovery), dan D (resilience logging).

Sebelum itu, disusun shortcut terlebih dahulu. Agar perintah tidak panjang, praktikan membuat tiga fungsi pintasan di sesi Bash. `set -a; source .env; set +a` memuat variabel `.env` ke lingkungan shell. `logdb` membuka psql di container `log-db`, dan `appdb` membuka psql di container `app-db`. Fungsi `kronologi` menerima satu request ID, lalu menampilkan seluruh event yang mengandung ID itu secara berurutan: waktu, service, severity, nama event, attempt, dan kode galat. Isi JSON pada kolom `log` dibuka dengan `::jsonb` supaya field-nya tampil sebagai kolom.

![Shortcut fungsi Bash: logdb, appdb, dan kronologi](assets/bab-06-gambar-37.png)

### 1. Tahap A — Baseline

Mode dikembalikan ke `none` (updated_at 19:48:12 UTC), lalu `demo-normal.sh` menghasilkan transaksi dengan request ID `REQ-f2db7cbe05e84b008ad359a95fa31dbe` (RID_A) berstatus VERIFIED dengan attempt 1.

![Tahap A: mode none, transaksi RID_A VERIFIED attempt 1](assets/bab-06-gambar-38.png)

![Kronologi RID_A: empat event tanpa WARN atau ERROR](assets/bab-06-gambar-39.png)

Kronologi RID_A terdiri atas empat event: `registration_submitted` dan `http_request` dari `registration-api` pada 19:48:25 (keduanya INFO), `verification_started` dari `verification-worker` pada 19:48:26, dan `verification_completed` dengan attempt 1 pada 19:48:27. Tidak ada WARN atau ERROR. Waktu penyelesaian baseline dihitung dari event pertama sampai terakhir: mulai 19:48:25, selesai 19:48:27, durasi 2 detik. Nilai ini hanya akurat sampai satuan detik karena kolom `time` ditampilkan tanpa pecahan detik, sehingga waktu sebenarnya dapat berbeda sekitar satu detik.

Event login berada pada request ID yang berbeda. Query `login_success` menampilkan tiga kejadian (19:36:38, 19:38:31, dan 19:48:25), sesuai tiga kali login oleh skrip demo. Request ID login terbaru, `REQ-afca5bdbb79041168838810e08431c2a`, tidak sama dengan RID_A, karena request ID dibuat per request HTTP: login dan pendaftaran adalah dua request. Karena itu, event login pada transaksi ini dicocokkan lewat kedekatan waktu (19:48:25), bukan lewat request ID yang sama.

Baseline yang dicatat adalah urutan empat event di atas, durasi sekitar 2 detik, dan tidak ada event WARN atau ERROR.

### 2. Tahap B — Failure Injection

Mode diubah ke `timeout` (updated_at 20:13:57 UTC), dan `demo-incident.sh` menghasilkan transaksi RID_B = `REQ-8d9ff5231e934668a956de0cdfb219f5` yang berakhir FAILED, attempt 3, `VERIFY-TIMEOUT` (public_id `f34fe550-6d39-418b-a7ec-555b4cb4c5b8`). Diagnosis dilakukan dengan urutan berikut:

![Tahap B: mode timeout, kronologi RID_B dan inventori event](assets/bab-06-gambar-40.png)

1. **Database transaksi.** Tabel `registrations` berisi lima baris. Selain dua transaksi VERIFIED, ada tiga transaksi FAILED dengan `VERIFY-TIMEOUT`, yaitu RID_B, `REQ-c55e3d...` (demo README), dan `REQ-d350699f...`. Transaksi terakhir ini diduga berasal dari percobaan timeout sebelumnya, karena `updated_at`-nya (20:13:07) lebih awal daripada perubahan mode yang tercatat pada 20:13:57.
2. **Service pertama yang menghasilkan WARN atau ERROR.** Query WARN/ERROR untuk 30 menit terakhir menampilkan baris pertama dari `verification-worker`: tiga `verification_retry` (WARN) pada 20:13:06 sampai 20:13:07, disusul `dependency_timeout` (ERROR) pada 20:13:07, lalu `verification_retry` berikutnya pada 20:14:01 yang berasal dari RID_B. Pada seluruh baris yang terlihat, hanya `verification-worker` yang menghasilkan WARN atau ERROR. Baris 20:13:06 sampai 20:13:07 berasal dari transaksi `REQ-d350...`, bukan RID_B.
3. **Menyingkirkan komponen lain.** Inventori event 30 menit terakhir terpotong pada tangkapan layar. Hanya empat baris pertama yang terlihat, diurutkan menurut service lalu nama event. `auth-service` hanya mencatat `login_success` (3 kali), `registration-api` hanya `http_request` (379) dan `registration_submitted` (3), serta `verification-worker` mencatat `dependency_timeout` (2). Pada baris yang terlihat tidak ada `login_failed` dan tidak ada galat database dari API. Database transaksi juga tetap dapat ditulis, terbukti dari status transaksi yang berhasil diubah menjadi FAILED. Jadi autentikasi, API, dan database transaksi bekerja, dan kegagalan terjadi pada tahap verifikasi oleh worker.
4. **Dampak pada transaksi.** Transaksi terdampak berakhir FAILED dengan `VERIFY-TIMEOUT`. Pengguna tidak mendapat hasil verifikasi, padahal portal tetap merespons dan semua container tetap Up.

Inventori yang sama memperlihatkan 379 event `http_request` dibandingkan dengan 3 pendaftaran, sehingga sebagian besar log berasal dari lalu lintas rutin.

### 3. Tahap C — Recovery

Mode dikembalikan ke `none` (updated_at 20:16:00 UTC), dan `demo-normal.sh` menghasilkan transaksi baru RID_C = `REQ-8e57e52d49584f11bef07dfab31e9882` berstatus VERIFIED, attempt 1. Pembacaan seluruh tabel `registrations` menunjukkan enam baris. Dua transaksi FAILED dari mode timeout tetap FAILED dengan `updated_at` tidak berubah (20:13:07 dan 20:14:05), begitu pula transaksi FAILED pada 19:38:34. Transaksi baru VERIFIED pada 20:16:09.

![Tahap C: mode none, RID_C VERIFIED; transaksi FAILED lama tidak berubah](assets/bab-06-gambar-41.png)

Transaksi lama tidak berubah otomatis karena perubahan mode hanya memengaruhi transaksi yang diproses sesudahnya. FAILED adalah status akhir, dan README menyatakan bahwa pendaftaran FAILED sengaja tidak diproses ulang otomatis. Sistem ini tidak memiliki penjadwal yang mengembalikan transaksi gagal ke antrean. Usulan strategi:

1. **Retry terkontrol.** Jumlah percobaan dibatasi, jeda antar percobaan makin lama (backoff) dengan sedikit acakan agar tidak serentak, dan retry hanya untuk kegagalan sementara seperti timeout. Pada insiden, jeda retry terlihat tetap sekitar 1 detik tanpa backoff. Pemrosesan ulang harus aman diulang (idempotent), misalnya memakai `public_id` sebagai kunci.
2. **Pengantrean ulang oleh operator.** Transaksi FAILED dikembalikan ke SUBMITTED hanya melalui prosedur yang mencatat siapa, kapan, dan alasannya, dengan batas jumlah percobaan.
3. **Dead-letter queue.** Transaksi yang tetap gagal setelah batas percobaan dipindahkan ke antrean khusus untuk ditinjau manusia. Antrean ini perlu alarm, runbook, dan alat untuk memproses ulang, serta tidak menggandakan data pribadi.
4. **Pemulihan PROCESSING yang menggantung.** Bila worker mati di tengah proses, status transaksi tidak berubah lagi. Mekanisme lease atau heartbeat dapat mengembalikan transaksi yang terlalu lama PROCESSING. Hal ini sesuai dengan keluhan awal skenario.

### 4. Tahap D — Resilience Logging

![Tahap D: kondisi awal jumlah baris logs.fluentbit dan metrik Fluent Bit](assets/bab-06-gambar-42.png)

![Tahap D: docker compose stop log-db dan transaksi RID_D VERIFIED](assets/bab-06-gambar-43.png)

![Tahap D: perbandingan log Fluent Bit (4) vs logs.fluentbit (0)](assets/bab-06-gambar-44.png)

![Tahap D: interpretasi retry/drop pada output pgsql](assets/bab-06-gambar-45.png)

![Tahap D: catatan at-least-once dan belum terbuktinya exactly-once](assets/bab-06-gambar-46.png)

Tahap D menguji ketahanan pipeline logging ketika `log-db` berhenti. Penjelasan berikut mengikuti tangkapan layar yang ada.

**Kondisi awal.** Jumlah baris `logs.fluentbit` adalah 2041. Metrik Fluent Bit mencatat 2044 record pada input `forward.0` dan output `pgsql.0` (621.475 byte), dengan `errors`, `retries`, `retries_failed`, dan `dropped_records` bernilai 0. Selisih 3 record antara hitungan baris dan metrik kemungkinan karena log baru masuk di antara dua perintah tersebut. Volume buffer `pmb-lab_fluent-bit-buffer` terdaftar pada `docker volume ls`.

**Gangguan.** `docker compose stop log-db` menghentikan container (Exited (0)), sedangkan `fluent-bit`, `registration-api`, `auth-service`, dan `verification-worker` tetap berjalan. Transaksi baru dibuat dengan `demo-normal.sh` dan berstatus VERIFIED (RID_D = `REQ-332c4ad2fbe54a58a505361c1a3051c0`). Jadi gangguan pada penyimpanan log tidak menghentikan layanan bisnis, karena `app-db` dan `log-db` terpisah.

**Perbandingan.** `docker compose logs fluent-bit | grep -c "$RID_D"` menghasilkan 4. Artinya Fluent Bit menerima empat baris log yang memuat RID_D, sama dengan jumlah event satu transaksi normal pada Tahap A. Namun `SELECT count(*) ... LIKE '%$RID_D%'` pada `logs.fluentbit` menghasilkan 0, dan kronologi `$RID_D` mengembalikan 0 baris. Fungsi `logdb` menjalankan psql di dalam container `log-db`, jadi perintah itu hanya dapat berhasil bila `log-db` sedang berjalan. Karena itu `log-db` sudah dinyalakan kembali saat pengecekan, dan keempat event tersebut belum ada di database.

**Interpretasi sementara.** Ada dua kemungkinan: record masih menunggu giliran retry, atau record sudah dibuang. Dokumentasi resmi Fluent Bit menyebut `Retry_Limit` bernilai 1 secara default, artinya chunk dibuang setelah satu kali retry yang gagal. Konfigurasi project tidak mengatur `Retry_Limit`, sehingga kemungkinan kedua masuk akal untuk gangguan yang berlangsung lebih dari beberapa detik. Dugaan ini perlu dibuktikan dengan metrik `retries_failed` dan `dropped_records` serta log `[error]` dari Fluent Bit. Bila terbukti, perbaikannya adalah menambahkan `Retry_Limit no_limits` pada output pgsql lalu mengulang Tahap D. Perubahan ini mengubah checksum `fluent-bit.conf` dan harus dicatat.

**Mengapa belum membuktikan exactly-once.** Fluent Bit bekerja dengan prinsip at-least-once. Jika INSERT sudah tersimpan tetapi respons gagal diterima, chunk dikirim ulang dan menghasilkan duplikat. Sebaliknya, data dapat hilang bila batas retry habis, antrean 256 MB penuh, atau proses mati sebelum data dikirim. Tabel `logs.fluentbit` juga tidak memiliki kunci unik atau `event_id`. Karena itu, kenaikan jumlah record setelah database pulih hanya menunjukkan backlog terkirim pada percobaan itu, bukan jaminan setiap event tersimpan tepat satu kali.

![Tahap D: ringkasan akhir perbandingan penerimaan vs penyimpanan log](assets/bab-06-gambar-47.png)

![Tahap D: metrik akhir Fluent Bit setelah pemulihan log-db](assets/bab-06-gambar-48.png)

## Analisis Praktikum

### 1. Masalah yang muncul dan cara diagnosanya

Masalah utama adalah portal tidak dapat diakses dari host: `curl http://127.0.0.1:8080/healthz` gagal dengan `Failed to connect`, padahal `docker compose ps` menampilkan seluruh container healthy.

Diagnosis dilakukan bertahap. Pertama, status healthy hanya menunjukkan pemeriksaan di dalam container lulus, sehingga masalah dicari pada jalur dari host ke container. Kedua, kolom PORTS tidak menampilkan pemetaan `127.0.0.1:...->...` untuk `registration-api` dan `fluent-bit`, jadi port memang belum terbuka ke host. Ketiga, lab cheatsheet yang dikerjakan sebelumnya memakai port host yang sama (2020 dan 24224) dan masih berjalan. Praktikan menghentikan dan menghapus service dari praktikum sebelumnya (`bab-06` dan `bab-06-cs`), menjalankan ulang stack PMB, lalu memeriksa ulang kolom PORTS dan `curl`. Setelah itu pemetaan port muncul dan `healthz` mengembalikan ok.

Pelajarannya, status container yang sehat tidak membuktikan layanan dapat dipakai, dan lab yang memakai port tetap yang sama harus dihentikan sebelum lab berikutnya dijalankan. Penyebab khusus port 8080 tidak diperiksa langsung dengan `docker ps`.

Masalah kedua lebih kecil. Query kronologi pada `incident-analysis.sql` menghasilkan 0 baris. Penyebabnya terlihat setelah nilai `investigated_request_id` dibandingkan dengan kolom `request_id` pada tabel `registrations`: yang diisi adalah `public_id`, bukan `request_id`. Setelah memakai request ID berformat `REQ-...`, kronologi dapat disusun (lihat Tahap A dan B).

### 2. Risiko keamanan atau operasional yang relevan

Risiko berikut berasal dari pengamatan pada praktikum ini:

a. **Permission berkas tidak berlaku di drive Windows.** `chmod 600 .env` sudah dijalankan, tetapi `ls -al` tetap menampilkan `-rwxrwxrwx`. Berkas `.env` berisi password database dan session secret, sehingga siapa pun yang dapat membaca drive tersebut dapat membacanya. Credential juga diteruskan lewat environment Compose sehingga terlihat melalui inspeksi container, dan README menyebut batasan ini.

b. **Log dapat hilang tanpa diketahui aplikasi.** Pada Tahap D, empat event RID_D diterima Fluent Bit tetapi belum ada di database, sementara aplikasi tetap menjawab VERIFIED. Risiko lain adalah batas antrean 256 MB yang membuang chunk tertua, buffer sisi Docker yang terbatas, dan duplikasi akibat retry.

c. **Log didominasi event rutin.** Dalam 30 menit tercatat 379 event `http_request` dibandingkan 3 pendaftaran, dan ada level dasar sekitar 36 event per menit tanpa transaksi. Event rutin memperbesar penyimpanan, memperlambat query, dan mengaburkan sinyal penting.

d. **Resolusi waktu rendah.** Kolom `time` tampil sampai detik, sehingga urutan event dalam detik yang sama sulit dibedakan (misalnya `registration_submitted` dan `http_request` pada 19:48:25). Waktu juga dalam UTC sehingga perlu dikonversi (WIB = UTC+7) saat dikorelasikan dengan kejadian nyata.

e. **Status container tidak mencerminkan kondisi bisnis.** Semua container tetap Up saat insiden. `verification-worker` bahkan tidak memiliki healthcheck, dan transaksi yang terhenti di tengah proses tidak punya mekanisme pemulihan.

f. **Titik gagal tunggal dan konflik port.** Satu Fluent Bit dan satu `log-db` melayani seluruh service. Port tetap 24224 dan 2020 membuat dua lab tidak dapat berjalan bersamaan, seperti terbukti pada masalah port.

g. **Hak akses yang luas.** Akun Fluent Bit diberi hak CREATE pada schema `logs`, query analisis dijalankan memakai akun admin log database (`LOG_DB_ADMIN_USER`) dan bukan akun read-only, serta tidak ada TLS antarkomponen karena jaringan dianggap terisolasi (README).

h. **Pengujian buffering pada lab cheatsheet kurang meyakinkan.** Skrip menjalankan ulang generator dengan `docker compose up`, dan output menunjukkan `postgres-db` kembali Healthy, sehingga database kemungkinan tidak mati selama 25 detik penuh.

### 3. Rekomendasi perbaikan untuk production-like environment

a. Atur retry dan penanganan kegagalan secara eksplisit: `Retry_Limit` sesuai kebutuhan, antrean khusus untuk record yang ditolak bila tersedia, dan alarm dari metrik `retries`, `retries_failed`, dan `dropped_records`.
b. Tambahkan `event_id` unik pada setiap event dan gunakan penyimpanan yang dapat menolak duplikat, sehingga duplikasi akibat retry dapat dideteksi dan dihapus.
c. Kurangi event rutin: jangan catat atau lakukan sampling pada healthcheck, dan ubah isi `data.log` menjadi kolom terstruktur melalui parser Fluent Bit agar query tidak perlu membuka JSON dari teks.
d. Simpan project di filesystem Linux (misalnya `~/`) agar permission berlaku, simpan credential di secret manager, dan pisahkan akun penulis, akun pembaca (read-only), dan akun pembuat tabel.
e. Aktifkan TLS dan autentikasi pada jalur Forward dan PostgreSQL, serta batasi akses ke endpoint monitoring port 2020.
f. Tambahkan healthcheck atau metrik bisnis untuk worker (misalnya rasio verifikasi sukses), mekanisme pemulihan PROCESSING, retry terkontrol, dan dead-letter queue pada transaksi.
g. Tetapkan retensi dan partisi tabel log, dan evaluasi Loki, OpenSearch, atau ClickHouse bila volume bertambah.
h. Buat pengujian gangguan yang menjaga `log-db` tetap mati selama durasi tertentu tanpa menjalankan ulang service yang bergantung padanya, dan catat hasilnya bersama versi Docker, Docker Compose, serta checksum konfigurasi.
i. Jangan menjalankan dua lab dengan port yang sama. Hentikan stack lama dan periksa dengan `docker ps` sebelum memulai lab berikutnya.

### 4. Jawaban Pertanyaan Analitis Skenario pada File PMB

**1. Mengapa status container Up tidak membuktikan fungsi bisnis sehat?** Status Up atau healthy hanya menyatakan proses berjalan dan healthcheck sederhana lulus. Pada Tahap B semua container tetap Up sementara pendaftaran berakhir FAILED. `verification-worker`, yang menjadi sumber gangguan, bahkan tidak memiliki healthcheck (tampil Up tanpa healthy pada `docker compose ps`). Fungsi bisnis hanya terbukti lewat status transaksi dan event log.

**2. Apa perbedaan event time, waktu penerimaan collector, dan waktu penyimpanan database?** Event time adalah field timestamp di dalam JSON yang diisi aplikasi saat event terjadi (UTC, dengan milidetik). Waktu penerimaan collector diwakili kolom `time`, yang menurut materi adalah timestamp log diterima collector. Waktu penyimpanan database adalah saat baris benar-benar masuk ke tabel, dan tabel ini tidak memiliki kolom untuk waktu tersebut. Perbedaan terbesar akan terlihat pada backlog: log yang tertahan saat `log-db` mati masuk jauh sesudah waktu kejadiannya, sementara `time` tetap mendekati waktu kejadian.

**3. Mengapa nama dan email tidak dimasukkan ke structured log?** Nama dan email adalah data pribadi. Log disalin, dicadangkan, dan dibaca banyak pihak dalam waktu lama, serta sulit dihapus secara selektif. Materi menyatakan bahwa secret, token, password, session identifier, dan data pribadi tidak boleh dicatat secara default. Aplikasi PMB menjaga hal ini dengan menyamarkan field sensitif (unit test `test_sensitive_fields_are_redacted` lulus) dan mencatat referensi pengguna, bukan identitasnya.

**4. Apa risiko penggunaan request_id dari client tanpa validasi?** Materi menyatakan nilai dari client tidak boleh dianggap tepercaya untuk audit tanpa validasi. Tanpa validasi, client dapat memalsukan atau menyalin ID transaksi lain sehingga kronologi bercampur, memakai ID yang terlalu panjang atau berisi karakter aneh yang dapat merusak parser (log injection), atau membuat ID yang bertabrakan. Aplikasi PMB mengganti ID yang formatnya tidak valid (`test_invalid_request_id_is_replaced`), tetapi mempertahankan ID yang formatnya valid (`test_valid_request_id_is_preserved`). Jadi keasliannya tetap belum terjamin. Perbaikannya: server membuat ID sendiri dan menyimpan ID dari client sebagai field terpisah.

**5. Apa yang terjadi bila buffer Fluent Bit mencapai batas 256 MB?** Konfigurasi memakai `storage.total_limit_size 256M` pada output pgsql. Menurut dokumentasi Fluent Bit, ketika batas ini tercapai chunk tertua dibuang untuk memberi tempat bagi data baru. Akibatnya event paling lama hilang, padahal bisa jadi itu bukti awal insiden. Kejadian ini harus dipantau lewat metrik `dropped_records`.

**6. Bagaimana mendeteksi duplikasi record setelah retry?** Cari baris yang isinya identik, misalnya dengan `SELECT data->>'log', count(*) FROM logs.fluentbit GROUP BY 1 HAVING count(*) > 1;` (query ini belum dijalankan pada praktikum). Cara lain adalah membandingkan jumlah record yang diterima Fluent Bit dengan yang tersimpan, seperti perbandingan 4 dan 0 pada Tahap D. Solusi permanen adalah `event_id` unik pada setiap event.

**7. Kapan PostgreSQL tidak lagi sesuai sebagai backend log utama?** Menurut materi, ketika volume event tinggi, ingest berlangsung terus-menerus, retensinya panjang, dan pencarian teks sering dilakukan. Pada lab ini saja sudah ada sekitar 36 event per menit dari healthcheck, atau sekitar 52 ribu per hari (36 × 1440), hanya dari satu stack kecil. Tabel juga memiliki tiga indeks, termasuk GIN yang menambah beban saat menulis. Pada skala yang lebih besar, materi menyebut Loki, OpenSearch, dan ClickHouse sebagai pilihan yang perlu dievaluasi.

**8. Kontrol apa yang harus ditambahkan sebelum arsitektur serupa dipakai pada produksi?** TLS dan autentikasi pada Forward dan PostgreSQL, secret manager, akun penulis dan pembaca yang terpisah, `Retry_Limit` dan penanganan record gagal yang jelas disertai alarm metrik, `event_id` untuk deduplikasi, parsing JSON ke kolom terstruktur, retensi dan partisi, integritas log (checksum atau penyimpanan yang tidak dapat diubah), sinkronisasi waktu, collector yang redundan, pemantauan bisnis untuk worker, serta penutupan output `stdout` yang tidak diperlukan.

### 5. Pernyataan Keterbatasan Pengujian

a. Pengujian memakai data dan akun sintetis di satu komputer, tanpa beban, dan setiap mode hanya dijalankan sekali atau beberapa kali, bukan sebagai pengulangan yang terukur.
b. Timeout disimulasikan oleh aplikasi (mode `timeout`), bukan dependency nyata yang gagal.
c. Kolom `time` hanya tampil sampai detik, sehingga durasi baseline 2 detik adalah perkiraan. Waktu penyimpanan ke database tidak tercatat.
d. Pada Tahap D, gangguan dilakukan satu kali dan sebagian bukti (retry, buffer, pemulihan, duplikat) belum ditampilkan lengkap pada laporan. Exactly-once tidak dibuktikan. Kehilangan data karena Fluent Bit mati paksa, disk penuh, atau antrean 256 MB penuh tidak diuji.
e. Pemeriksaan secret berbasis pola teks (`verify.sh`) dan tidak memakai nilai canary. Checksum konfigurasi dikumpulkan oleh `collect-evidence.sh`, tetapi isinya tidak ditampilkan pada laporan ini.

## Evaluasi & Latihan Mandiri

**1. Apa risiko kehilangan log ketika Fluent Bit tidak tersedia?**

Saat Fluent Bit tidak tersedia, log tidak dapat diteruskan ke penyimpanan. Pada konfigurasi lab, Docker memakai `fluentd-async: "true"` sehingga container tetap berjalan dan Docker menahan log di buffernya sendiri. Buffer ini terbatas (`fluentd-buffer-limit: "4096"` pada project PMB) dan berbeda dari buffer filesystem Fluent Bit. Cheatsheet menegaskan bahwa keduanya tidak menjamin kehilangan data mustahil terjadi. Bila buffer penuh atau gangguan berlangsung lama, log dapat hilang tanpa disadari aplikasi. Tahap D memperlihatkan hal serupa pada sisi penyimpanan: Fluent Bit menerima empat baris log, tetapi database belum memilikinya. Karena itu kehilangan log perlu dipantau lewat metrik, bukan hanya lewat pesan galat aplikasi.

**2. Mengapa structured logging lebih mudah dianalisis dibanding plain text logging?**

Structured logging menulis setiap event dengan field tetap (waktu, severity, service, event, request_id), sehingga mesin dapat menyaring dan menghitung tanpa menebak pola teks. Pada praktikum, query `ILIKE '%"severity":"ERROR"%'` di cheatsheet masih mencari potongan teks. Pada aplikasi PMB, isi log dibuka dengan `::jsonb` sehingga service, event, dan request_id menjadi kolom, dan satu transaksi dapat ditelusuri lintas service dengan satu filter. Pada plain text, pencarian bergantung pada pola teks yang rapuh terhadap perubahan format. Perlu hati-hati bahwa tidak semua baris berupa JSON, misalnya log akses gunicorn. Karena itu query PMB menyaring baris yang diawali `{` sebelum membuka JSON.

**3. Kapan PostgreSQL tidak lagi cocok sebagai log storage utama?**

Menurut materi, database relasional bukan selalu pilihan terbaik untuk volume log yang sangat besar. PostgreSQL mulai tidak sesuai ketika ingest berlangsung terus-menerus dengan laju tinggi, retensi panjang, dan pencarian teks sering dilakukan. Pada lab ini sudah terlihat bahwa sebagian besar event berasal dari healthcheck (379 `http_request` untuk 3 pendaftaran dalam 30 menit). Pada skala produksi, materi menyarankan mengevaluasi Loki, OpenSearch, ClickHouse, atau pipeline observability yang lebih mudah diskalakan. PostgreSQL tetap sesuai untuk laboratorium karena memudahkan belajar schema, query, indeks, role, dan retensi.

**4. Apa perbedaan log untuk observability dan log untuk forensik?**

Log untuk observability dipakai untuk memahami dan merawat sistem sehari-hari: mendeteksi gangguan, melihat tren, dan mencari penyebab. Datanya boleh disampling atau diringkas, retensinya relatif pendek, dan yang terpenting cepat dicari. Log untuk forensik dipakai sebagai bukti setelah insiden, sehingga harus lengkap, dapat dibuktikan keasliannya, dan tidak mudah diubah. Materi menyebut kebutuhan forensik menuntut akses perubahan yang dibatasi, audit perubahan, serta ekspor yang disertai rentang waktu, query, zona waktu, dan checksum atau penyimpanan immutable. Pada lab ini log tersimpan di PostgreSQL yang dapat diubah oleh akun admin, dan `collect-evidence.sh` baru menyimpan checksum konfigurasi. Jadi pipeline ini cukup untuk observability tetapi belum memenuhi kebutuhan forensik.

**5. Buat query SQL untuk menampilkan jumlah log per menit dalam 10 menit terakhir.**

```sql
SELECT date_trunc('minute', time) AS menit, count(*) AS total
FROM logs.fluentbit
WHERE time > now() - interval '10 minutes'
GROUP BY menit
ORDER BY menit DESC;
```

Query ini disusun dari query nomor 5 pada `analysis.sql` dengan tambahan filter 10 menit terakhir, dan belum dijalankan pada praktikum. Kolom `time` bertipe timestamp tanpa zona waktu dan berisi UTC. Database lab memakai zona UTC (terlihat dari `updated_at` yang berakhiran `+00`), sehingga perbandingan dengan `now()` konsisten.

---

> **Catatan penulis:** AI digunakan untuk meng-enhance teks pada percobaan praktikum serta membuat peta konsep beserta penjelasannya. Seluruh output dari AI sudah di-cross check.
