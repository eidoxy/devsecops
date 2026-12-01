# LAPORAN MATA KULIAH WORKSHOP DEVOPS
## BAB 1 — Fondasi Teoretis dan Kerangka Kerja DevSecOps

**Adrian Sondang Irawan**
NRP. 3126640029

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc

Program Studi Sarjana Terapan Teknik Informatika
Departemen Teknik Informatika dan Komputer
Politeknik Elektronika Negeri Surabaya
2026

---

## Pendahuluan

Perubahan teknologi informasi tidak hanya mengubah alat yang digunakan organisasi, tetapi juga cara perangkat lunak direncanakan, dibangun, dan dioperasikan. Pada tahap awal perkembangan industri perangkat lunak, model Waterfall menjadi salah satu pendekatan yang banyak digunakan. Model ini memisahkan kebutuhan, perancangan, implementasi, pengujian, dan pemeliharaan dalam urutan yang relatif tetap. Gagasan tersebut dirumuskan secara formal pada awal dekade 1970-an dan sesuai untuk proyek dengan kebutuhan yang stabil, dokumentasi yang ketat, serta perubahan yang tidak terlalu sering. Kelemahannya terlihat ketika umpan balik pengguna baru diterima setelah sebagian besar pekerjaan selesai, sehingga perubahan pada tahap akhir dapat membutuhkan biaya dan waktu yang besar.

Pertumbuhan layanan digital menjadikan perangkat lunak bagian dari proses bisnis yang terus berubah. Respons terhadap perubahan kemudian menjadi lebih penting daripada mengikuti rencana awal secara kaku. Pada tahun 2001, Agile Manifesto merumuskan nilai pengembangan yang menekankan kolaborasi, perangkat lunak yang berfungsi, keterlibatan pengguna, dan kemampuan merespons perubahan. Praktik iterasi, sprint, dan pengiriman increment membuat tim dapat memperoleh umpan balik lebih cepat. Agile memperpendek siklus pengembangan, tetapi pada awal penerapannya tanggung jawab operasi dan keamanan masih sering berada di luar ritme kerja tim pengembang.

Kebutuhan untuk menggabungkan perubahan kode dengan pemeriksaan otomatis mendorong penguatan praktik Continuous Integration pada akhir 1990-an dan awal 2000-an. Setiap perubahan dapat dibangun serta diuji secara berulang pada repositori bersama. Pada dekade 2010-an, Continuous Delivery dan Continuous Deployment berkembang bersama pipeline otomatis, infrastruktur sebagai kode, serta penggunaan artefak yang dapat dilacak. CI/CD membuat rilis lebih teratur dan mengurangi pekerjaan manual, tetapi otomatisasi juga menuntut kontrol kualitas dan keamanan yang didefinisikan dengan jelas.

Istilah DevOps mulai memperoleh perhatian luas setelah kegiatan DevOpsDays pada 2009. DevOps berusaha mengurangi sekat antara development dan operations melalui kepemilikan bersama, otomatisasi, observability, dan siklus umpan balik yang berkelanjutan. Aplikasi tidak lagi dipandang selesai ketika kode berhasil dibuat; aplikasi juga harus dapat dikemas, dirilis, dipantau, dan dipulihkan secara konsisten. Kecepatan delivery tanpa pengamanan yang sepadan tetap dapat memperbesar dampak kerentanan, salah konfigurasi, atau kegagalan deployment.

![Gambar 1. Struktur IT pada masa lampau](assets/bab-01-gambar-01.png)

Pada dekade 2010-an, kebutuhan tersebut melahirkan praktik DevSecOps, yaitu pengintegrasian keamanan ke dalam seluruh alur DevOps. Keamanan tidak hanya diperiksa menjelang rilis oleh tim khusus, tetapi dipertimbangkan sejak perencanaan, penulisan kode, build, pengujian, pengelolaan dependency, deployment, hingga pemantauan. Pendekatan shift-left membantu menemukan masalah lebih awal, sedangkan shift-right memastikan perilaku aplikasi tetap diamati setelah berjalan. Security gate, pengelolaan risiko, serta evidence seperti hasil pemeriksaan dan SBOM diperlukan agar keputusan rilis dapat ditelusuri.

Dalam konteks praktikum Bab 1, pembahasan sejarah tersebut menjadi dasar untuk menyiapkan lingkungan kerja yang konsisten. WSL 2 dan Ubuntu 24.04 digunakan sebagai lingkungan Linux yang terintegrasi dengan Windows, sedangkan Docker Desktop menyediakan Docker Engine yang dapat diakses melalui WSL. Docker, Docker Compose, Git, OpenSSL, dan curl diverifikasi bersama struktur direktori `devsecops-lab` agar hasil eksperimen, kebijakan, laporan, SBOM, dan material kunci dapat dipisahkan. Pengujian hello-world kemudian digunakan untuk memastikan bahwa client dapat berkomunikasi dengan daemon dan menjalankan container.

## Percobaan Praktikum

Praktikum pertama bertujuan menetapkan baseline laboratorium yang akan digunakan pada rangkaian kegiatan DevSecOps. Komputer yang digunakan menjalankan sistem operasi Windows, sedangkan sebagian besar perintah dan tool pada materi praktikum ditujukan untuk lingkungan Linux. Untuk menjembatani kebutuhan tersebut, digunakan Windows Subsystem for Linux (WSL) versi 2. Berbeda dengan emulasi perintah biasa, WSL 2 menjalankan distribusi Linux menggunakan kernel Linux di dalam lingkungan virtual ringan yang dikelola oleh Windows. Integrasi ini memungkinkan pengguna menjalankan perintah Linux, mengakses file, dan menggunakan Docker tanpa harus berpindah sistem operasi.

Arahan praktikum menetapkan sejumlah perintah untuk membuat struktur direktori kerja sekaligus mencatat versi komponen utama. Perintah yang digunakan adalah sebagai berikut.

```bash
mkdir -p ~/devsecops-lab/{app,policy,reports,sbom,keys}
cd ~/devsecops-lab
docker version
docker compose version
git --version
openssl version
curl --version
docker info --format '{{json .SecurityOptions}}'
```

Perintah tersebut memerlukan Docker, Docker Compose, Git, OpenSSL, dan curl. Beberapa alternatif sebenarnya dapat digunakan untuk menyediakan lingkungan Linux, antara lain dual boot, mesin virtual, atau virtual private server. Dual boot membutuhkan partisi penyimpanan dan perpindahan sistem operasi, sedangkan mesin virtual terpisah memerlukan alokasi CPU, memori, dan penyimpanan yang lebih besar. VPS juga dapat digunakan, tetapi memerlukan biaya sewa dan koneksi jaringan. Berdasarkan pertimbangan efisiensi sumber daya, biaya, serta kemudahan integrasi dengan perangkat utama, WSL 2 dipilih sebagai lingkungan laboratorium pada praktikum ini.

Tahap awal dilakukan dengan memeriksa status WSL melalui perintah `wsl`. Hasil pemeriksaan menunjukkan bahwa fitur WSL telah tersedia, tetapi belum terdapat distribusi Linux yang terpasang. Daftar distribusi yang dapat diinstal kemudian ditampilkan menggunakan perintah `wsl --list --online`. Informasi tersebut digunakan untuk menentukan distribusi yang sesuai dengan kebutuhan praktikum.

![Gambar 1. Pemeriksaan status WSL dan daftar distribusi Linux yang tersedia](assets/bab-01-gambar-02.png)

Distribusi Ubuntu 24.04 LTS dipilih dan dipasang menggunakan perintah `wsl --install Ubuntu-24.04`. Setelah proses pengunduhan dan instalasi selesai, WSL melakukan provisioning terhadap distribusi baru dan meminta pembuatan akun pengguna Linux. Akun tersebut digunakan sebagai identitas utama untuk menjalankan perintah di lingkungan Ubuntu, sedangkan hak administratif dapat diperoleh secara terbatas melalui perintah `sudo` bila diperlukan.

![Gambar 2. Instalasi Ubuntu-24.04 dan membuat user baru](assets/bab-01-gambar-03.png)

Keberadaan distribusi kemudian diverifikasi menggunakan perintah `wsl -l -v`. Hasilnya menunjukkan Ubuntu-24.04 telah terdaftar dan menggunakan WSL versi 2. Distribusi tersebut selanjutnya dijalankan melalui perintah `wsl` sehingga terminal berpindah ke lingkungan Ubuntu dan siap menerima perintah Linux.

![Gambar 3. Verifikasi distribusi Ubuntu pada WSL 2 dan proses masuk ke terminal Linux](assets/bab-01-gambar-04.png)

Tahap berikutnya adalah menyiapkan Docker. Praktikum ini menggunakan Docker Desktop karena aplikasi tersebut menyediakan Docker Engine dan integrasi langsung dengan WSL 2. Installer diperoleh dari halaman resmi Docker Desktop (<https://www.docker.com/products/docker-desktop/>), kemudian dipilih sesuai dengan arsitektur sistem operasi yang digunakan. Penggunaan sumber resmi membantu mengurangi risiko memperoleh paket instalasi yang tidak sah atau telah dimodifikasi.

![Gambar 4. Halaman resmi untuk mengunduh Docker Desktop](assets/bab-01-gambar-05.png)

Setelah proses instalasi selesai, Docker Desktop dijalankan untuk memastikan aplikasinya dapat terbuka dan Docker Engine berada dalam kondisi aktif. Antarmuka utama Docker Desktop menyediakan akses terhadap container, image, volume, log, serta konfigurasi runtime yang digunakan selama pengembangan.

![Gambar 5. Antarmuka utama Docker Desktop setelah instalasi](assets/bab-01-gambar-06.png)

Agar perintah Docker dapat digunakan dari distribusi Ubuntu, integrasi WSL diaktifkan melalui menu Settings → Resources → WSL Integration. Opsi *Enable integration with my default WSL distro* diaktifkan, distribusi Ubuntu-24.04 dipilih, kemudian perubahan diterapkan melalui *Apply & Restart*. Konfigurasi ini memungkinkan Docker CLI di dalam WSL berkomunikasi dengan Docker Engine yang dikelola oleh Docker Desktop.

![Gambar 6. Pengaktifan integrasi Docker Desktop dengan Ubuntu pada WSL](assets/bab-01-gambar-07.png)

Setelah integrasi aktif, seluruh dependensi diverifikasi dari terminal WSL. Hasil pemeriksaan menunjukkan Docker Client dan Server versi 29.7.2, Docker Compose versi v5.4.0, Git versi 2.43.0, OpenSSL versi 3.0.13, dan curl versi 8.5.0. Perintah Docker SecurityOptions juga menghasilkan informasi seccomp dengan profil bawaan serta cgroup namespace. Pencatatan versi ini menjadi evidence kondisi awal laboratorium dan diperlukan apabila hasil praktikum selanjutnya perlu direproduksi atau dibandingkan.

![Gambar 7. Verifikasi versi dependensi dan Docker SecurityOptions](assets/bab-01-gambar-08.png)

Struktur direktori laboratorium kemudian dibuat menggunakan perintah `mkdir`. Direktori `app` digunakan untuk berkas aplikasi, `policy` untuk kebijakan, `reports` untuk hasil pemeriksaan, `sbom` untuk Software Bill of Materials, dan `keys` untuk material kunci yang digunakan pada eksperimen. Perintah `ls -l` digunakan untuk memastikan seluruh subdirektori telah terbentuk. Karena direktori ditempatkan pada filesystem Windows yang dipasang melalui `/mnt/d`, informasi izin yang tampil perlu dibaca sesuai karakteristik mount WSL dan tidak langsung dianggap setara dengan permission Linux pada filesystem native.

![Gambar 8. Struktur direktori baseline laboratorium DevSecOps](assets/bab-01-gambar-09.png)

## Analisis Praktikum

Praktikum berhasil membangun baseline laboratorium menggunakan WSL 2 dengan distribusi Ubuntu 24.04. Keberhasilan ini dibuktikan oleh status distribusi yang tercatat pada `wsl -l -v`, tersedianya terminal Ubuntu, serta kemampuan Docker CLI di dalam WSL untuk berkomunikasi dengan Docker Engine pada Docker Desktop. Versi setiap dependensi juga telah dicatat sehingga lingkungan awal memiliki informasi yang cukup untuk digunakan sebagai acuan pada eksperimen berikutnya.

Untuk memverifikasi fungsi dasar Docker, dijalankan perintah `docker run hello-world`. Docker terlebih dahulu mencari image hello-world secara lokal, kemudian mengunduhnya dari registry karena image tersebut belum tersedia. Setelah image berhasil diunduh, Docker membuat dan menjalankan container yang menampilkan pesan bahwa instalasi bekerja dengan benar. Hasil ini membuktikan konektivitas antara Docker client dan daemon, kemampuan menarik image, serta kemampuan membuat dan menjalankan container di lingkungan WSL.

![Gambar 9. Hasil pengujian container hello-world pada WSL](assets/bab-01-gambar-10.png)

Struktur direktori yang telah dibuat membantu memisahkan aplikasi, kebijakan, laporan, SBOM, dan material kunci. Pemisahan tersebut mendukung pengelolaan evidence yang lebih teratur. Secara keseluruhan, baseline yang dibangun telah memenuhi kebutuhan awal praktikum dan menyediakan landasan yang lebih konsisten untuk kegiatan DevSecOps selanjutnya.

## Evaluasi & Latihan Mandiri

**1. Mengapa DevSecOps tidak dapat direduksi menjadi penambahan scanner pada pipeline?**

DevSecOps tidak dapat dipahami hanya sebagai penambahan alat pemindai pada pipeline karena scanner hanyalah salah satu alat untuk menemukan indikasi kelemahan keamanan. DevSecOps merupakan pendekatan yang mengintegrasikan keamanan ke seluruh siklus hidup perangkat lunak, mulai dari perencanaan, penulisan kode, proses build, pengujian, rilis, deployment, hingga pemantauan ketika aplikasi telah beroperasi. Penerapannya juga mencakup kolaborasi antartim, pembagian tanggung jawab, kebijakan keamanan, manajemen risiko, proses perbaikan temuan, dan penyimpanan evidence yang dapat diaudit.

Scanner memang dapat menghasilkan temuan, tetapi hasil tersebut belum memberikan manfaat apabila tidak terdapat kriteria yang menentukan apakah pipeline harus dihentikan, siapa yang bertanggung jawab memperbaiki temuan, berapa lama perbaikan harus diselesaikan, dan bagaimana pengecualian risiko diberikan. Tanpa proses tersebut, scanner hanya menghasilkan daftar masalah yang berpotensi diabaikan atau justru menghambat proses pengembangan karena terlalu banyak false positive.

Hal ini juga terlihat dalam praktikum yang dilakukan. Penetapan baseline menggunakan WSL 2, Ubuntu 24.04, Docker Desktop, pencatatan versi dependensi, pemeriksaan SecurityOptions, dan pengujian container hello-world merupakan bagian dari upaya membangun lingkungan yang konsisten dan dapat diverifikasi. Aktivitas tersebut tidak melakukan pemindaian kerentanan, tetapi tetap penting dalam DevSecOps karena menyediakan konteks teknis dan evidence awal untuk pengujian berikutnya. Dengan demikian, DevSecOps merupakan kombinasi antara manusia, proses, teknologi, kebijakan, dan pengelolaan risiko, bukan sekadar kumpulan scanner.

**2. Evidence apa yang membedakan klaim kontrol dari kontrol yang benar-benar terverifikasi?**

Evidence yang membedakan klaim kontrol dari kontrol yang benar-benar terverifikasi adalah bukti yang menunjukkan bahwa kontrol tersebut telah dijalankan terhadap objek tertentu, pada waktu tertentu, menggunakan konfigurasi dan versi tool yang dapat diketahui. Sebuah pernyataan seperti "Docker telah terpasang dan dapat digunakan" masih berupa klaim apabila tidak disertai bukti. Klaim tersebut menjadi terverifikasi ketika terdapat output `docker version`, informasi Docker Client dan Server, serta hasil eksekusi container yang menunjukkan bahwa Docker benar-benar bekerja.

Dalam laporan praktikum, terdapat beberapa evidence yang mendukung kondisi baseline laboratorium. Output `wsl -l -v` membuktikan bahwa Ubuntu 24.04 telah terpasang dan menggunakan WSL versi 2. Output versi menunjukkan bahwa lingkungan menggunakan Docker Client dan Server 29.7.2, Docker Compose v5.4.0, Git 2.43.0, OpenSSL 3.0.13, dan curl 8.5.0. Hasil `docker run hello-world` membuktikan bahwa Docker client dapat berkomunikasi dengan daemon, mengambil image dari registry, membuat container, dan menjalankannya. Selain itu, hasil SecurityOptions menunjukkan bahwa daemon melaporkan penggunaan profil seccomp bawaan dan cgroup namespace.

Namun, setiap evidence hanya dapat mendukung klaim sesuai ruang lingkupnya. Keberhasilan menjalankan hello-world tidak membuktikan bahwa seluruh container telah menerapkan hardening. Demikian pula, keluaran SecurityOptions hanya menunjukkan mekanisme keamanan yang tersedia atau dilaporkan oleh daemon, bukan membuktikan bahwa setiap workload telah menggunakan pengguna non-root, filesystem read-only, pembatasan capability, atau pengamanan jaringan. Klaim bahwa direktori `reports`, `sbom`, dan `keys` tidak dapat diakses melalui web juga memerlukan evidence tambahan berupa konfigurasi web server, lokasi document root, dan izin akses.

Evidence yang baik seharusnya dapat ditelusuri ke target yang diperiksa, waktu pelaksanaan, versi tool, konfigurasi atau aturan yang digunakan, hasil pemeriksaan, dan keputusan tindak lanjut. Screenshot dapat digunakan sebagai bukti visual dalam laporan, tetapi sebaiknya tetap didukung oleh output asli yang dapat diperiksa atau diproses kembali.

**3. Bagaimana shared responsibility memengaruhi ownership risiko dan tindak lanjut temuan?**

Shared responsibility berarti keamanan menjadi tanggung jawab bersama seluruh pihak yang terlibat dalam proses pengembangan dan pengoperasian perangkat lunak. Meskipun demikian, tanggung jawab bersama tidak berarti setiap orang mengerjakan tugas keamanan yang sama atau bahwa ownership risiko menjadi tidak jelas. Setiap risiko dan temuan tetap harus memiliki pemilik yang bertanggung jawab mengambil tindakan sesuai dengan perannya.

Developer bertanggung jawab menerapkan praktik penulisan kode yang aman dan memperbaiki kelemahan pada aplikasi. DevOps bertanggung jawab menyediakan pipeline, build environment, Docker daemon, registry, dan lingkungan deployment yang aman. Security engineer bertugas menyusun threat model, aturan pemeriksaan, kebijakan keamanan, serta membantu melakukan triage terhadap temuan. Product owner atau risk owner menentukan prioritas bisnis dan memutuskan apakah suatu risiko dapat diterima untuk sementara. Auditor atau bagian governance kemudian menilai apakah kontrol dan evidence yang tersedia telah memadai.

Dalam konteks praktikum, pengguna bertanggung jawab memastikan WSL, Ubuntu, Docker Desktop, dan dependensi telah dikonfigurasi dengan benar serta menyimpan output sebagai evidence. Akan tetapi, apabila ditemukan kelemahan pada Docker daemon atau mekanisme keamanan host, tindak lanjutnya tidak selalu menjadi tanggung jawab pengguna atau developer seorang diri. Tim platform perlu memperbaiki konfigurasi lingkungan, sedangkan tim keamanan perlu menentukan risiko dan kontrol yang sesuai.

Setiap temuan sebaiknya memiliki informasi mengenai pemilik, tingkat risiko, tindakan perbaikan, batas waktu, kriteria penyelesaian, dan jalur eskalasi. Jika temuan belum dapat segera diperbaiki, pengecualian atau waiver harus mencantumkan alasan, risk owner, kontrol kompensasi, dan tanggal kedaluwarsa. Dengan demikian, shared responsibility memperluas kepedulian terhadap keamanan, sedangkan ownership memastikan bahwa setiap risiko benar-benar memiliki pihak yang bertanggung jawab menindaklanjutinya.
