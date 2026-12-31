# E-Absen

Aplikasi manajemen absensi karyawan berbasis web yang dibangun menggunakan Laravel 11. Sistem ini mendukung pencatatan absensi masuk dan pulang melalui QR code, pengelolaan data karyawan dan unit kerja, dashboard ringkasan kehadiran, serta laporan absensi dalam format PDF.

## Fitur

- Autentikasi karyawan/admin menggunakan NIP dan kata sandi
- Pemisahan peran `admin` dan `karyawan`
- Pengelolaan data karyawan, termasuk foto profil
- Pengelolaan unit kerja
- Pembuatan sesi absensi berdasarkan tanggal dan rentang waktu
- Absensi masuk dan pulang melalui QR code
- Deteksi keterlambatan absensi masuk
- Penandaan karyawan yang tidak hadir saat sesi absensi ditutup
- Riwayat absensi per karyawan
- Dashboard ringkasan kehadiran
- Ekspor laporan absensi ke PDF
- Pengelolaan profil dan perubahan kata sandi

## Teknologi

- PHP 8.2+
- Laravel 11
- Blade Template
- SQLite/MySQL
- Vite 6
- Tailwind CSS 3
- Bootstrap 5
- Chart.js
- Endroid QR Code
- DomPDF
- Laravel Clockwork

## Persyaratan

Pastikan perangkat telah memiliki:

- PHP 8.2 atau lebih baru
- Composer
- Node.js dan npm
- Ekstensi PHP umum untuk Laravel, termasuk `pdo_sqlite` atau `pdo_mysql`
- SQLite atau database MySQL

## Instalasi

1. Clone repository.

   ```bash
   git clone https://github.com/muhammadega21/e-absen.git
   cd e-absen
   ```

2. Instal dependensi PHP.

   ```bash
   composer install
   ```

3. Instal dependensi frontend.

   ```bash
   npm install
   ```

4. Salin file konfigurasi lingkungan.

   ```bash
   cp .env.example .env
   ```

   Pada Windows Command Prompt:

   ```cmd
   copy .env.example .env
   ```

5. Buat application key.

   ```bash
   php artisan key:generate
   ```

6. Siapkan database. Konfigurasi bawaan menggunakan SQLite.

   ```bash
   php artisan migrate
   ```

   Untuk mengisi data contoh dan akun awal:

   ```bash
   php artisan db:seed
   ```

   Untuk membuat database ulang beserta seluruh data contoh:

   ```bash
   php artisan migrate:fresh --seed
   ```

   Jika menggunakan database MySQL atau PostgreSQL, ubah konfigurasi `DB_*` pada file `.env` sebelum menjalankan migrasi.

7. Jalankan aplikasi.

   ```bash
   composer run dev
   ```

   Perintah tersebut menjalankan Laravel development server, queue listener, log viewer, dan Vite secara bersamaan. Aplikasi dapat diakses melalui URL yang ditampilkan oleh Artisan, umumnya `http://127.0.0.1:8000`.

   Untuk menjalankan server dan aset secara terpisah:

   ```bash
   php artisan serve
   npm run dev
   ```

## Akun Contoh

Seeder menyediakan akun dengan kata sandi default `password`. Gunakan salah satu akun berikut untuk pengujian:

| Peran | NIP | Kata sandi |
| --- | --- | --- |
| Admin | `010629-0001` | `password` |
| Karyawan | `030216-0003` | `password` |

> Ganti kata sandi akun bawaan dan jangan gunakan kredensial tersebut pada lingkungan produksi.

## Konfigurasi Lingkungan

Konfigurasi penting pada file `.env`:

| Variabel | Deskripsi | Nilai bawaan |
| --- | --- | --- |
| `APP_NAME` | Nama aplikasi | `Laravel` |
| `APP_URL` | URL aplikasi | `http://localhost` |
| `APP_ENV` | Lingkungan aplikasi | `local` |
| `APP_DEBUG` | Mode debug | `true` |
| `DB_CONNECTION` | Driver database | `sqlite` |
| `SESSION_DRIVER` | Penyimpanan sesi | `database` |
| `QUEUE_CONNECTION` | Driver queue | `database` |
| `CACHE_STORE` | Penyimpanan cache | `database` |

Untuk penggunaan produksi, gunakan `APP_ENV=production`, `APP_DEBUG=false`, URL aplikasi yang benar, dan database yang aman.

## Struktur Direktori

```text
e-absen/
├── app/
│   ├── Http/Controllers/   # Logika autentikasi, absensi, karyawan, dan profil
│   └── Models/              # Model Eloquent
├── database/
│   ├── migrations/          # Skema database
│   └── seeders/             # Data awal dan akun contoh
├── public/
│   ├── img/                 # Aset gambar dan foto pengguna
│   └── js/                  # JavaScript aplikasi
├── resources/
│   ├── css/                 # Stylesheet
│   ├── js/                  # Entry frontend
│   └── views/               # Blade views
├── routes/
│   └── web.php              # Routing web
├── tests/                   # Pengujian aplikasi
├── .env.example
├── composer.json
├── package.json
└── README.md
```

## Alur Penggunaan

### Admin

1. Masuk menggunakan akun admin.
2. Kelola unit kerja pada menu **Unit Kerja**.
3. Tambahkan atau ubah data karyawan pada menu **Karyawan**.
4. Buat sesi absensi dengan tanggal, rentang waktu masuk, dan rentang waktu pulang.
5. Bagikan QR code sesi kepada karyawan.
6. Tutup sesi absensi untuk menandai karyawan yang belum mengisi absensi sebagai tidak hadir.
7. Unduh laporan absensi dalam format PDF.

### Karyawan

1. Masuk menggunakan NIP dan kata sandi.
2. Buka halaman absensi dan pindai QR code sesi yang tersedia.
3. Ambil absensi masuk atau pulang sesuai rentang waktu yang aktif.
4. Perbarui profil atau kata sandi dari halaman profil.

## Pengujian

Jalankan pengujian aplikasi dengan:

```bash
php artisan test
```

atau:

```bash
./vendor/bin/phpunit
```

## Build Frontend

Untuk menghasilkan aset frontend produksi:

```bash
npm run build
```

## Pengembangan

Format kode PHP menggunakan Laravel Pint:

```bash
./vendor/bin/pint
```

## Catatan

- Koneksi internet diperlukan untuk memuat beberapa aset atau dependensi eksternal yang dirujuk oleh tampilan aplikasi.
- Pastikan zona waktu dan rentang jam absensi sesuai kebutuhan organisasi.
- Data SQLite bawaan berada pada `database/database.sqlite`.

## Kontribusi

Kontribusi dapat dilakukan dengan membuat issue atau pull request. Sebelum mengirim perubahan, pastikan pengujian dan format kode telah dijalankan.

## Lisensi

Kode menggunakan dependensi dengan lisensi masing-masing. Repository saat ini belum menyertakan file lisensi proyek tersendiri.

## Pengembang

**Muhammad Ega Dermawan**

- GitHub: [muhammadega21](https://github.com/muhammadega21)
- Portfolio: [mhdegadermawan.vercel.app](https://mhdegadermawan.vercel.app/)
