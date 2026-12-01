# LAPORAN MATA KULIAH WORKSHOP DEVOPS
## BAB 7 — Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana

**Adrian Sondang Irawan**
NRP. 3126640029

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc

Program Studi Sarjana Terapan Teknik Informatika
Departemen Teknik Informatika dan Komputer
Politeknik Elektronika Negeri Surabaya
2026

> **Catatan konversi:** Laporan Bab 7 belum tersedia dalam bentuk PDF/DOCX. Isi laporan ini disusun dari pembangunan stack monitoring pada `docker-lab/bab-7` dan riwayat pengerjaan soal demonstrasi (Paket A, soal 13 & 17). **Seluruh gambar masih berupa placeholder** — screenshot asli belum diambil, jadi setiap `GAMBAR PERLU DILENGKAPI` di bawah harus Anda isi dari layar saat menjalankan lab. Lihat ringkasan aset di akhir.

---

## Pendahuluan

Monitoring menjawab pertanyaan "apa yang sedang terjadi pada sistem" melalui angka time-series, sedangkan logging (Bab 6) menjawab "mengapa hal itu terjadi" melalui event. Keduanya saling melengkapi. Bab 7 membangun stack monitoring resource berbasis Prometheus sebagai scraper dan basis data time-series, Node Exporter untuk metrik host, cAdvisor untuk metrik container, dan Grafana untuk visualisasi.

Prometheus memakai model pull: server melakukan scrape endpoint `/metrics` dari tiap target secara berkala sesuai `scrape_interval`. Setiap sample disimpan dengan timestamp dan label, lalu dapat dianalisis dengan PromQL (misalnya `rate`, `avg`, `histogram_quantile`). Grafana tidak menyimpan metrik utama; ia meng-query data source seperti Prometheus untuk dashboard dan alert.

Praktikum ini bertujuan menjalankan empat komponen monitoring sebagai satu stack Docker Compose, memverifikasi bahwa seluruh target berhasil di-scrape (`up = 1`), serta memahami batas metrik `up`: status target yang UP membuktikan endpoint metrik terjangkau, bukan membuktikan fungsi bisnis aplikasi sehat. Bagian evaluasi membahas makna `up` dan bagaimana golden signals melengkapinya.

| Komponen | Fungsi | Image | Port |
| --- | --- | --- | --- |
| Prometheus | Scrape metrics dan simpan time-series | `prom/prometheus:v3.14.0` | `127.0.0.1:9090` (UI) |
| Grafana | Dashboard dan visualisasi | `grafana/grafana:13.1.4` | `127.0.0.1:3000` (UI) |
| Node Exporter | Metrik host: CPU, RAM, disk, network | `prom/node-exporter:v1.12.1` | internal `:9100` |
| cAdvisor | Metrik container Docker | `ghcr.io/google/cadvisor:v0.60.5` | internal `:8080` |

## Percobaan Praktikum

### 1. Membangun stack monitoring dari cheatsheet

Stack dibangun di `docker-lab/bab-7` mengikuti `materi/cheatsheets/bab-07-cs.md`, terdiri atas 13 berkas: `compose.yaml`, `prometheus.yml` beserta dua berkas rules (recording + alert) dan satu berkas test, provisioning Grafana dengan satu dashboard, serta dua skrip (`verify-stack.sh`, `connect-bab6.sh`) dan `.env`.

Berkas `compose.yaml` mendefinisikan empat service inti pada satu network `bab7-monitoring-net`, ditambah satu service opsional `load-generator` di belakang profil `load`:

- **prometheus** mem-publish UI ke `127.0.0.1:9090`, memuat `prometheus.yml` dan folder `rules` secara read-only, serta menyimpan TSDB di volume `prom-data` dengan retensi 7 hari.
- **grafana** mem-publish UI ke `127.0.0.1:3000`, memakai akun admin dari `.env` (`GF_SECURITY_ADMIN_USER`/`GF_SECURITY_ADMIN_PASSWORD`), menonaktifkan sign-up dan akses anonim, serta memuat provisioning dan dashboard read-only.
- **node-exporter** mengekspos metrik host dengan `--path.rootfs=/host` dan bind `/:/host:ro`, berjalan `read_only` dengan `no-new-privileges`.
- **cadvisor** mengekspos metrik container, dengan akses read-only ke `/`, `/var/run`, `/sys`, dan `/var/lib/docker`.
- **load-generator** (profil `load`) adalah container alpine yang membakar CPU (`while :; do :; done`) dengan batas `cpus: 0.50`, dipakai untuk mendemonstrasikan saturation pada bagian evaluasi.

Konfigurasi scrape pada `prometheus.yml` mendaftarkan tiga job (`prometheus`, `node-exporter`, `cadvisor`) dengan `scrape_interval` 15 detik dan `scrape_timeout` 10 detik. Exporter diakses lewat nama service pada network internal Compose; hanya UI Prometheus dan Grafana yang dipublikasikan ke host.

![GAMBAR PERLU DILENGKAPI — isi compose.yaml dan prometheus.yml stack Bab 7](assets/bab-07-gambar-01-placeholder.png)

### 2. Validasi konfigurasi dan menjalankan stack

Sebelum dijalankan, konfigurasi divalidasi: `docker compose config` memeriksa YAML, provisioning Grafana (JSON) diperiksa, dan `promtool check config` serta `promtool check rules` memeriksa konfigurasi Prometheus beserta recording/alert rules. Seluruh pemeriksaan `promtool` berstatus SUCCESS.

Stack dijalankan dengan `docker compose up -d`. Prometheus dan cAdvisor naik lebih dulu, lalu Grafana dan node-exporter.

```bash
PROJ="/mnt/d/01_Engineering/Development - Link/Repositories/Education/D4/Workshop DevOps"
cd "$PROJ/docker-lab/bab-7"
docker compose up -d
docker compose ps
```

![GAMBAR PERLU DILENGKAPI — hasil docker compose up -d dan docker compose ps (empat service Up)](assets/bab-07-gambar-02-placeholder.png)

> **Kendala yang muncul (node-exporter gagal start di WSL).** Pada percobaan awal (mengikuti cheatsheet apa adanya), node-exporter gagal start dengan pesan `path / is mounted on / but it is not a shared or slave mount` karena bind `/:/host:ro,rslave`. Mount `rslave` menuntut root mount berstatus shared, yang tidak dijamin pada WSL 2. Perbaikannya: bind diubah menjadi `/:/host:ro` biasa. Dampak untuk praktikum nol — soal hanya membutuhkan target `up`, dan sesuai catatan cheatsheet, pada Docker Desktop/WSL yang teramati memang VM Linux Docker, bukan host Windows native. Bind pada `compose.yaml` versi repo saat ini sudah `/:/host:ro`.

### 3. Verifikasi target dan kesehatan stack

Setelah stack berjalan dan Prometheus sempat men-scrape (± 20 detik), status target diperiksa lewat halaman Targets atau API, lalu `verify-stack.sh` dijalankan.

```bash
curl -fsS http://127.0.0.1:9090/api/v1/targets      # atau buka http://127.0.0.1:9090/targets
./scripts/verify-stack.sh
```

Skrip `verify-stack.sh` menunggu Prometheus (`/-/ready`) dan Grafana (`/api/health`) siap, menghitung target `"health":"up"` (lulus bila ≥ 3 dan tidak ada yang down), memvalidasi empat ekspresi PromQL (`up`, `instance:node_cpu_utilisation:ratio_rate5m`, `instance:node_memory_utilisation:ratio`, `container_memory_working_set_bytes`), lalu menjalankan `promtool check config` dan `promtool check rules`. Hasilnya seluruhnya `[PASS]`: Prometheus dan Grafana ready, tiga target up, semua PromQL valid, dan konfigurasi serta rules SUCCESS.

![GAMBAR PERLU DILENGKAPI — halaman Status → Targets Prometheus: tiga target UP](assets/bab-07-gambar-03-placeholder.png)

![GAMBAR PERLU DILENGKAPI — hasil ./scripts/verify-stack.sh dengan deretan [PASS]](assets/bab-07-gambar-04-placeholder.png)

Status akhir stack:

| Service | Status | Port |
| --- | --- | --- |
| prometheus | Up | `127.0.0.1:9090` |
| grafana | Up | `127.0.0.1:3000` |
| node-exporter | Up | internal `:9100` |
| cadvisor | Up (healthy) | internal `:8080` |

### 4. Demonstrasi: target UP tetapi pengguna terdampak (saturation)

Lab Bab 7 tidak memuat aplikasi yang mengekspos metrik HTTP bisnis (hanya node-exporter dan cAdvisor), sehingga bukti nyata di layar memakai metrik **saturation**. Service `load-generator` (profil `load`) dinyalakan untuk membebani CPU, sementara ketiga target tetap UP.

```bash
cd "$PROJ/docker-lab/bab-7"
# 1. Buktikan semua target tetap UP
curl -fsS http://127.0.0.1:9090/api/v1/targets
# 2. Nyalakan beban
docker compose --profile load up -d load-generator
```

Di UI Prometheus (`http://127.0.0.1:9090/graph`) atau Grafana, query berikut menunjukkan grafik naik sementara target tetap UP:

```promql
topk(5, container:cpu_usage_cores:rate1m)
```

```promql
instance:node_cpu_utilisation:ratio_rate5m * 100
```

Setelah demonstrasi, beban dihentikan:

```bash
docker compose --profile load stop load-generator
docker compose --profile load rm -f load-generator
```

![GAMBAR PERLU DILENGKAPI — grafik CPU container/host naik saat load-generator aktif, target tetap UP](assets/bab-07-gambar-05-placeholder.png)

## Analisis Praktikum

Praktikum berhasil membangun stack monitoring empat komponen dan membuktikannya lewat `verify-stack.sh`: Prometheus dan Grafana ready, tiga target up tanpa target down, empat ekspresi PromQL valid, serta `promtool` SUCCESS untuk config dan rules. Keberhasilan ini dibuktikan oleh output skrip dan halaman Targets, bukan sekadar status container `Up`.

Masalah teknis yang muncul adalah node-exporter gagal start karena opsi mount `rslave` pada bind root di lingkungan WSL. Diagnosis dilakukan dengan membaca pesan error (`path / ... is not a shared or slave mount`) dan mengenali bahwa propagasi `rslave` menuntut root mount shared yang tidak dijamin pada WSL. Perbaikan paling kecil dan aman adalah mengganti `rslave` menjadi `ro` biasa; metrik host dari VM Linux Docker tetap terekspos dan kebutuhan praktikum terpenuhi. Selain itu, pada percobaan awal `docker compose up -d` sempat terhenti (exit 1) tepat setelah node-exporter gagal, sehingga Grafana belum sempat dibuat; Grafana dinyalakan ulang sesudah node-exporter diperbaiki, lalu keempat service berjalan.

Dari sisi keamanan dan operasional, stack sudah menerapkan beberapa kontrol: UI Prometheus dan Grafana hanya dipublikasikan ke `127.0.0.1` (tidak terbuka ke LAN), endpoint exporter tidak dipublikasikan ke host sehingga hanya diakses Prometheus lewat network internal, Grafana menonaktifkan akses anonim dan sign-up dengan credential dari `.env`, serta tiga service berjalan `read_only` dengan `no-new-privileges`. Catatan: cAdvisor berjalan `privileged: true` karena membutuhkan akses ke cgroup dan runtime Docker — ini wajar untuk lab, tetapi di produksi aksesnya perlu dibatasi dan endpoint monitoring dilindungi autentikasi/TLS.

## Evaluasi & Latihan Mandiri

**Soal 13 — Status target dan makna `up`.**

Metrik `up` dibuat otomatis oleh Prometheus untuk setiap target pada setiap scrape. `up = 1` berarti pada scrape terakhir Prometheus **berhasil menghubungi endpoint `/metrics`** target itu dan menerima balasan yang dapat diparse. `up = 0` berarti scrape gagal — target tidak terjangkau, timeout, atau balasan tidak dapat diparse.

Hal penting yang perlu ditegaskan adalah batasnya: `up = 1` hanya membuktikan **endpoint metrik hidup dan terjangkau**, bukan membuktikan aplikasinya benar secara fungsi bisnis. Endpoint exporter pada lab ini tidak dipublikasikan ke host; Prometheus mengaksesnya lewat network internal Compose, sedangkan `127.0.0.1` hanya untuk UI Prometheus (9090) dan Grafana (3000).

**Pertanyaan lanjutan — sebutkan satu kondisi ketika semua target UP tetapi pengguna terdampak, dan metrik apa yang menunjukkannya.**

Contoh: sebuah aplikasi tetap membalas scrape `/metrics` (sehingga `up = 1`), tetapi endpoint bisnisnya membalas HTTP 5xx atau memiliki latency sangat tinggi, misalnya karena database di belakangnya lambat. Semua target tetap UP karena exporter/endpoint metriknya sehat, padahal pengguna gagal atau lambat dilayani.

Metrik yang menunjukkannya adalah golden signals, bukan `up`:

- **Errors** — `rate(http_requests_total{status=~"5.."}[5m])` naik, atau rasio error terhadap total request.
- **Latency** — `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))` melonjak.
- **Saturation** — `instance:node_cpu_utilisation:ratio_rate5m` atau memori mendekati batas (metrik ini tersedia pada lab dan didemonstrasikan dengan `load-generator`).

Intinya, pemantauan harus berorientasi layanan (latency, traffic, errors, saturation) dan dihubungkan ke SLO, bukan berhenti pada `up`. Pada lab ini, metrik error/latency HTTP bersifat konseptual karena tidak ada aplikasi bisnis yang mengekspos metrik tersebut; bukti nyata di layar diperlihatkan lewat saturation CPU dengan `load-generator`, sementara ketiga target tetap UP.

**Soal 17 — Negative test / alert firing (tidak dikerjakan pada sesi ini).**

Soal 17 (pengujian negatif sampai alert berstatus `firing`) termasuk Paket A tetapi tidak dipilih untuk didemonstrasikan karena menuntut penantian ≥ 75 detik sampai kondisi `for` pada alert rule terpenuhi, sehingga rawan gagal saat direkam. Secara konsep, alert rule pada `rules/alert-rules.yml` berubah state `pending → firing` setelah kondisi bertahan selama durasi `for`; buktinya adalah perubahan state pada halaman Alerts Prometheus dan notifikasi, bukan sekadar keberadaan rule. Bila dikerjakan, pengujian dilakukan dengan failure injection terkendali (misalnya menghentikan satu target sehingga `up == 0`, atau membebani resource) lalu mengamati alert menjadi `firing`.
