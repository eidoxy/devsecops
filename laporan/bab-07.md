# LAPORAN MATA KULIAH WORKSHOP DEVOPS
## BAB 7 — Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana

**Adrian Sondang Irawan**
NRP. 3126640029

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc

Program Studi Sarjana Terapan Teknik Informatika
Departemen Teknik Informatika dan Komputer
Politeknik Elektronika Negeri Surabaya
2026

> **Catatan.** AI digunakan untuk meng-*enhance* teks pada percobaan praktikum serta membuat peta konsep beserta penjelasannya. Seluruh output AI sudah di-*cross check*. Gambar pada laporan ini adalah screenshot asli hasil pengerjaan praktikum di `docker-lab/bab-7`.

---

## Pendahuluan

Monitoring menjawab pertanyaan "apa yang sedang terjadi pada sistem" melalui angka *time-series*, sedangkan logging (Bab 6) menjawab "mengapa hal itu terjadi" melalui *event* dan pesan detail. Keduanya harus digunakan bersama agar penanganan insiden tidak berhenti pada gejala. Bab 7 membangun stack monitoring resource yang memadukan empat komponen: Prometheus sebagai *scraper* sekaligus basis data *time-series*, Node Exporter untuk metrik host, cAdvisor untuk metrik container, dan Grafana untuk visualisasi.

Prometheus memakai model *pull*: server melakukan *scrape* endpoint `/metrics` dari tiap target secara berkala sesuai `scrape_interval`, lalu menyimpan tiap sample dengan timestamp dan label. PromQL memungkinkan agregasi temporal seperti `rate`, `avg`, `sum`, dan `histogram_quantile`. Kesalahan umum pemula adalah membaca counter mentah tanpa `rate`, sehingga grafik tampak naik terus tanpa merepresentasikan throughput aktual. Grafana sendiri tidak menyimpan metrik utama; ia meng-*query* data source seperti Prometheus atau PostgreSQL untuk dashboard dan alerting. Visualisasi tidak memperbaiki data yang salah, tidak lengkap, atau berlabel tak terkendali.

Satu hal yang perlu dipahami sejak awal adalah makna metrik `up`. Target yang berstatus `up = 1` hanya membuktikan endpoint metrik berhasil dikunjungi, bukan bahwa aplikasi memenuhi fungsi bisnis. Karena itu pemantauan yang baik berorientasi layanan melalui *golden signals* — *latency*, *traffic*, *errors*, dan *saturation* — dan dihubungkan ke SLO, bukan sekadar berhenti pada status target.

Praktikum ini bertujuan menjalankan empat komponen monitoring sebagai satu stack Docker Compose, memverifikasi bahwa seluruh target berhasil di-*scrape*, menguji query PromQL dasar, membuktikan alert berpindah state melalui *load test* dan *negative test*, serta mengintegrasikan log PostgreSQL Bab 6 ke Grafana.

> **Batas interpretasi lingkungan.** Pada Linux, Node Exporter dan cAdvisor mengamati resource host Linux dan container Docker. Pada Docker Desktop Windows/WSL 2, keduanya terutama mengamati mesin virtual Linux tempat Docker Engine berjalan, bukan seluruh resource native Windows. Perbedaan ini dicatat agar angka metrik tidak disalahartikan.

| Komponen | Fungsi | Image | Port |
| --- | --- | --- | --- |
| Prometheus | *Scrape* metrik dan simpan *time-series* | `prom/prometheus:v3.14.0` | `127.0.0.1:9090` (UI) |
| Grafana | Dashboard dan visualisasi | `grafana/grafana:13.1.4` | `127.0.0.1:3000` (UI) |
| Node Exporter | Metrik host: CPU, RAM, disk, network | `prom/node-exporter:v1.12.1` | internal `:9100` |
| cAdvisor | Metrik container Docker | `ghcr.io/google/cadvisor:v0.60.5` | internal `:8080` |

Endpoint exporter **tidak** dipublikasikan ke host. Prometheus mengaksesnya lewat DNS internal network Compose, sehingga hanya UI Prometheus (`9090`) dan Grafana (`3000`) yang dapat diakses dari laptop melalui `127.0.0.1`.

## Percobaan Praktikum

Stack dibangun di `docker-lab/bab-7` mengikuti cheatsheet `materi/cheatsheets/bab-07-cs.md`. Seluruh terminal menggunakan Bash pada WSL 2.

### 1. Menyiapkan direktori Bab 7

Direktori kerja dan seluruh subfoldernya dibuat sekaligus agar file konfigurasi, dashboard, skrip, dan laporan terpisah rapi.

```bash
mkdir -p ~/docker-lab/bab-7/{prometheus/rules,prometheus/tests,grafana/provisioning/datasources,grafana/provisioning/dashboards,grafana/dashboards,scripts,reports}
cd ~/docker-lab/bab-7
```

![Menyiapkan direktori Bab 7](assets/bab-07/menyiapkan%20direktori%20bab7.png)

### 2. Kotak Script 1 — `.env.example`

Berkas `.env.example` menjadi template akun admin Grafana dan credential read-only untuk integrasi opsional Bab 6. Credential bersifat sintetis; pada produksi dipakai secret manager, TLS, dan rotasi credential.

```dotenv
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=grafanaadmin123
GRAFANA_DB_USER=grafana_reader
GRAFANA_DB_PASSWORD=grafanareaderpass123
POSTGRES_DB=labdb
```

Konfigurasi lokal diaktifkan dengan menyalin ke `.env` dan membatasi izinnya:

```bash
cp .env.example .env
chmod 600 .env
```

![Kotak Script 1 — .env.example](assets/bab-07/kotak%20script%201.png)

### 3. Kotak Script 2 — `.gitignore`

`.gitignore` mencegah credential dan evidence lokal masuk ke repository.

```gitignore
.env
reports/*
!reports/.gitkeep
*.log
```

![Kotak Script 2 — .gitignore](assets/bab-07/kotak%20script%202%20gitignore.png)

### 4. Kotak Script 3 — `compose.yaml`

`compose.yaml` mendefinisikan lima service pada satu network `bab7-monitoring-net`. Image di-*pin* ke versi rilis stabil. Prometheus dan Grafana mem-*publish* UI hanya ke `127.0.0.1`; node-exporter dan cAdvisor tidak dipublikasikan ke host. Tiga service berjalan `read_only`/`no-new-privileges`, sedangkan `load-generator` berada di belakang profil `load` dengan batas `cpus: 0.50`. cAdvisor dijalankan `privileged: true` karena harus membaca metadata host dan runtime container — konfigurasi ini hanya untuk laptop lab terisolasi.

```yaml
services:
  prometheus:
    image: prom/prometheus:v3.14.0
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.path=/prometheus
      - --storage.tsdb.retention.time=7d
    ports:
      - "127.0.0.1:9090:9090"
    volumes:
      - ./prometheus:/etc/prometheus:ro
      - prom-data:/prometheus
    networks: [monitoring-net]

  grafana:
    image: grafana/grafana:13.1.4
    environment:
      GF_SECURITY_ADMIN_USER: ${GRAFANA_ADMIN_USER}
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD}
      GF_USERS_ALLOW_SIGN_UP: "false"
      GF_AUTH_ANONYMOUS_ENABLED: "false"
    ports:
      - "127.0.0.1:3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana/dashboards:/var/lib/grafana/dashboards:ro
    networks: [monitoring-net]
    depends_on: [prometheus]

  node-exporter:
    image: prom/node-exporter:v1.12.1
    command:
      - --path.rootfs=/host
    pid: host
    volumes:
      - /:/host:ro,rslave
    networks: [monitoring-net]

  cadvisor:
    image: ghcr.io/google/cadvisor:v0.60.5
    privileged: true
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker:/var/lib/docker:ro
    networks: [monitoring-net]

  load-generator:
    image: alpine:3.20
    command: ["/bin/sh", "-c", "while :; do :; done"]
    cpus: 0.50
    mem_limit: 64m
    profiles: [load]
    networks: [monitoring-net]

volumes:
  prom-data:
  grafana-data:

networks:
  monitoring-net:
    name: bab7-monitoring-net
    driver: bridge
```

![Kotak Script 3 — compose.yaml](assets/bab-07/Kotak%20script%203%20compose.png)

### 5. Menyiapkan file `prometheus/prometheus.yml`

`prometheus.yml` mengatur interval scrape, memuat dua berkas rules, serta mendaftarkan tiga job scrape yang diakses lewat nama service pada network internal. `scrape_timeout` dibuat lebih pendek daripada `scrape_interval`.

```yaml
global:
  scrape_interval: 15s
  scrape_timeout: 10s
  evaluation_interval: 15s
  external_labels:
    environment: lab
    chapter: "7"

rule_files:
  - /etc/prometheus/rules/recording-rules.yml
  - /etc/prometheus/rules/alert-rules.yml

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: [prometheus:9090]
  - job_name: node-exporter
    static_configs:
      - targets: [node-exporter:9100]
  - job_name: cadvisor
    static_configs:
      - targets: [cadvisor:8080]
```

![Kotak Script 4 — prometheus.yml](assets/bab-07/kotak%20script%204%20prometheu.png)

### 6. Menyiapkan file `prometheus/rules/recording-rules.yml`

Recording rule membuat *time series* turunan agar query dashboard tidak diulang-ulang. Nama rule menyatakan agregasi, rasio, dan jendela waktu sehingga semantiknya tidak ambigu (mis. `instance:node_cpu_utilisation:ratio_rate5m`, `container:cpu_usage_cores:rate1m`).

```yaml
groups:
  - name: bab7-resource-recording
    interval: 15s
    rules:
      - record: instance:node_cpu_utilisation:ratio_rate5m
        expr: 1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))
      - record: instance:node_memory_utilisation:ratio
        expr: 1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
      - record: container:cpu_usage_cores:rate1m
        expr: sum by (name) (rate(container_cpu_usage_seconds_total{name!=""}[1m]))
      - record: container:memory_working_set_bytes:sum
        expr: sum by (name) (container_memory_working_set_bytes{name!=""})
```

![Kotak Script 5 — recording-rules.yml](assets/bab-07/kotak%20script%205%20rules%20prometheus.png)

### 7. Menyiapkan file `prometheus/rules/alert-rules.yml`

Lima alert didefinisikan: `TargetDown` (`up == 0`, `for: 1m`), `HostHighCPU`, `HostLowAvailableMemory`, `ContainerHighCPU`, dan `PrometheusRuleEvaluationFailure`. Kondisi `for` menahan *spike* singkat agar alert tidak berisik. Threshold di sini adalah parameter eksperimen, bukan standar produksi.

```yaml
groups:
  - name: bab7-resource-alerts
    interval: 15s
    rules:
      - alert: TargetDown
        expr: up == 0
        for: 1m
        labels: { severity: warning, category: availability }
      - alert: ContainerHighCPU
        expr: container:cpu_usage_cores:rate1m > 0.30
        for: 1m
        labels: { severity: info, category: saturation }
      # ... HostHighCPU, HostLowAvailableMemory, PrometheusRuleEvaluationFailure
```

![Kotak Script 6 — alert-rules.yml](assets/bab-07/kotak%20script%206%20alert%20rules.png)

### 8. Menyiapkan file `prometheus/tests/rules.test.yml`

Unit test memeriksa logika alert `TargetDown` secara deterministik tanpa menunggu kegagalan nyata: deret `up` disuntik `1 0 0 0`, lalu pada `eval_time: 2m` alert `TargetDown` diharapkan muncul.

```yaml
rule_files:
  - /etc/prometheus/rules/alert-rules.yml
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'up{job="node-exporter",instance="node-exporter:9100"}'
        values: '1 0 0 0'
    alert_rule_test:
      - eval_time: 2m
        alertname: TargetDown
```

![Kotak Script 7 — rules.test.yml](assets/bab-07/Kotak%20script%207%20rulest%20test.png)

### 9. Menyiapkan file `grafana/provisioning/datasources/datasources.yml`

Provisioning dua data source: **Prometheus Bab 7** (default) dan **PostgreSQL Logs Bab 6** (read-only, aktif setelah prosedur integrasi di langkah berikutnya). `sslmode: disable` hanya dapat diterima pada jaringan lab lokal.

```yaml
apiVersion: 1
datasources:
  - name: Prometheus Bab 7
    uid: prometheus-bab7
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
  - name: PostgreSQL Logs Bab 6
    uid: postgres-logs-bab6
    type: postgres
    access: proxy
    url: postgres-db:5432
    user: ${GRAFANA_DB_USER}
    secureJsonData:
      password: ${GRAFANA_DB_PASSWORD}
    jsonData:
      database: ${POSTGRES_DB}
      sslmode: disable
```

![Kotak Script 8 — datasources.yml](assets/bab-07/Kotak%20script%207%20file%20datasources.png)

### 10. Menyiapkan file `grafana/provisioning/dashboards/provider.yml`

Provider dashboard menunjuk folder `/var/lib/grafana/dashboards` dan menonaktifkan *edit* lewat UI (`allowUiUpdates: false`), sehingga dashboard tetap bersumber dari JSON yang terversi.

```yaml
apiVersion: 1
providers:
  - name: DevSecOps Lab
    orgId: 1
    folder: DevSecOps Lab
    type: file
    allowUiUpdates: false
    options:
      path: /var/lib/grafana/dashboards
```

![Kotak Script 9 — provider.yml](assets/bab-07/kotak%20script%209%20provider%20yml.png)

### 11. Menyiapkan file `grafana/dashboards/bab-7-overview.json`

Dashboard **Bab 7 — Resource Monitoring** memuat lima panel yang seluruhnya memakai recording rule: *stat* jumlah target up (`sum(up)`), utilisasi CPU host, utilisasi memori host, Top 5 CPU container, dan Top 5 memori container.

```json
{
  "title": "Bab 7 — Resource Monitoring",
  "uid": "bab7-resource-monitoring",
  "refresh": "15s",
  "panels": [
    { "title": "Jumlah Target Up", "type": "stat",
      "targets": [{ "expr": "sum(up)" }] },
    { "title": "Utilisasi CPU Host", "type": "timeseries",
      "targets": [{ "expr": "instance:node_cpu_utilisation:ratio_rate5m * 100" }] },
    { "title": "Top 5 CPU Container", "type": "timeseries",
      "targets": [{ "expr": "topk(5, container:cpu_usage_cores:rate1m)" }] }
  ]
}
```

![Kotak Script 10 — bab-7-overview.json](assets/bab-07/Kotak%20script%2010%20bab%207%20overview.png)

### 12. Menyiapkan file `scripts/verify-stack.sh`

Skrip verifikasi menunggu Prometheus (`/-/ready`) dan Grafana (`/api/health`) siap, menghitung target `"health":"up"` (lulus bila ≥ 3 dan tidak ada yang down), memvalidasi empat ekspresi PromQL, lalu menjalankan `promtool check config` dan `promtool check rules`.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
cd "$(dirname "$0")/.."
wait_http "Prometheus" "http://127.0.0.1:9090/-/ready"
wait_http "Grafana"    "http://127.0.0.1:3000/api/health"
targets="$(curl -fsS http://127.0.0.1:9090/api/v1/targets)"
up_count="$(grep -o '"health":"up"' <<<"$targets" | wc -l)"
# ... validasi PromQL + promtool check config/rules
```

![Kotak Script 11 — verify-stack.sh](assets/bab-07/Kotak%20script%2011%20verify%20stack%20sh.png)

### 13. Menyiapkan file `scripts/connect-bab6.sh`

Skrip integrasi opsional membuat role read-only (`grafana_reader`) di PostgreSQL Bab 6, memberinya `SELECT` pada schema `logs`, menyambungkan container DB Bab 6 ke network `bab7-monitoring-net`, lalu me-restart Grafana. Pendekatan ini lebih aman daripada memublikasikan port PostgreSQL atau memberi credential admin kepada Grafana.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
# CREATE ROLE grafana_reader ... (idempoten via \gexec)
# GRANT CONNECT / USAGE / SELECT ON ALL TABLES IN SCHEMA logs
# docker network connect --alias postgres-db bab7-monitoring-net <db_container>
docker compose restart grafana
echo "[PASS] PostgreSQL Bab 6 terhubung dengan role read-only."
```

![Kotak Script 12 — connect-bab6.sh](assets/bab-07/Kotak%20script%2012%20connect-bab6.png)

### 14. Memberi izin konfigurasi

Skrip dibuat dapat dieksekusi dan sintaksnya diperiksa dengan `bash -n` sebelum dijalankan.

```bash
chmod +x scripts/verify-stack.sh scripts/connect-bab6.sh
bash -n scripts/verify-stack.sh
bash -n scripts/connect-bab6.sh
```

![Memberi izin dan validasi konfigurasi](assets/bab-07/Memberi%20izin%20dan%20validasi%20konfigurasi.png)

### 15. Memvalidasi konfigurasi (Kotak Perintah B)

Seluruh konfigurasi divalidasi sebelum stack dinyalakan: YAML Compose, JSON dashboard, konfigurasi Prometheus, dan unit test rules.

```bash
docker compose config --quiet
python3 -m json.tool grafana/dashboards/bab-7-overview.json >/dev/null

docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus \
  check config /etc/prometheus/prometheus.yml
docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus \
  test rules /etc/prometheus/tests/rules.test.yml
```

`promtool check config` dan `promtool test rules` berstatus SUCCESS, membuktikan konfigurasi dan logika alert valid sebelum stack dijalankan.

![Validasi konfigurasi (Kotak Perintah B)](assets/bab-07/validasi%20konfigurasi%20di%20kotak%20perintah%20b.png)

### 16. Menjalankan stack monitoring (Kotak Perintah C)

Image ditarik, stack dinyalakan, lalu statusnya diperiksa dan skrip verifikasi dijalankan.

```bash
docker compose pull
docker compose up -d
docker compose ps
./scripts/verify-stack.sh
```

Keempat service berhasil `Up` (cadvisor, node-exporter, prometheus, grafana). Namun saat `verify-stack.sh` dijalankan **segera** sesudah `up -d`, skrip berhenti pada `[FAIL] Target up=0, down=0.` Ini bukan kegagalan stack, melainkan masalah *timing*: Prometheus belum sempat melakukan scrape pertama, sehingga API `/api/v1/targets` masih kosong (0 up **dan** 0 down). Setelah menunggu satu-dua interval scrape (±15–30 detik), ketiga target berpindah menjadi `up = 1`, sebagaimana dibuktikan pada Kotak Perintah D berikut.

![Menjalankan stack monitoring: empat service Up, verify-stack dijalankan terlalu dini sehingga up=0 down=0](assets/bab-07/Menjalankan%20stack%20monitoring.png)

### 17. Kotak Perintah D — Query PromQL dasar

Lima query PromQL dijalankan lewat menu **Prometheus → Query**. Setelah Prometheus melakukan scrape, metrik `up` menunjukkan ketiga target bernilai `1`.

**`up`** — ketiga target (`prometheus:9090`, `node-exporter:9100`, `cadvisor:8080`) bernilai 1.

![Kotak Perintah D #1 — up: tiga target bernilai 1](assets/bab-07/Kotak%20perintah%20D%20%231.png)

**`instance:node_cpu_utilisation:ratio_rate5m * 100`** — utilisasi CPU host (VM Docker), tampak lonjakan mendekati 90% pada akhir rentang.

![Kotak Perintah D #2 — utilisasi CPU host](assets/bab-07/Kotak%20perintah%20D%20%232.png)

**`instance:node_memory_utilisation:ratio * 100`** — utilisasi memori host di kisaran ±48%.

![Kotak Perintah D #3 — utilisasi memori host](assets/bab-07/Kotak%20perintah%20D%20%233.png)

**`topk(5, container:cpu_usage_cores:rate1m)`** — lima container dengan pemakaian CPU tertinggi (antara lain `bab-5-postgres-db-1`, `bab-7-cadvisor-1`, `bab-7-grafana-1`, `bab-7-node-exporter-1`, `bab-7-prometheus-1`).

![Kotak Perintah D #4 — Top 5 CPU container](assets/bab-07/Kotak%20perintah%20D%20%234.png)

**`topk(5, container:memory_working_set_bytes:sum)`** — lima container dengan *working set* memori tertinggi.

![Kotak Perintah D #5 — Top 5 memori container](assets/bab-07/Kotak%20perintah%20D%20%235.png)

#### Kotak Perintah E — Menguji beban container (load test)

Generator beban dinyalakan dengan batas setengah core, lalu pemakaian CPU-nya dan state alert `ContainerHighCPU` diamati.

```bash
docker compose --profile load up -d load-generator
```

```promql
container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}
```

Pemakaian CPU `bab-7-load-generator-1` naik bertahap dan mendatar di ±0.50 core, konsisten dengan batas `cpus: 0.50` yang diterapkan Compose.

![Kotak Perintah E #1 — CPU load-generator naik ke ±0.50 core](assets/bab-07/Kotak%20perintah%20E%20%231.png)

```promql
ALERTS{alertname="ContainerHighCPU"}
```

Alert `ContainerHighCPU` untuk `bab-7-load-generator-1` berpindah dari `pending` ke `firing` setelah kondisi bertahan melewati durasi `for`.

![Kotak Perintah E #2 — alert ContainerHighCPU pending lalu firing](assets/bab-07/Kotak%20perintah%20E%20%232.png)

Setelah evidence diperoleh, generator dihentikan:

```bash
docker compose --profile load stop load-generator
docker compose --profile load rm -f load-generator
```

#### Kotak Perintah F — Negative test target down

Target `node-exporter` dihentikan untuk menguji alert `TargetDown`.

```bash
docker compose stop node-exporter
```

```promql
up{job="node-exporter"}
```

Nilai `up` untuk `node-exporter:9100` turun dari `1` menjadi `0` tepat setelah service dihentikan.

![Kotak Perintah F — up node-exporter turun ke 0](assets/bab-07/Kotak%20perintah%20F%20%241.png)

```promql
ALERTS{alertname="TargetDown",alertstate="firing"}
```

Setelah kondisi `up == 0` bertahan melewati `for: 1m`, alert `TargetDown` untuk `node-exporter:9100` berstatus `firing`. Pada halaman **Alerts**, grup `bab7-resource-alerts` menampilkan `FIRING (1)` dan `INACTIVE (4)`, dengan `TargetDown` aktif selama ±4 menit.

![Kotak Perintah F #2 — alert TargetDown firing](assets/bab-07/Kotak%20perintah%20F%20%232.png)

![Kotak Perintah F #2 — halaman Alerts: TargetDown FIRING, empat alert lain INACTIVE](assets/bab-07/Kotak%20perintah%20F%20%232%20Target%20Down%20di%20alerts.png)

Target kemudian dipulihkan, dan dalam satu-dua interval scrape `up` kembali `1` sehingga seluruh alert kembali `INACTIVE (5)`.

```bash
docker compose start node-exporter
```

![Kotak Perintah F #2 — seluruh alert INACTIVE setelah node-exporter dinyalakan kembali](assets/bab-07/Kotak%20perintah%20F%20%232%20Target%20Down%20Up%20steleah%20start%20node-exporter.png)

### 18. Menghubungkan Bab 7 dan Bab 6 (Kotak Perintah G)

Skrip `connect-bab6.sh` dijalankan dari direktori Bab 7. Output menampilkan `CREATE ROLE`, `ALTER ROLE`, tiga `GRANT`, `ALTER DEFAULT PRIVILEGES`, restart Grafana, dan diakhiri `[PASS] PostgreSQL Bab 6 terhubung dengan role read-only.`

```bash
./scripts/connect-bab6.sh
```

![Menghubungkan Bab 7 dengan Bab 6: role read-only dibuat, Grafana restart, PASS](assets/bab-07/Menghubungkan%20bab%207%20dengan%20Bab%206.png)

#### Integrasi log Bab 6 di Grafana Explore

Pada Grafana Explore, data source **PostgreSQL Logs Bab 6** dipilih dan log dari tabel `logs.fluentbit` di-*query*. Tabel hasil menampilkan kolom `time`, `tag`, `container_name`, `source`, dan `log_message`, dengan baris log dari generator Bab 6 (`bab-6-generator-auth-1`, `bab-6-generator-api-1`, `bab-6-generator-worker-1`). Ini membuktikan metrik (Prometheus) dan log (PostgreSQL Bab 6) kini dapat dibaca dari satu panel Grafana.

```sql
SELECT
    time AS "time",
    tag,
    replace(data ->> 'container_name', '/', '') AS container_name,
    data ->> 'source' AS source,
    data ->> 'log' AS log_message
FROM logs.fluentbit
WHERE $__timeFilter(time)
ORDER BY time DESC
LIMIT 200;
```

![Integrasi log Bab 6: Grafana Explore menampilkan log fluentbit dari PostgreSQL Bab 6](assets/bab-07/Kotak%20perintah%20G%20-%20Integrasi%20Lob%20Bab%206.png)

## Analisis Praktikum

Praktikum berhasil membangun stack monitoring empat komponen dan membuktikan setiap lapisan pengujian, bukan sekadar status container `Up`. Keempat service naik, ketiga target di-*scrape* dengan `up = 1` (Kotak Perintah D #1), lima query PromQL menghasilkan nilai nyata, alert berpindah state pada kondisi yang dirancang (`ContainerHighCPU` saat beban, `TargetDown` saat negative test), dan log Bab 6 terbaca dari Grafana. Pengujian menutup empat lapisan yang disebut pada materi: target dapat di-*scrape*, query menghasilkan nilai benar, dashboard/panel menyajikan unit yang tepat, dan alert berubah state lalu pulih.

Kendala yang muncul adalah `verify-stack.sh` melaporkan `[FAIL] Target up=0, down=0` ketika dijalankan tepat setelah `docker compose up -d`. Diagnosisnya jelas dari angka itu sendiri: 0 up **dan** 0 down berarti daftar target di API masih kosong, bukan target yang gagal (yang akan muncul sebagai `down`). Penyebabnya adalah Prometheus belum menyelesaikan scrape pertama pada detik-detik awal. Hal ini sejalan dengan catatan materi bahwa interval scrape menentukan kapan metrik tersedia; menunggu satu-dua interval membuat ketiga target berstatus `up`. Pelajarannya, verifikasi monitoring harus memberi jeda bagi siklus scrape sebelum menyimpulkan kegagalan.

Dari sisi makna metrik, demonstrasi *load test* dan *negative test* menegaskan perbedaan antara "endpoint hidup" dan "sistem sehat". Saat `load-generator` membakar CPU, ketiga target tetap `up`, namun metrik *saturation* (`container:cpu_usage_cores:rate1m`) naik dan memicu `ContainerHighCPU`. Ini contoh konkret kondisi "target UP tetapi resource tertekan" yang tidak akan terlihat jika hanya memantau `up`. Sebaliknya pada *negative test*, `up` benar-benar jatuh ke 0 dan `TargetDown` *firing*, membuktikan jalur availability berfungsi dari deteksi sampai pemulihan.

Dari sisi keamanan dan operasional, stack sudah menerapkan beberapa kontrol: UI Prometheus dan Grafana hanya di-*publish* ke `127.0.0.1`, endpoint exporter tidak dipublikasikan ke host dan hanya diakses lewat network internal, Grafana menonaktifkan akun anonim dan sign-up dengan credential dari `.env`, serta integrasi Bab 6 memakai role read-only khusus alih-alih credential admin. Catatan risiko yang tersisa: cAdvisor berjalan `privileged: true` dan trafik database masih tanpa TLS — wajar untuk lab terisolasi, tetapi di produksi privilege harus dikurangi, endpoint monitoring dilindungi autentikasi/TLS, dan threshold alert diturunkan dari baseline nyata, bukan angka eksperimen.

## Evaluasi & Latihan Mandiri

**1. Apa arti `up = 1` dan apa batasnya?**
Metrik `up` dibuat otomatis oleh Prometheus untuk setiap target pada setiap scrape. `up = 1` berarti pada scrape terakhir Prometheus berhasil menghubungi endpoint `/metrics` target dan menerima balasan yang dapat diparse; `up = 0` berarti scrape gagal (tak terjangkau, timeout, atau balasan tak dapat diparse). Batasnya: `up = 1` hanya membuktikan endpoint metrik hidup dan terjangkau, bukan bahwa aplikasi benar secara fungsi bisnis.

**2. Sebutkan satu kondisi ketika semua target UP tetapi pengguna tetap terdampak, dan metrik apa yang menunjukkannya.**
Contoh nyata dari praktikum ini: saat `load-generator` dijalankan, ketiga target tetap `up`, tetapi CPU container tertekan hingga alert `ContainerHighCPU` *firing*. Secara umum, sebuah aplikasi dapat tetap membalas scrape `/metrics` (sehingga `up = 1`) padahal endpoint bisnisnya membalas HTTP 5xx atau latency sangat tinggi karena database di belakangnya lambat. Metrik yang menunjukkannya adalah *golden signals*, bukan `up`: **errors** (`rate(http_requests_total{status=~"5.."}[5m])`), **latency** (`histogram_quantile(0.95, …)`), dan **saturation** (`instance:node_cpu_utilisation:ratio_rate5m` atau memori mendekati batas). Pada lab ini metrik error/latency HTTP bersifat konseptual karena tidak ada aplikasi bisnis yang mengekspos metrik tersebut; bukti nyata diperlihatkan lewat saturation CPU dengan `load-generator`.

**3. Bagaimana membuktikan sebuah alert benar-benar berfungsi, bukan sekadar terdefinisi?**
Dengan *failure injection* terkendali lalu mengamati perubahan state. Pada praktikum, `node-exporter` dihentikan sehingga `up{job="node-exporter"}` jatuh ke 0; setelah kondisi bertahan melewati `for: 1m`, alert `TargetDown` berpindah `pending → firing` (terlihat pada halaman Alerts: `FIRING (1)`, `INACTIVE (4)`). Target lalu dipulihkan dan seluruh alert kembali `INACTIVE (5)`. Keberhasilan alert dibuktikan oleh perubahan state dan pemulihannya, bukan oleh keberadaan rule.

**4. Mengapa counter CPU harus dibaca dengan `rate()`, bukan nilai mentahnya?**
Counter hanya bertambah dan dapat ter-*reset* saat proses restart, sehingga nilai absolutnya tidak bermakna sebagai tingkat pemakaian. `rate()` menghitung laju perubahan per detik pada jendela waktu, menghasilkan angka utilisasi yang dapat dibandingkan antarwaktu. `rate()` dipilih daripada `irate()` untuk dashboard dan alert yang relatif stabil karena `irate()` hanya memakai dua sampel terakhir dan lebih sensitif terhadap lonjakan sesaat.

**5. (Latihan Mandiri) Apa manfaat recording rule, dan bagaimana penamaannya membantu?**
Recording rule menghitung terlebih dahulu ekspresi yang sering dipakai dashboard sehingga query panel tidak mengulang agregasi mahal setiap refresh. Penamaan berpola `level:metric:operation` — mis. `instance:node_cpu_utilisation:ratio_rate5m` — menyatakan tingkat agregasi, besaran, dan jendela waktu, sehingga makna seri turunan tidak ambigu ketika dipakai lintas panel dan alert. Pada praktikum, lima panel dashboard dan beberapa alert seluruhnya memanfaatkan recording rule ini.
