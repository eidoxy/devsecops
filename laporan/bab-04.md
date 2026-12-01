# LAPORAN MATA KULIAH WORKSHOP DEVOPS
## BAB 4 — Web Service Container: Apache, Nginx, Reverse Proxy, dan TLS

**Adrian Sondang Irawan**
NRP. 3126640029

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc

Program Studi Sarjana Terapan Teknik Informatika
Departemen Teknik Informatika dan Komputer
Politeknik Elektronika Negeri Surabaya
2026

> **Catatan konversi:** Laporan asli Bab 4 menyematkan screenshot tanpa label "Gambar N" dan tanpa keterangan. Keterangan gambar di bawah ini **disimpulkan dari narasi di sekitarnya** saat konversi; harap verifikasi kecocokan tiap gambar dengan posisinya. Lihat ringkasan aset di akhir untuk daftar yang perlu diperiksa.

---

## Pendahuluan

> *Catatan: pada dokumen asli bagian pembuka ini masih berisi penanda "Lorem Ipsum." (placeholder yang belum diisi).*

### 1. Peta Konsep Penyimpanan Key pada Image, Proxy, dan TLS

![Peta Konsep 1 — penyimpanan private key pada image, proxy, dan TLS (diagram)](assets/bab-04-gambar-01.png)

Pusat peta konsep ini adalah private key TLS. TLS memberikan kerahasiaan dan integritas data selama transit serta membantu client memverifikasi identitas server. Untuk itu TLS memakai sertifikat dan bergantung pada private key pasangannya. Pada arsitektur bab ini, TLS diterminasi di reverse proxy Nginx. Terminasi di proxy memusatkan pengelolaan sertifikat, tetapi memunculkan tiga keputusan baru: apakah koneksi proxy-ke-backend tetap terenkripsi, bagaimana private key disimpan, dan siapa yang berhak memperbarui sertifikat. Peta konsep ini berfokus pada keputusan kedua, dengan menghubungkannya ke dua keputusan lainnya.

**Hubungan dengan image.** Image resmi nginx/httpd dipakai sebagai baseline dan dapat dikustomisasi melalui image turunan. Pada materi, diberitahukan secara eksplisit melarang memasukkan private key ke image maupun repository (garis merah pada diagram). Isi image tersimpan pada layer yang ikut terdistribusi bersama image, sehingga key yang "dipanggang" ke image akan ikut tersebar ke setiap pihak yang dapat menarik image tersebut. Prinsip yang sama berlaku untuk repository. Dengan demikian, image hanya membawa perangkat lunak dan konfigurasi, bukan rahasia.

**Hubungan dengan proxy (runtime).** Sebagai gantinya, key dipasang saat runtime, yaitu sebagai secret atau sebagai mount read-only, keduanya dengan permission minimum. Compose lab menerapkan pola mount read-only melalui `./certs:/etc/nginx/certs:ro`, sehingga container proxy dapat membaca key dan sertifikat tetapi tidak dapat mengubahnya. Konsekuensi lebih lanjut dari penyimpanan key di bind mount (misalnya keamanan berkas di sisi host) diangkat materi sebagai pertanyaan evaluasi nomor 4 dan tidak dijawab di bagian ini.

**Hubungan dengan siklus hidup sertifikat.** Di lab, `openssl req -x509` menghasilkan pasangan `lab.key` dan `lab.crt` self-signed yang cukup untuk mempelajari mekanisme, tetapi tidak dipercaya browser secara otomatis. Di produksi, sertifikat harus berasal dari certificate authority terpercaya, memiliki nama host yang tepat, dan diperbarui sebelum kedaluwarsa. ACME/Let's Encrypt di reverse proxy sebagai cara mengotomatisasi renewal. Rotasi sertifikat diuji tanpa membangun ulang seluruh aplikasi. Keterkaitan bahwa pemasangan saat runtime memudahkan rotasi tanpa rebuild merupakan inferensi penulis (garis putus-putus), karena key tidak terikat pada image.

**Hubungan dengan verifikasi.** Keberhasilan koneksi HTTPS belum cukup sebagai bukti. Evidence yang diminta materi mencakup identitas sertifikat, masa berlaku, hasil handshake, redirect HTTP-ke-HTTPS, dan kegagalan koneksi ketika hostname tidak cocok. Selain itu, log tidak boleh merekam secret, dan uji perlu diulang setelah base image berubah karena default cipher atau modul dapat berubah.

Secara singkat, peta konsep ini menunjukkan alur: private key dipisahkan dari artefak build (image, repository), dihadirkan hanya saat runtime ke proxy yang melakukan terminasi TLS dengan akses seminimal mungkin, lalu dikelola melalui siklus rotasi yang terverifikasi oleh evidence.

### 2. Peta Konsep Komunikasi Antarkonsep

![Peta Konsep 2 — komunikasi antarkonsep di sekitar reverse proxy (diagram)](assets/bab-04-gambar-02.png)

Peta konsep ini menggambarkan perjalanan sebuah request dan kebijakan yang menyertainya. Simpul pusatnya adalah reverse proxy Nginx, karena hampir semua konsep di bab ini bertemu di sana.

**Web service sebagai boundary.** Client hanya mengakses sistem melalui published port pada host (`8080:80` dan `8443:443` di lab). Port container berbeda dari published port: service dapat mendengarkan port 80 di dalam network Compose tanpa dipublikasikan, dan hanya reverse proxy yang seharusnya memiliki published port bila seluruh trafik eksternal wajib melewatinya [43,49]. Backend (Apache sebagai origin server dan Flask) ditempatkan di network privat `web-net` sehingga terisolasi dari akses langsung. Meskipun proxy menerapkan kebijakan lapisan depan, proxy bukan pengganti kontrol aplikasi. Validasi input, autentikasi, otorisasi, dan pengelolaan sesi tetap menjadi tanggung jawab backend yang memiliki konteks bisnis.

**HTTP, routing, dan header terpercaya.** Komunikasi berbentuk pasangan request–response HTTP. Proxy menerapkan routing berbasis host atau path; pada lab, path `/` diteruskan ke `apache-web` dan `/api/` ke `flask-app`. Routing yang terlalu longgar dapat membuka endpoint administratif atau debugging, sehingga normalisasi URI antara proxy dan aplikasi harus konsisten agar karakter terencode, garis miring ganda, dan traversal tidak ditafsirkan berbeda. Proxy juga meneruskan informasi asal request melalui header seperti `Host`, `X-Forwarded-For`, dan `X-Forwarded-Proto`. Di sinilah terlihat keterkaitan antarkonsep: header tersebut hanya dapat dipercaya bila request benar-benar datang dari proxy yang sah, dan kepercayaan itu dibatasi oleh topologi network dan daftar proxy terpercaya. Jika backend dapat diakses langsung, penyerang dapat memalsukan header untuk memengaruhi audit log, pembuatan URL, atau keputusan keamanan. Artinya, keamanan header bergantung pada keputusan boundary di atas.

**TLS.** TLS melindungi request HTTP selama transit. Karena TLS diterminasi di proxy, muncul pilihan antara TLS termination dan end-to-end TLS (koneksi proxy-ke-backend tetap terenkripsi atau tidak). Detail sertifikat dan private key dijabarkan pada Peta Konsep 1.

**Availability, health check, dan failure mode.** Proxy harus membedakan kegagalan koneksi, timeout, dan respons aplikasi yang sah. Timeout yang terlalu panjang menahan worker dan memperbesar risiko resource exhaustion, sedangkan yang terlalu pendek menolak request valid. Health check dibedakan menjadi liveness (proses hidup) dan readiness (service siap menerima trafik, termasuk dependency kritis). Status container `running` tidak membuktikan aplikasi siap, sehingga materi merekomendasikan health condition pada `depends_on` untuk dependency yang harus sehat [55,57]. Respons untuk route tidak dikenal, method tidak didukung, body terlalu besar, dan upstream gagal perlu ditetapkan agar sistem gagal secara terkendali. Di sini konsep routing dan availability saling bertemu.

**Observability dan tata kelola perubahan.** Proxy menghasilkan access log dan error log dengan field minimum (waktu, method, path tersanitasi, status, durasi, ukuran respons, identitas request, upstream) tanpa merekam secret, token, atau data pribadi berlebihan. Log diperlakukan sebagai evidence dengan timestamp konsisten dan retensi sesuai. Seluruh konfigurasi proxy (virtual host, route, header, sertifikat, timeout) diperlakukan sebagai kode: melalui review, uji sintaks, test integrasi, pencatatan versi, dan rencana rollback, serta diuji ulang setelah perubahan dependency atau base image. Terakhir, peran DevSecOps: developer menjelaskan kebutuhan route dan header, platform menjaga deployment dan availability, dan keamanan menetapkan baseline TLS, exposure, serta logging. Matriks tanggung jawab ini mencegah asumsi bahwa pihak lain telah menerapkan kontrol.

Secara singkat, peta konsep ini menunjukkan bahwa boundary (exposure minimum dan network privat) adalah fondasi yang membuat routing dan header dapat dipercaya. TLS melindungi jalur di atasnya, availability menentukan bagaimana sistem gagal, sedangkan logging dan tata kelola perubahan menjadikan seluruh rantai tersebut dapat diaudit dan dipertanggungjawabkan. Hal ini sejalan dengan kesimpulan materi bahwa rancangan web service yang baik menggabungkan exposure minimum, routing eksplisit, TLS yang dapat dipelihara, failure mode terukur, dan auditability.

## Percobaan Praktikum

Perintah `mkdir -p ./docker-lab/bab-4` lalu `cd` membuat dan masuk ke direktori kerja bab. Perintah `mkdir -p ../web-stack/{apache/sites,nginx/conf,certs,logs,app}` memakai brace expansion untuk membuat lima subdirektori sekaligus. Perintah berikut membuat pasangan key RSA 2048-bit dan sertifikat self-signed yang berlaku 365 hari untuk nama `localhost`.

```bash
mkdir -p ./docker-lab/bab-4 && cd ./docker-lab/bab-4
mkdir -p ../web-stack/{apache/sites,nginx/conf,certs,logs,app}
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/lab.key -out certs/lab.crt \
  -subj "/CN=localhost/O=PENS Docker Lab"
```

![Pembuatan direktori kerja bab-4 dan subdirektori web-stack dengan brace expansion](assets/bab-04-gambar-03.png)

![Pembuatan pasangan key RSA 2048-bit dan sertifikat self-signed dengan openssl](assets/bab-04-gambar-04.png)

Berkas `nginx/conf/nginx.conf` berisi satu server block yang mendengarkan port 80 dengan dua aturan routing:

1. `location /` diteruskan ke `http://apache-web:80`. Header `Host` dan `X-Real-IP` ditambahkan agar backend tahu host tujuan dan alamat client.
2. `location /api/` diteruskan ke `http://flask-app:5000/`. Karena `proxy_pass` diakhiri `/`, prefix `/api/` dibuang, sehingga `/api/health` sampai ke Flask sebagai `/health`.

![Isi berkas nginx/conf/nginx.conf dengan dua aturan routing](assets/bab-04-gambar-05.png)

Berkas Compose sama dengan materi dan mendefinisikan tiga service dalam satu network `web-net`:

1. `proxy` (`nginx:alpine`): satu-satunya service yang mem-publish port (`8080:80`, `8443:443`). Konfigurasi dan certs di-mount read-only (`:ro`), sedangkan log di-mount read-write ke `./logs/nginx`. `depends_on` hanya mengatur urutan start, bukan kesiapan.
2. `apache-web` (`httpd:2.4-alpine`): menyajikan `./apache/sites` secara read-only, tanpa published port.
3. `flask-app`: di-build dari `./app`, tanpa published port.

![Isi berkas docker-compose.yml dengan tiga service pada network web-net](assets/bab-04-gambar-06.png)

Materi hanya menulis `build: ./app` tanpa isi Dockerfile, jadi berkas ini disusun praktikan sendiri. Dockerfile memakai `python:3.11-alpine`, meng-copy `requirements.txt` lebih dulu agar layer `pip install` bisa di-cache, lalu meng-copy kode dan menjalankan Gunicorn di `0.0.0.0:5000` dengan 3 worker (`app:app`). Bind `0.0.0.0` diperlukan agar proxy di container lain bisa mengakses Flask. Port ini tetap tidak terbuka ke host karena tidak di-publish. `EXPOSE 5000` hanya berfungsi sebagai dokumentasi.

![Isi Dockerfile Flask dengan base python:3.11-alpine dan Gunicorn](assets/bab-04-gambar-07.png)

`requirements.txt` berisi `Flask>=3.0.0` dan `gunicorn>=21.2.0`. `app.py` punya dua route: `/` yang mengembalikan JSON status, dan `/health` yang mengembalikan `{"status": "healthy"}` dengan kode 200.

![Isi requirements.txt dan app.py dengan route / dan /health](assets/bab-04-gambar-08.png)

Berkas `apache/sites/index.html` dibuat dengan heredoc dan berisi judul "Apache Web Server is running!". Perintah `mkdir -p apache/sites` diulang, tetapi tidak berdampak karena `-p` mengabaikan direktori yang sudah ada.

![Pembuatan apache/sites/index.html dengan heredoc](assets/bab-04-gambar-09.png)

`docker compose up -d --build` membangun ulang image `flask-app` (12/12 langkah, 9,1 detik). Base image `python:3.11-alpine` ditarik per layer dengan digest `sha256:...`, lalu lima langkah Dockerfile dijalankan. Langkah terlama adalah `pip install` (4,4 detik). Konteks build hanya 725 B, yang menunjukkan isi `app/` kecil. Dependensi `--build` dipakai karena sebelumnya sudah menjalankan `docker compose up -d`.

![Proses docker compose up -d --build membangun image flask-app](assets/bab-04-gambar-10.png)

Ringkasan up 5/5 menunjukkan image di-build, network `web-stack_web-net` dibuat, dan tiga container berjalan. Kolom PORTS di `docker ps` membuktikan desain boundary:

1. `web-stack-proxy-1`: `0.0.0.0:8080->80/tcp`, `[::]:8080->80/tcp`, `0.0.0.0:8443->443/tcp`, `[::]:8443->443/tcp`. Port ini terbuka di semua interface host, baik IPv4 maupun IPv6.
2. `web-stack-apache-web-1`: hanya `80/tcp`, tanpa panah `->`, jadi tidak di-publish.
3. `web-stack-flask-app-1`: hanya `5000/tcp`, tidak di-publish.

![docker ps menunjukkan hanya proxy yang mem-publish port](assets/bab-04-gambar-11.png)

`curl -v http://localhost:8080` me-resolve `localhost` ke `::1` dan `127.0.0.1`, lalu terhubung lewat IPv6 ke port 8080. Request `GET /` dengan `Host: localhost:8080` dijawab `HTTP/1.1 200 OK` dan body halaman Apache.

![curl -v http://localhost:8080 dijawab 200 OK dengan body halaman Apache](assets/bab-04-gambar-12.png)

Praktikan menambahkan konfigurasi TLS karena contoh di materi hanya `listen 80`. Keterangan di PDF menyebut alasannya "tidak ada port untuk 8443 ke port container 443". Penulis perlu meluruskan hal ini: pemetaan `8443->443` sudah ada sejak awal (Gambar 2.10 pada buku ajar). Yang belum ada adalah proses Nginx yang mendengarkan port 443 di dalam container.

![Penambahan konfigurasi TLS (listen 443 ssl) pada nginx.conf](assets/bab-04-gambar-13.png)

`docker compose ps` pertama hanya menampilkan `apache-web` dan `flask-app`. Container `proxy` tidak ada karena `ps` tanpa `-a` tidak menampilkan container yang berhenti. `docker compose up -d proxy` lalu menampilkan proxy Started, dengan CREATED 16 minutes ago dan Up 3 seconds.

![docker compose ps: proxy sempat hilang lalu dijalankan ulang](assets/bab-04-gambar-14.png)

`https://localhost:8443` di Microsoft Edge menampilkan halaman "Apache Web Server is running!" dengan label *Not secure* dan "https" dicoret. Handshake TLS berhasil memakai `lab.crt`, tetapi browser tidak mempercayai sertifikat self-signed.

![https://localhost:8443 di Edge: halaman tampil namun ditandai Not secure](assets/bab-04-gambar-15.png)

## Analisis Praktikum

Hasil praktikum memenuhi sebagian besar checklist materi. `docker ps` menunjukkan hanya proxy yang mem-publish port 8080 dan 8443, sedangkan Apache dan Flask tetap internal. `curl -v` ke port 8080 mengembalikan status 200 dengan header `Server: nginx` dan ETag dari Apache. Ini membuktikan request melewati proxy sebelum sampai ke backend. HTTPS self-signed berhasil dibuka di port 8443, walaupun browser menandainya *Not secure*. Access log tersimpan di host dan mencatat respons 200, 301 (redirect ke HTTPS), dan 400 (HTTP biasa ke port HTTPS). Satu item belum terbukti, yaitu routing `/api` ke Flask.

![Ringkasan analisis praktikum: log error.log dan diagnosis path sertifikat](assets/bab-04-gambar-16.png)

**1. Satu masalah yang muncul dan cara mendiagnosisnya.**

Setelah konfigurasi HTTPS ditambahkan, container proxy berhenti dan tidak muncul di `docker compose ps`, sementara Apache dan Flask tetap berjalan. Karena masalahnya hanya ada di proxy, langkah berikutnya adalah membaca `logs/nginx/error.log`. Log ini tetap bisa dibaca di host walaupun container mati, dan mencatat `[emerg] cannot load certificate "/etc/nginx/../../certs/lab.crt"`. Penyebabnya adalah path sertifikat yang ditulis relatif terhadap host. Di dalam container, sertifikat berada di `/etc/nginx/certs/` sesuai mount. Setelah path diperbaiki dan proxy dijalankan ulang, Nginx start normal dan HTTPS berhasil. Pelajarannya, konfigurasi container harus memakai path tujuan mount, bukan path di host.

**2. Risiko keamanan atau operasional yang relevan pada bab ini.**

Risiko utama ada pada exposure dan pengelolaan key. Port proxy di-publish ke `0.0.0.0` dan `[::]`, sehingga terbuka di semua interface host. Private key dibuat tanpa passphrase (`-nodes`) dan disimpan di drive Windows yang diakses lewat WSL. Di lokasi ini, permission Linux kemungkinan tidak berlaku ketat (inferensi, belum diperiksa). Dari sisi operasional, proxy menjadi titik gagal tunggal: satu kesalahan path sertifikat mematikan akses ke seluruh backend. Selain itu, `depends_on` belum memakai health condition, header `Server` membocorkan versi Nginx, dan versi dependency Flask belum di-pin. Akibatnya, build berikutnya bisa menghasilkan image yang berbeda.

**3. Rekomendasi perbaikan bila lab ini dibawa ke production-like environment.**

Untuk lingkungan yang mendekati produksi, published port dibatasi ke alamat yang benar-benar dibutuhkan, dan backend tetap tanpa published port. Sertifikat self-signed diganti dengan sertifikat dari CA terpercaya yang diperbarui otomatis. Key dipasang sebagai secret atau mount read-only dengan permission ketat di filesystem Linux. Health check ditambahkan, misalnya memakai endpoint `/health` Flask dengan `condition: service_healthy`. Setiap perubahan konfigurasi divalidasi dengan `nginx -t` sebelum reload, lalu disimpan di git agar bisa di-review dan di-rollback. Terakhir, aktifkan `server_tokens off`, pin versi dependency dan image, kemudian uji `/api` dan request negatif.

## Evaluasi & Latihan Mandiri

**1. Mengapa reverse proxy tidak seharusnya menjalankan semua logic aplikasi?**

Reverse proxy hanya melihat request di lapisan HTTP, seperti path, header, dan ukuran body. Proxy tidak memiliki konteks bisnis, misalnya siapa pemilik data atau aturan otorisasinya. Karena itu, materi menegaskan bahwa proxy bukan pengganti validasi input, autentikasi, otorisasi, dan pengelolaan sesi di aplikasi. Semakin banyak logic di proxy, semakin rapuh proxy sebagai titik gagal tunggal. Praktikum ini menunjukkannya: satu kesalahan path sertifikat sudah cukup untuk mematikan akses ke semua backend. Pembagian yang tepat adalah proxy menangani TLS, routing, pembatasan request, dan logging, sedangkan aplikasi menangani aturan bisnis.

**2. Apa perbedaan TLS termination dan end-to-end TLS?**

Pada TLS termination, enkripsi berakhir di proxy. Proxy mendekripsi request lalu meneruskannya ke backend sebagai HTTP biasa, seperti pada praktikum ini (`listen 443 ssl` lalu `proxy_pass http://apache-web:80`). Sertifikat cukup dikelola di satu tempat. Kekurangannya, trafik internal tidak terenkripsi, sehingga keamanannya bergantung pada isolasi network. Pada end-to-end TLS, koneksi proxy ke backend juga terenkripsi, baik dengan enkripsi ulang maupun passthrough tanpa dekripsi. Data terlindungi sampai backend, tetapi setiap backend membutuhkan sertifikat sendiri dan rotasinya lebih rumit. Pembagian end-to-end menjadi dua varian ini adalah pengetahuan umum di luar materi.

**3. Bagaimana cara mengisolasi backend agar tidak langsung diakses dari host?**

Langkah utamanya adalah tidak mem-publish port backend. Pada praktikum ini, Apache hanya memiliki `80/tcp` dan Flask hanya `5000/tcp`, tanpa pemetaan ke host. Keduanya hanya bisa diakses melalui network `web-net`. Isolasi bisa diperketat dengan memisahkan network frontend dan backend, lalu menandai network backend sebagai `internal: true`. Published port proxy juga sebaiknya dibatasi ke alamat tertentu, misalnya `127.0.0.1:8443:443` [43,49]. Backend hanya boleh mempercayai header `X-Forwarded-*` yang berasal dari proxy. Untuk verifikasi, `curl localhost:5000` dari host harus gagal, sedangkan akses lewat proxy tetap berhasil.

**4. Apa konsekuensi menyimpan private key TLS di bind mount?**

Bind mount sesuai dengan arahan materi karena key tidak masuk ke image dan baru dipasang saat runtime. Opsi `:ro` mencegah container mengubah key. Rotasi juga cukup dilakukan dengan mengganti berkas lalu me-reload Nginx, tanpa rebuild. Konsekuensinya, keamanan key sekarang bergantung pada host. Key tersimpan sebagai berkas biasa, dan pada praktikum ini tanpa passphrase. Siapa pun yang dapat membaca direktori tersebut bisa menyalinnya, termasuk lewat backup atau sinkronisasi cloud. Opsi `:ro` tidak mencegah pembacaan. Permission harus diatur manual, key berisiko ikut ter-commit ke repository, dan distribusi key ke banyak host lebih tepat ditangani secret manager.

**5. Bandingkan log Nginx dan log Apache dari sisi format dan kegunaan debugging.**

Di lab ini, log Nginx di-bind mount ke `./logs/nginx`, sehingga tetap tersedia walaupun container mati. Format default-nya adalah combined ditambah `X-Forwarded-For`, yang mencakup IP, waktu, request, status, ukuran, referrer, dan user-agent. Image Apache menulis log ke stdout dengan format common yang lebih ringkas, tanpa referer dan user-agent, sehingga log dibaca melalui `docker compose logs` (pengetahuan umum, di luar materi). Log Nginx membantu men-debug masalah di boundary, seperti sertifikat gagal dimuat, upstream yang tidak ter-resolve, dan error 502. Log Apache membantu men-debug masalah di origin, misalnya berkas tidak ditemukan atau masalah permission. Kedua log dapat dihubungkan dengan `X-Request-ID`.
