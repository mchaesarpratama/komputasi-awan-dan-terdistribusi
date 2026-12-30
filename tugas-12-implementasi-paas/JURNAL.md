# Jurnal Proses — Tugas 12

## Persiapan & Uji Lokal (Tahap 1 — Orang 1)
- **Pelaksana:** Didit Septa Putra (103072400071)
- **Implementasi `app/app.py`:**
  - Mengisi konstanta `NAMA_KELOMPOK` dengan identitas lengkap Kelompok FoodGo beserta nama dan NIM keempat anggota.
  - Melengkapi route `/` agar mengembalikan halaman HTML ringkas yang menampilkan `NAMA_KELOMPOK`, waktu server saat ini (`datetime.datetime.now()`), serta tautan ke endpoint `/health`.
  - Melengkapi route `/health` agar mengembalikan respons JSON (`jsonify`) berisi `status: "ok"`, `service: "foodgo-paas-flask"`, `kelompok`, dan `timestamp` dalam format ISO-8601.
  - Mempertahankan pembacaan `PORT` dari environment variable (`int(os.environ.get("PORT", 5000))`) dan `app.run(host="0.0.0.0", port=port)` agar siap dideploy ke platform PaaS.
- **Lingkungan & Hasil Uji Lokal (Windows, `Asus17`, Python 3.14.3):**
  - Membuat virtual environment di `app/venv` menggunakan `py -m venv venv` (folder `venv/` dipastikan terabaikan oleh `.gitignore` sehingga tidak ikut ter-commit).
  - Memasang dependensi dari `app/requirements.txt` (`flask==3.0.3`, `gunicorn==22.0.0` beserta dependensi turunannya) — selesai tanpa error.
  - Menjalankan `python app.py`: server Flask berjalan pada `0.0.0.0` (`http://127.0.0.1:5000` / `http://localhost:5000`).
  - Uji `GET /` (`curl.exe -i http://localhost:5000/`): mengembalikan `HTTP/1.1 200 OK` (`text/html; charset=utf-8`) dengan nama kelompok dan waktu server yang valid.
  - Uji `GET /health` (`curl.exe -i http://localhost:5000/health`): mengembalikan `HTTP/1.1 200 OK` (`application/json`) dengan `{"status": "ok", ...}` beserta `timestamp`.
  - **Bukti:** [`bukti/01-uji-lokal.png`](bukti/01-uji-lokal.png).
- **Kendala lokal & solusi:**
  - Alias `python` di PATH Windows sempat mengarah ke Microsoft Store, sehingga pembuatan virtual environment dilakukan memakai `py -m venv venv` dan pengujian dijalankan menggunakan interpreter di dalam `app/venv`.

## Platform PaaS dipilih (Tahap 2 - Orang 2)
- **Pelaksana (Tahap 2 — Orang 2):** Alif Rifqi Pratama (103072400133)
- **Nama platform & alasan:** PythonAnywhere (Beginner), karena gratis tanpa kartu kredit. Render dicoba lebih dulu, tetapi meminta kartu saat deploy.
- **Langkah konfigurasi:**
  1. Membuka console Bash, lalu `git clone https://github.com/kaizone787/komputasi-awan-dan-terdistribusi`.
  2. `cd komputasi-awan-dan-terdistribusi/tugas-12-implementasi-paas/app`
  3. `mkvirtualenv --python=/usr/bin/python3.10 venv`
  4. `pip install -r requirements.txt` (pengganti Build Command).
  5. Tab Web: Add a new web app → Manual configuration → Python 3.10.
  6. Source code: `/home/alifrifqipratama/komputasi-awan-dan-terdistribusi/tugas-12-implementasi-paas/app`
  7. Virtualenv: `/home/alifrifqipratama/.virtualenvs/venv`
  8. File WSGI (pengganti Start Command): menambahkan folder app ke `sys.path`, lalu `from app import app as application`.
  9. Klik Reload.
- **Bukti:** [`02`](bukti/02-dashboard-config.png), [`03`](bukti/03-build-log.png), [`04`](bukti/04-app-live.png).

## Kendala saat deploy
- Repo tidak muncul di daftar Render karena berada di akun GitHub lain; diatasi lewat tab Public Git Repository.
- Render meminta kartu kredit; diatasi dengan pindah ke PythonAnywhere.

## Link aplikasi aktif
- https://alifrifqipratama.pythonanywhere.com
- https://alifrifqipratama.pythonanywhere.com/health

## Verifikasi Akhir & Final QA (Tahap 4 — Orang 4)
- **Pelaksana:** Muhammad Chaesar Pratama (103072400119)
- **Uji ulang URL publik (30 Desember 2026):**
  - `GET https://alifrifqipratama.pythonanywhere.com/` → `HTTP 200 OK` (menampilkan judul tugas, nama & NIM keempat anggota Kelompok FoodGo, waktu server `2026-12-30 10:10:41`, dan tautan `/health`).
  - `GET https://alifrifqipratama.pythonanywhere.com/health` → `HTTP 200 OK` (`status: "ok"`, `service: "foodgo-paas-flask"`, `kelompok`, dan `timestamp`).
- **QA berkas & bukti:**
  - `app/app.py` bebas dari `# TODO` sisa; `app/requirements.txt` mengunci `flask==3.0.3` dan `gunicorn==22.0.0`; tidak ada folder `venv/` yang ikut ter-commit.
  - Seluruh bukti `01-uji-lokal.png` s.d. `04-app-live.png` tersedia dan dapat dibaca (catatan: `02-dashboard-config.png` merupakan konfigurasi Render saat percobaan awal sebelum beralih ke PythonAnywhere karena kartu kredit, sedangkan `03-build-log.png` dan `04-app-live.png` menunjukkan proses instalasi & aplikasi live di PythonAnywhere).
  - Seluruh Analisis 1–3 dan Tabel Kontribusi Kelompok telah lengkap di `README.md`, tanpa placeholder tersisa di `README.md` maupun `JURNAL.md`.
  - Keempat anggota tercatat di `git log` dan rilis akhir ditandai dengan tag `tugas-12-submit`.

## Log Penggunaan AI (Level 2)

> Wajib diisi sesuai kebijakan Level 2 di [`../RUBRIK-UMUM.md`](../RUBRIK-UMUM.md). Tulis "Tidak memakai AI" pada baris pertama jika memang tidak dipakai. Hanya untuk brainstorming ide/outline — bukan untuk kode/analisis/teks akhir.

| Tanggal | Tool AI | Prompt yang diberikan | Ringkasan saran/ide AI | Bagaimana diolah jadi tulisan/kode sendiri |
|---|---|---|---|---|
| 2026-12-25 | Gemini | "Bantu orientasi pengerjaan Tahap 1 (Orang 1) Tugas 12 sesuai pembagian tugas: struktur implementasi route Flask `/` dan `/health`, uji lokal `venv`, dan checklist handoff ke Orang 2" | Memberikan panduan urutan pengerjaan Tahap 1, contoh struktur respons HTML/JSON untuk endpoint Flask yang kompatibel dengan PaaS (`PORT` env var & `0.0.0.0`), serta checklist verifikasi `venv` dan bukti uji lokal | Menyesuaikan `NAMA_KELOMPOK`, format respons `/` dan `/health` di `app/app.py`, melakukan instalasi `venv` dan pengujian langsung di `http://localhost:5000` pada mesin `Asus17`, mengambil bukti `bukti/01-uji-lokal.png`, serta mencatat hasil dan kendala aktual di `JURNAL.md` |
| 2026-12-30 | Gemini | "Bantu orientasi Tahap 3 Tugas 12: langkah verifikasi URL publik dan kerangka poin perbandingan tabel Shared Responsibility PaaS (PythonAnywhere) vs IaaS (Tugas 11)" | Memberikan urutan verifikasi endpoint `/` dan `/health`, kerangka poin perbandingan konkret (OS patching, runtime Python, web server, port publik, TLS/HTTPS), serta konsep dasar Shared Responsibility | Menguji langsung URL live `alifrifqipratama.pythonanywhere.com` dan `/health` dari perangkat sendiri, mencocokkan poin perbandingan dengan konfigurasi aktual PythonAnywhere dan Tugas 11, lalu menyusun sendiri tabel serta penjelasan Analisis 2 di `README.md` |
| 2026-12-30 | Gemini | "Bantu susun outline Tahap 4 (Orang 4) Tugas 12: poin keterbatasan PaaS terhadap library OS/driver kustom dibanding IaaS (Tugas 11), tabel kontribusi, dan checklist Final QA" | Memberikan kerangka poin dampak keterbatasan akses `root`/`apt` di PaaS, kriteria kapan IaaS/kontainer custom lebih tepat, serta daftar periksa Final QA sebelum tagging | Memverifikasi langsung URL publik, keempat screenshot bukti, dan `git log`; menulis Analisis 3 dan Tabel Kontribusi Kelompok di `README.md` sesuai kondisi aktual proyek PythonAnywhere & Tugas 11; mencatat hasil QA serta membuat tag `tugas-12-submit` |
