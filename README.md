# Sistem Informasi Museum Berbasis Web

Aplikasi web sistem informasi museum berbasis **PHP Native** dan **MySQL** untuk menyajikan informasi profil museum, katalog koleksi, agenda acara (*event*), serta informasi kunjungan, dilengkapi dengan panel admin untuk pengelolaan data.

## Fitur Utama

### Pengunjung
- **Beranda** (`index.php`): Ringkasan informasi museum, koleksi unggulan, dan agenda acara.
- **Katalog Koleksi** (`koleksi.php`): Daftar dan detail koleksi museum.
- **Agenda Acara** (`event.php`): Informasi *event* dan kegiatan museum.
- **Informasi Kunjungan** (`kunjungan.php`): Jadwal, lokasi, dan panduan kunjungan.
- **Tentang Museum** (`tentang.php`): Profil dan sejarah singkat museum.

### Admin
- **Autentikasi** (`admin/login.php`, `admin/logout.php`): Login dan logout pengelola.
- **Dashboard** (`admin/dashboard.php`): Ringkasan data koleksi dan *event*.
- **Kelola Koleksi** (`admin/koleksi_manage.php`): Tambah, ubah, dan hapus data koleksi.
- **Kelola Event** (`admin/event_manage.php`): Tambah, ubah, dan hapus data acara.

## Tech Stack
- **Backend**: PHP Native
- **Database**: MySQL (`museum_db`)
- **Frontend**: HTML, CSS, JavaScript

## Cara Menjalankan (XAMPP)

1. Pastikan proyek berada di dalam folder `htdocs`, misalnya:
   ```text
   c:\xampp\htdocs\museum
   ```
2. Buka **XAMPP Control Panel**, lalu jalankan **Apache** dan **MySQL**.
3. Buka `http://localhost/phpmyadmin` di browser, buat database baru bernama `museum_db`.
4. Import file `museum_db.sql` ke dalam database `museum_db`.
5. Sesuaikan konfigurasi koneksi jika diperlukan pada `includes/koneksi.php`.
6. Akses aplikasi melalui browser:
   - **Halaman Pengunjung**: `http://localhost/museum/`
   - **Halaman Admin**: `http://localhost/museum/admin/login.php`
