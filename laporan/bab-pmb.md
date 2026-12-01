# LAPORAN MATA KULIAH WORKSHOP DEVOPS
## Studi Kasus PMB — Centralized Logging pada Portal Penerimaan Mahasiswa Baru

**Adrian Sondang Irawan**
NRP. 3126640029

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc

Program Studi Sarjana Terapan Teknik Informatika
Departemen Teknik Informatika dan Komputer
Politeknik Elektronika Negeri Surabaya
2026

> **Catatan konversi:** Laporan studi kasus PMB belum tersedia dalam bentuk PDF/DOCX. Isi laporan ini disusun dari riwayat pengerjaan soal demonstrasi (Paket A, soal 21) pada lab `tugas/bab-6/pmb-devsecops-lab`. **Seluruh gambar masih berupa placeholder** — screenshot asli belum diambil; setiap `GAMBAR PERLU DILENGKAPI` harus Anda isi dari layar saat menjalankan lab. Lihat ringkasan aset di akhir.

---

## Pendahuluan

Studi kasus PMB memakai paket project **PMB DevSecOps Lab**, yaitu simulasi portal Penerimaan Mahasiswa Baru dengan enam service: `registration-api`, `auth-service`, `verification-worker`, `app-db` (database transaksi), `fluent-bit` (collector), dan `log-db` (database log terpusat). Berbeda dari lab generator pada Bab 6 (`docker-lab/bab-6`) yang memakai container alpine bertag `docker.*`, lab PMB menghasilkan event dari service aplikasi nyata dengan tag `pmb.*`.

Tujuan soal 21 adalah membuktikan **baseline transaksi normal**: dalam mode `none`, satu pendaftaran dikirim, `request_id` dicatat, lalu kronologi event untuk `request_id` tersebut ditampilkan dari centralized log, dan status akhir `VERIFIED` dibuktikan pada database transaksi. Setiap respons HTTP membawa header `X-Request-ID` yang disimpan pada transaksi (`registrations.request_id`) dan ikut tercatat pada tiap event log, sehingga berfungsi sebagai **correlation ID** untuk menelusuri satu transaksi lintas service.

Poin pembelajaran utama studi kasus ini: kesimpulan tentang kesehatan sistem harus didukung **event pada log terpusat dan data pada database transaksi**, bukan sekadar status container yang `Up`.

## Percobaan Praktikum

### 1. Menjalankan stack PMB

```bash
PROJ="/mnt/d/01_Engineering/Development - Link/Repositories/Education/D4/Workshop DevOps"
cd "$PROJ/tugas/bab-6/pmb-devsecops-lab"
docker compose up -d --build        # tunggu seluruh service healthy
set -a; source .env; set +a
```

Enam service dijalankan. `app-db`, `auth-service`, `log-db`, dan `registration-api` memiliki healthcheck (berstatus healthy); `fluent-bit` dan `verification-worker` hanya `Up` karena tidak memiliki healthcheck.

![GAMBAR PERLU DILENGKAPI — docker compose ps: enam service PMB berjalan](assets/bab-pmb-gambar-01-placeholder.png)

### 2. Mengirim satu pendaftaran (mode normal)

Skrip `demo-normal.sh` memastikan mode `none`, melakukan login, mengambil token CSRF, lalu mengirim satu formulir pendaftaran berisi data sintetis. Skrip mencetak `request_id` dari header `X-Request-ID` dan membaca status transaksi.

```bash
./scripts/demo-normal.sh
```

Output mencetak `[INFO] Request ID: <uuid>` dan status transaksi (diharapkan `VERIFIED`, attempt 1, tanpa `failure_code`), sesuai alur README: `login_success → registration_submitted → verification_started → verification_completed`.

![GAMBAR PERLU DILENGKAPI — output demo-normal.sh mencetak Request ID dan status VERIFIED](assets/bab-pmb-gambar-02-placeholder.png)

### 3. Membuktikan status akhir di database transaksi

```bash
docker compose exec -T app-db \
  psql -U "$APP_DB_ADMIN_USER" -d "$APP_DB_NAME" \
  -c "SELECT public_id, status, attempt, request_id FROM registrations ORDER BY submitted_at DESC LIMIT 3;"
```

Query menampilkan transaksi terbaru berstatus **VERIFIED** dengan `attempt` 1. `request_id` di kolom ini disalin untuk menelusuri kronologi di langkah berikutnya. Perhatikan bahwa `public_id` (UUID transaksi) berbeda dari `request_id` (berformat `REQ-...`) — keduanya tidak boleh tertukar saat query.

![GAMBAR PERLU DILENGKAPI — isi tabel registrations: status VERIFIED dan request_id](assets/bab-pmb-gambar-03-placeholder.png)

### 4. Menampilkan kronologi event dari centralized log

```bash
RID='<tempel-request_id>'
docker compose exec -T log-db \
  psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" -v rid="$RID" <<'SQL'
WITH events AS (
  SELECT time, (data->>'log')::jsonb AS e
  FROM logs.fluentbit
  WHERE tag LIKE 'pmb.%' AND left(ltrim(data->>'log'),1) = '{'
)
SELECT time,
       e->>'service'  AS service,
       e->>'event'    AS event_name,
       e->>'severity' AS severity
FROM events
WHERE e->>'request_id' = :'rid'
ORDER BY time;
SQL
```

Untuk transaksi normal, kronologi yang diharapkan adalah urutan `login_success → registration_submitted → verification_started → verification_completed`, dengan `request_id` yang sama muncul berurutan di beberapa service.

> Alternatif: file `queries/incident-analysis.sql` sudah berisi query setara (bagian 4). Edit baris `\set investigated_request_id '...'` lalu jalankan `... --file=/dev/stdin < queries/incident-analysis.sql`.

![GAMBAR PERLU DILENGKAPI — kronologi event untuk request_id (urut waktu)](assets/bab-pmb-gambar-04-placeholder.png)

## Analisis Praktikum

### 1. Masalah yang muncul: query kronologi menghasilkan 0 baris

Pada percobaan baseline, transaksi baru **berhasil** (`VERIFIED` di `app-db`), tetapi query kronologi di langkah 4 menghasilkan **0 baris** untuk `request_id` transaksi tersebut. Penelusuran langsung ke database mengungkap:

- Transaksi baru tercatat di `app-db` dengan status `VERIFIED`, tetapi `request_id`-nya **tidak ditemukan sama sekali** di `log-db`.
- Seluruh event JSON di tabel `logs.fluentbit` bertanggal **28 Oktober 2026** (data sesi lama). Pengiriman transaksi baru (24 November) **tidak menambah satu baris pun** ke tabel log — jumlah baris tetap pada ± 2515 melalui beberapa kali uji.
- Metrik Fluent Bit menunjukkan `proc_records` naik dan `errors = 0`, tetapi baris tidak bertambah di database.
- INSERT manual sebagai akun `fluentbit_writer` ke `logs.fluentbit` **berhasil**, dan `search_path` writer sudah `logs, public`. Jadi masalahnya **bukan** izin akses dan **bukan** kesalahan query.

**Kesimpulan diagnosis:** pipeline Fluent Bit → PostgreSQL pada lab PMB ini **sedang putus** untuk event transaksi baru — record yang diterima collector tidak benar-benar ter-commit ke `logs.fluentbit`, tetapi plugin output `pgsql` dalam mode non-blocking/async tetap menghitungnya sebagai "diproses" tanpa memantulkan error ke counter. Konfigurasi `fluent-bit.conf` lab PMB tidak menetapkan `Timestamp_Key`, dan event aplikasi dikirim Docker dalam amplop yang kolom waktunya tidak terpetakan, konsisten dengan INSERT yang gagal diam-diam untuk batch event aplikasi (sementara INSERT manual dengan `now()` berhasil). Data lama 28 Oktober kemungkinan berasal dari sesi ketika konfigurasi berbeda.

Query yang ditulis sudah benar; datanya memang tidak pernah sampai ke tabel untuk transaksi baru. Ini adalah **bug lingkungan lab**, bukan kesalahan penulisan query.

![GAMBAR PERLU DILENGKAPI — bukti diagnosis: count log-db tidak bertambah, max(time) tetap 28 Okt](assets/bab-pmb-gambar-05-placeholder.png)

### 2. Mengapa ini justru memperkuat poin pembelajaran

Temuan ini adalah contoh nyata mengapa pengujian logging tidak boleh berhenti pada "status transaksi `VERIFIED`". Transaksi bisa sukses di database aplikasi sementara event-nya tidak pernah mencapai centralized log. Status container yang `Up` dan status transaksi `VERIFIED` keduanya gagal mendeteksi bahwa jalur observability sebenarnya putus. Kesehatan pipeline logging hanya terbukti bila event benar-benar dapat di-query kembali dari `log-db`.

### 3. Rekomendasi

- **Untuk audit sungguhan**, event time sebaiknya ditulis eksplisit oleh aplikasi sebagai field JSON dan itulah yang diurutkan, bukan mengandalkan kolom `time` yang diisi pipeline.
- **Perbaiki pipeline** sebelum mengandalkan log terpusat: pastikan init DB memasang `search_path` writer sejak awal (reset bersih dengan `docker compose down -v` lalu `up` bila data lama boleh dihapus), dan/atau tambahkan `Timestamp_Key`/parser pada `fluent-bit.conf` agar kolom `time` terpetakan sehingga INSERT tidak gagal diam-diam.
- **Pantau kegagalan lewat metrik**, bukan hanya status: `dropped_records`, `retries_failed`, dan selisih antara record yang diterima collector dengan baris yang tersimpan di DB.

## Evaluasi & Latihan Mandiri

**Soal 21 — Baseline transaksi normal.**

Baseline transaksi normal adalah satu pendaftaran pada mode `none` yang berakhir `VERIFIED` dengan `attempt` 1, ditelusuri lewat `request_id` (correlation ID dari header `X-Request-ID`) yang muncul berurutan pada event `login_success → registration_submitted → verification_started → verification_completed` di centralized log. Kesimpulan didukung gabungan event log dan data database transaksi, bukan status container.

**Pertanyaan lanjutan — apa beda event time, waktu penerimaan collector, dan waktu penyimpanan database? Mana yang dipakai untuk kronologi?**

Ada tiga stempel waktu berbeda di sepanjang pipeline:

- **Event time** — saat aplikasi mencatat kejadian di kodenya. Paling dekat dengan peristiwa nyata.
- **Waktu penerimaan collector** — saat Fluent Bit menerima record lewat Forward. Bisa tertunda dari event time karena `fluentd-async`, buffering driver, atau antrean.
- **Waktu penyimpanan database** — saat baris benar-benar ter-INSERT ke `log-db`. Paling belakang; bisa jauh tertunda saat retry/backlog.

**Untuk kronologi dipakai event time**, karena hanya itu yang mencerminkan urutan kejadian sebenarnya di aplikasi. Dua waktu lain dipengaruhi kondisi transport dan penyimpanan sehingga urutannya bisa menyesatkan — log yang terjadi lebih dulu dapat tersimpan belakangan. Temuan pada praktikum ini memperkuat jawaban tersebut: untuk transaksi baru, **waktu penyimpanan database bahkan tidak pernah terjadi** meski event-nya sudah dibuat aplikasi, bukti nyata bahwa ketiga stempel waktu dapat sangat berbeda dan bahwa keberadaan baris di DB bukan patokan urutan kejadian.
