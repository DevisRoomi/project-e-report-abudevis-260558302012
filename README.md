# E-Report — Sistem Pengaduan & Dokumentasi Infrastruktur Sipil

**Tugas Proyek Semester 1 — TRPL (Teknologi Rekayasa Perangkat Lunak)**  
**Nama Mahasiswa:** Abu Devis Jalaluddin Rumi  
**NIM:** 260558302012  
**Repository:** `project-e-report-abudevis-260558302012`

---

## Deskripsi Singkat

**E-Report** adalah aplikasi pengaduan masyarakat berbasis web yang dibangun menggunakan **Laravel 13** dan **Livewire 4** untuk memfasilitasi warga dalam melaporkan aspirasi, aduan lingkungan, serta kerusakan infrastruktur sipil kepada admin/dinas secara transparan, tertib, dan akuntabel.

Aplikasi ini dikembangkan mengacu pada modul kurikulum [Tutorial E-Report (10 Part)](https://modul-e-report.netlify.app/) dan diperluas dengan standar keamanan, validasi ketat, pengujian otomatis, serta antarmuka responsif.

## Fitur Utama

### Warga
- **Registrasi & Autentikasi Aman**: Pendaftaran akun warga dan login dengan proteksi *rate limiting* untuk mencegah *brute force*.
- **Pengaduan & Bukti Foto**: Formulir pengaduan dengan validasi tanggal kejadian (tidak boleh di masa depan), penghitung karakter (*live character counter*), dan unggah bukti foto aman (`JPG`, `JPEG`, `PNG`, `WEBP` maks. 5 MB) lengkap dengan indikator progres unggah serta pratinjau *lightbox*.
- **Manajemen Laporan**: Riwayat laporan dengan paginasi, halaman detail pengaduan, salin tautan berbagi, serta fitur edit dan hapus khusus untuk aduan berstatus `pending`.
- **Profil & Keamanan Akun**: Kelola nama lengkap, nomor WhatsApp, alamat, foto profil (unggah, ganti, atau hapus), serta ubah password dengan konfirmasi password saat ini.
- **Dashboard Ringkas**: Ringkasan statistik total aduan berdasarkan status (`pending`, `proses`, `selesai`) dan akses cepat membuat aduan baru.

### Admin
- **Dashboard Rekapitulasi**: Statistik *real-time* jumlah seluruh pengaduan, total warga terdaftar, dan distribusi laporan per status.
- **Pencarian, Filter & Pengurutan**: Cari laporan berdasarkan judul atau nama pelapor, filter per status, urutkan (terbaru/terlama), dan reset filter dalam satu klik.
- **Alur Status Berjenjang**: Pembaruan status laporan secara terkontrol (`pending` → `proses` → `selesai`) yang diamankan dengan *database transaction* dan *row locking* (`ComplaintManager`).
- **Detail, Cetak & Ekspor Laporan**: Tinjau detail pengaduan beserta foto lampiran dan kontak/alamat pelapor, cetak lembar disposisi (*print-friendly*), serta ekspor rekapitulasi laporan ke format Excel (`.xls`).

### Keamanan & Pengalaman Pengguna (UX)
- **Otorisasi Ketat**: Pemisahan peran `warga` dan `admin` melalui middleware `EnsureRole`, pembatasan kepemilikan melalui `LaporanPolicy`, proteksi *mass-assignment*, serta *escaping* XSS.
- **Halaman Error Kustom & Umpan Balik**: Halaman error kustom (`403`, `404`, `419`, `500`), notifikasi *toast* global, dan indikator koneksi terputus (`wire:offline`).

## Teknologi yang Digunakan

- **Backend**: PHP 8.4+, Laravel 13 (`^13.17`), Livewire 4 (`^4.4`)
- **Frontend**: Blade Components, Alpine.js, Tailwind CSS v4 (CDN), Lucide Icons
- **Database**: SQLite (default lokal & pengujian otomatis) atau MySQL
- **Desain & Identitas Visual**: Editorial Wine & Stone (`#4A151C`, `#F7F4EE`, `#C59B27`), custom SVG logo `<x-civic-logo />`
- **Testing & Code Style**: Pest 5 (`^5.3`) / PHPUnit 13 (41 tests, 198 assertions — 100% passed), Laravel Pint

## Struktur Folder

```text
project-e-report-abudevis-260558302012/
├── app/
│   ├── Http/
│   │   ├── Controllers/        # Controller (LogoutController)
│   │   └── Middleware/         # Middleware otorisasi peran (EnsureRole)
│   ├── Livewire/
│   │   ├── Admin/              # Dashboard, daftar & detail laporan admin
│   │   ├── Auth/               # Komponen Login & Register
│   │   └── Warga/              # Dashboard, CRUD laporan & profil warga
│   ├── Models/                 # Model Eloquent (User, Laporan)
│   ├── Policies/               # Kebijakan otorisasi (LaporanPolicy)
│   ├── Providers/              # Service Provider aplikasi
│   ├── Services/               # Logika bisnis transaksi (ComplaintManager)
│   └── Support/                # Utilitas pengelolaan file gambar (StoredImage)
├── bootstrap/                  # Bootstrap aplikasi & konfigurasi routing/middleware
├── config/                     # Konfigurasi Laravel & aplikasi (ereport.php)
├── database/
│   ├── factories/              # Factory untuk testing & data demo
│   ├── migrations/             # Skema tabel users, laporans, cache, jobs
│   └── seeders/                # AdminSeeder, DemoSeeder, DatabaseSeeder
├── lang/id/                    # Lokalisasi pesan validasi & paginasi Bahasa Indonesia
├── public/                     # Entry point web & aset gambar teroptimasi
├── resources/views/
│   ├── components/             # Komponen Blade (badge-status, civic-logo)
│   ├── errors/                 # Halaman error kustom (403, 404, 419, 500)
│   ├── exports/                # Template ekspor Excel (.xls)
│   ├── layouts/                # Layout aplikasi & autentikasi
│   └── livewire/               # View komponen Livewire (admin, auth, warga)
├── routes/                     # Definisi route web & console
├── storage/                    # Penyimpanan file unggahan, log, dan cache
└── tests/                      # Pengujian otomatis Pest / PHPUnit
```

## Prasyarat Sistem

- **PHP** `>= 8.4.1` (dengan ekstensi `pdo_sqlite` atau `pdo_mysql`, `gd`, `fileinfo`, `mbstring`, `xml`)
- **Composer** `2.x`
- **Git**
- *(Opsional)* **MySQL / MariaDB** jika ingin menggunakan database MySQL selain SQLite bawaan

## Langkah Menjalankan Project

1. **Clone repository**:
   ```bash
   git clone https://github.com/DevisRoomi/project-e-report-abudevis-260558302012.git
   cd project-e-report-abudevis-260558302012
   ```

2. **Install dependensi PHP**:
   ```bash
   composer install
   ```
   *(Catatan: `npm install` bersifat opsional karena styling Tailwind CSS v4 dimuat langsung melalui CDN.)*

3. **Konfigurasi file environment (`.env`)**:
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
   *(Di Windows PowerShell, gunakan `copy .env.example .env`.)*

   Buka file `.env` dan isi kredensial akun admin bawaan (**wajib**: password minimal 12 karakter dengan kombinasi huruf besar, huruf kecil, angka, dan simbol):
   ```env
   ADMIN_EMAIL=admin@ereport.test
   ADMIN_PASSWORD="Admin@EReport2026!"
   ```

   **Pilihan Database:**
   - **Opsi 1 — SQLite (Tercepat, default pada `.env.example`)**:
     Tidak perlu konfigurasi database tambahan. Pastikan file `database/database.sqlite` ada (jika belum, jalankan `php -r "touch('database/database.sqlite');"`).
   - **Opsi 2 — MySQL**:
     Buat database baru (misalnya `e-report`), lalu ubah bagian database di `.env`:
     ```env
     DB_CONNECTION=mysql
     DB_HOST=127.0.0.1
     DB_PORT=3306
     DB_DATABASE=e-report
     DB_USERNAME=root
     DB_PASSWORD=
     ```

4. **Migrasi database, storage link, dan seeder admin**:
   ```bash
   php artisan storage:link
   php artisan migrate --seed
   ```
   *(Opsional — hanya untuk lingkungan lokal)* Jika ingin mengisi contoh data warga dan laporan secara otomatis:
   ```bash
   php artisan db:seed --class=DemoSeeder
   ```

5. **Jalankan server lokal**:
   ```bash
   php artisan serve
   ```
   Buka aplikasi di browser pada alamat: `http://localhost:8000`

6. **Menjalankan pengujian otomatis**:
   ```bash
   php artisan test
   ```

## Akun Bawaan (Default Seeder)

- **Admin** (dibuat oleh `AdminSeeder`):
  - **Email:** nilai `ADMIN_EMAIL` pada `.env` (default: `admin@ereport.test`)
  - **Password:** nilai `ADMIN_PASSWORD` pada `.env` (contoh: `Admin@EReport2026!`)
- **Warga**:
  - Dapat mendaftar langsung melalui halaman `/register`, atau menggunakan akun hasil `DemoSeeder`.

---

Lisensi: [MIT](LICENSE)
