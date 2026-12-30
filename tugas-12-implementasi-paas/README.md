# Tugas 12 (Pekan 12) — Implementasi PaaS

**Materi terkait:** Platform as a Service (PaaS).

## Studi Kasus

Pengembang FoodGo ingin fokus menulis **kode aplikasi Python** tanpa mau mengurus sistem operasi server, *patching* keamanan, atau konfigurasi web server — inilah nilai jual utama PaaS dibanding IaaS (Tugas 11).

## Catatan Biaya (Baca Sebelum Mulai)

Berbeda dari tugas lain di repo ini, tugas ini **memang perlu mendaftar akun** di penyedia PaaS — tapi tetap **gratis, tanpa tagihan**, selama kalian pakai tingkatan *free tier* dan tidak memasukkan data kartu pembayaran ke fitur berbayar. Rekomendasi platform yang **tidak meminta kartu kredit sama sekali** untuk tier gratis:

- **[Render](https://render.com/)** — free tier "Web Service", cukup daftar pakai akun GitHub, tidak perlu kartu kredit.
- **[PythonAnywhere](https://www.pythonanywhere.com/)** — free tier "Beginner", tidak perlu kartu kredit.

Jika kelompok kalian ingin coba platform lain (Railway, Fly.io, dll.) yang mungkin meminta verifikasi kartu, itu **pilihan opsional dan risiko kalian sendiri** — pastikan paham batas *free tier*-nya dan set budget alert, jangan sampai tertagih. Dosen **tidak mewajibkan** platform yang meminta kartu kredit.

## Tugas Kelompok

1. Gunakan skeleton aplikasi web sederhana di `app/app.py` (Flask) — lengkapi TODO agar aplikasi menampilkan info dasar (mis. nama kelompok, waktu server, dan endpoint `/health`).
2. **Uji lokal dulu** sebelum deploy:
   ```bash
   cd app
   python3 -m venv venv && source venv/bin/activate
   pip install -r requirements.txt
   python3 app.py
   # buka http://localhost:5000
   ```
3. Deploy ke platform PaaS pilihan kalian (ikuti tutorial resmi platform tsb — umumnya: hubungkan repo GitHub kalian, platform otomatis build & jalankan tanpa kalian mengatur OS/web server).
4. Catat **link aplikasi yang aktif** (URL publik) di `README.md`.
5. Tulis analisis: apa saja yang **tidak perlu kalian urus sendiri** dibanding jika ini dideploy manual sebagai IaaS di Tugas 11 (mis. OS patching, instalasi web server, konfigurasi port, TLS/HTTPS otomatis).

## Analisis yang Wajib Ditulis di `README.md`

1. Link aplikasi yang aktif + screenshot aplikasi diakses dari browser.
2. Tabel perbandingan **tanggung jawab kalian vs tanggung jawab platform** (kaitkan ke *Shared Responsibility* yang akan dibahas lebih dalam di Tugas 14).
3. Apa yang terjadi jika aplikasi kalian butuh **library sistem operasi khusus** yang tidak didukung platform PaaS (mis. driver khusus) — jelaskan kapan justru IaaS/kontainer custom (Tugas 11) lebih tepat dibanding PaaS.

## Struktur Submission

```
tugas-12-implementasi-paas/
├── README.md      # Link aplikasi aktif + analisis
├── JURNAL.md       # Kendala saat deploy (error build, dsb)
├── app/
│   ├── app.py
│   └── requirements.txt
└── bukti/          # Screenshot aplikasi live + dashboard platform PaaS
```

## Rubrik Penilaian (Tugas 12)

| Komponen | Bobot | Kriteria |
|---|---|---|
| Aplikasi berhasil di-deploy & aktif | 40% | Link diakses dosen/asisten dan benar-benar berfungsi saat penilaian |
| Analisis tanggung jawab PaaS vs IaaS | 30% | Perbandingan konkret, bukan definisi umum |
| Bukti proses deploy | 15% | Screenshot dashboard platform, log build |
| Proses & kontribusi kelompok | 15% | `JURNAL.md`, commit history |

## Batasan Penggunaan AI (Level 2)

Kebijakan **Level 2 (AI Assisted Idea Generation & Structuring)** berlaku — lihat [`../RUBRIK-UMUM.md`](../RUBRIK-UMUM.md). Boleh bertanya ke AI langkah umum deploy ke platform PaaS untuk orientasi awal; **tidak boleh** meminta AI menuliskan isi `# TODO` di `app/app.py` atau menuliskan analisis akhir tanggung jawab PaaS vs IaaS. Catat pemakaian AI di "Log Penggunaan AI" pada `JURNAL.md`.

- Karena hasil akhirnya adalah link publik yang bisa dicek langsung, dosen/asisten akan mengakses aplikasi kalian **secara langsung saat penilaian** — pastikan tetap aktif (tidak di-sleep karena tidak dipakai lama, atau kalian tahu cara membangunkannya) sampai jadwal penilaian selesai.
- `JURNAL.md` wajib mencatat langkah konfigurasi apa saja yang dilakukan di dashboard platform (bukan cuma "klik deploy") beserta screenshot tiap langkah penting di `bukti/`.

# Hasil Pengerjaan Kelompok FoodGo

## Analisis 1 — Link Aplikasi Aktif + Screenshot Browser

- **Platform:** PythonAnywhere (Beginner)
- **URL aplikasi:** https://alifrifqipratama.pythonanywhere.com
- **Health check:** https://alifrifqipratama.pythonanywhere.com/health

![Aplikasi FoodGo live di browser](bukti/04-app-live.png)

## Analisis 2 — Verifikasi Akses Publik & Perbandingan Tanggung Jawab (PaaS vs IaaS)

### Verifikasi Akses Publik (Tahap 3)
Dilakukan pengecekan ulang secara mandiri oleh Wirajalu Setyonegoro Wibowo (103072400094) dari perangkat terpisah untuk memastikan aplikasi yang sudah di-deploy di PythonAnywhere benar-benar bisa diakses publik:
- **`/` (`https://alifrifqipratama.pythonanywhere.com`)**: Bisa dibuka tanpa kendala (`200 OK`), halaman menampilkan judul tugas, daftar anggota Kelompok FoodGo, waktu server saat itu, dan link ke `/health`.
- **`/health` (`https://alifrifqipratama.pythonanywhere.com/health`)**: Mengembalikan respons `200 OK` berupa JSON yang sesuai (`status: "ok"`, `service: "foodgo-paas-flask"`, data kelompok, serta `timestamp`).
- **Catatan *Cold Start / Sleep*:** Di *free tier* PythonAnywhere (Beginner), aplikasi langsung merespons tanpa jeda *cold start* yang terasa. Cuma perlu diingat, web app di akun gratis ini punya masa aktif 3 bulan, jadi harus di-*extend* manual lewat dashboard kalau sudah mendekati batas waktu supaya tidak mati sendiri.

### Tabel Perbandingan Tanggung Jawab (Kelompok vs Platform PaaS)

| Komponen | Tanggung Jawab Kelompok (FoodGo) | Tanggung Jawab Platform (PythonAnywhere) | Bedanya dengan IaaS (Tugas 11) |
|---|---|---|---|
| **Kode Aplikasi & Dependensi** | Menulis kode Flask (`app/app.py`), mendaftarkan library di `requirements.txt`, dan mengatur file WSGI biar aplikasi terbaca. | Menyediakan ruang eksekusi (*environment*) dan *storage* untuk menjalankan file proyek. | Sama-sama diurus kelompok, tapi di IaaS kemarin kita juga harus siapkan folder dan struktur servernya dari awal. |
| **OS & *Patching* Keamanan** | Tidak mengurus sama sekali (tidak diberi akses `root`/`sudo`). | Mengurus sistem operasi Linux, pembaruan kernel, dan *security patch* secara berkala. | Di IaaS Tugas 11, kita harus menentukan *image* OS sendiri (`ubuntu:22.04`) dan melakukan update paket sistem secara manual. |
| **Runtime Python** | Memilih versi Python (3.10) di menu Web dan membuat `venv` lewat *Bash console*. | Sudah menyediakan berbagai versi Python beserta *tool* pendukungnya (`mkvirtualenv`, `pip`) yang tinggal pakai. | Di IaaS, instalasi runtime dan dependensi sistem harus dijalankan sendiri lewat skrip *provisioning*. |
| **Web Server** | Cukup mengedit file WSGI untuk mengarahkan `sys.path` ke folder `app` dan mengimpor objek `app`. | Mengatur web server, *reverse proxy*, manajemen worker, sampai *routing* request HTTP di belakang layar. | Di IaaS, instalasi dan konfigurasi web server (seperti Nginx/Apache/Gunicorn) sepenuhnya jadi tanggungan kita. |
| **Manajemen Port Publik** | Tidak perlu buka-tutup port atau setting *firewall*. | Mengatur jaringan, *firewall*, dan mengekspos aplikasi langsung lewat port web standar (80/443). | Di IaaS, kita harus mengatur *port mapping* dan akses jaringan sendiri supaya layanan bisa diakses dari luar. |
| **TLS/HTTPS & Domain** | Langsung memakai alamat yang diberikan (dan bisa mengaktifkan *Force HTTPS* dari dashboard). | Otomatis menyediakan subdomain (`alifrifqipratama.pythonanywhere.com`) lengkap dengan sertifikat SSL/TLS (HTTPS). | Di IaaS, kalau mau pakai HTTPS harus urus domain dan pasang sertifikat SSL sendiri (misalnya pakai Certbot). |

### Kaitan dengan Model *Shared Responsibility*
Kalau dikaitkan dengan konsep ***Shared Responsibility***, pembagian kerja antara pengguna dan penyedia *cloud* di PaaS jelas jauh lebih ringan di sisi pengguna dibanding IaaS. Di **IaaS (Tugas 11)**, penyedia cuma mengurus infrastruktur dasarnya saja; mulai dari OS, *patching*, pengaturan port, sampai web server masih harus kita kerjakan sendiri.

Sementara di **PaaS (Tugas 12)** pakai PythonAnywhere, semua urusan di bawah level aplikasi—mulai dari OS, *runtime* Python, web server, manajemen port publik, sampai HTTPS otomatis—sudah diambil alih oleh platform. Kelompok FoodGo tinggal fokus mengurus **kode aplikasi (`app/app.py`), daftar dependensi (`requirements.txt`), data, dan konfigurasi WSGI**. Dampaknya, proses *deploy* jadi jauh lebih ringkas dan kita tidak perlu repot *troubleshooting* konfigurasi server.

## Analisis 3 — Keterbatasan PaaS: Library Sistem Operasi Khusus & Kapan IaaS Lebih Tepat

### Apa yang Terjadi jika Aplikasi Butuh Library OS Khusus atau Driver Kustom?
Pada platform PaaS seperti **PythonAnywhere (Beginner)**, kelompok tidak diberi hak akses `root`/`sudo` dan tidak bisa menjalankan manajer paket OS (seperti `apt install`) secara bebas. Karena itu, apabila aplikasi FoodGo berkembang dan membutuhkan:
- **Library sistem operasi (C/shared library) atau versi tertentu** yang tidak tersedia di image platform (misalnya dependensi native untuk pengolahan gambar/PDF berat seperti `poppler`, `tesseract`, `libgdal`, atau versi OpenSSL tertentu),
- **Driver hardware/database kustom** (misalnya driver ODBC proprietary, driver GPU/CUDA untuk inferensi model ML), atau
- **Ekstensi kernel / layanan sistem latar belakang** (seperti `systemd`, cron sistem penuh, daemon *custom*, atau *firewall/network tuning* level rendah),

maka aplikasi **tidak bisa dipasang atau dijalankan sebagaimana mestinya di PaaS**. Proses instalasi paket Python di `venv` akan gagal saat kompilasi (*build error* karena header/library `.so` tidak ditemukan), atau aplikasi akan crash saat runtime (`ImportError` / `OSError`). Solusi sementara seperti mencari *pre-compiled wheel* pun sering tidak berhasil jika bergantung pada library sistem yang dikunci oleh platform.

### Kapan IaaS atau Kontainer Custom (Tugas 11) Lebih Tepat daripada PaaS?
Pendekatan **IaaS / kontainer custom** (seperti `Dockerfile` berbasis `ubuntu:22.04` dan `provision.sh` pada Tugas 11) lebih tepat dipilih dibandingkan PaaS ketika:
1. **Membutuhkan kendali penuh atas OS dan dependensi sistem:** Bebas memilih base OS, menginstal paket `apt`, driver khusus, maupun mengunci versi library native secara presisi agar *reproducible* di semua mesin.
2. **Menjalankan arsitektur atau proses non-standar:** Misalnya aplikasi membutuhkan *background worker*, *cron job* kustom (seperti skenario backup otomatis terjadwal di Tugas 11), banyak *port* jaringan non-HTTP, atau protokol khusus (TCP/UDP/gRPC).
3. **Kepatuhan keamanan, isolasi, atau regulasi jaringan:** Organisasi perlu mengatur *firewall*, VPC privat, enkripsi, atau *logging/monitoring* di level host/OS secara mandiri tanpa bergantung pada batasan *multi-tenant* PaaS.
4. **Efisiensi biaya pada skala besar / kontrol sumber daya ketat:** Saat beban kerja sudah besar dan stabil, VM/kontainer IaaS memberi keleluasaan menentukan spesifikasi CPU, RAM, *storage*, dan penjadwalan sendiri.

Sebaliknya, untuk layanan web standar seperti aplikasi Flask sederhana pada Tugas 12 yang cukup memakai paket Python murni dari PyPI, **PaaS tetap lebih unggul** karena memangkas beban konfigurasi dan pemeliharaan server secara signifikan.

## Tabel Kontribusi Kelompok

| Nama | NIM | Kontribusi |
|---|---|---|
| Didit Septa Putra | 103072400071 | Melengkapi `NAMA_KELOMPOK`, route `/` dan `/health` di `app/app.py`; melakukan uji lokal dengan `venv` (`bukti/01-uji-lokal.png`); menulis catatan awal Tahap 1 dan Log Penggunaan AI di `JURNAL.md` |
| Alif Rifqi Pratama | 103072400133 | Menyiapkan dan melakukan deploy aplikasi Flask ke **PythonAnywhere (Beginner)** tanpa kartu kredit; menyimpan bukti proses deploy (`bukti/02-dashboard-config.png`, `bukti/03-build-log.png`, `bukti/04-app-live.png`); mencatat langkah konfigurasi dashboard & kendala di `JURNAL.md`; menulis **Analisis 1** di `README.md` |
| Wirajalu Setyonegoro Wibowo | 103072400094 | Memverifikasi akses publik endpoint `/` dan `/health` secara mandiri; menulis **Analisis 2** (tabel perbandingan tanggung jawab Kelompok vs Platform PaaS, kaitan dengan *Shared Responsibility*, dan perbandingan dengan Tugas 11) di `README.md`; mencatat Log Penggunaan AI di `JURNAL.md` |
| Muhammad Chaesar Pratama | 103072400119 | Menulis **Analisis 3** (dampak kebutuhan library OS khusus/driver kustom di PaaS & kapan IaaS/kontainer custom Tugas 11 lebih tepat) serta **Tabel Kontribusi Kelompok** di `README.md`; melengkapi catatan QA & Log Penggunaan AI di `JURNAL.md`; melakukan verifikasi ulang URL publik, Final QA, dan membuat git tag `tugas-12-submit` |

---