# Pertemuan 11 (P11) - Integrasi PHP-MySQL dengan MySQLi dan Operasi READ

- **NIM:** 2611500002
- **Nama:** Steven Rich Valentino
- **Mata Kuliah:** Pemrograman Web Dasar (IS205)

## 1. Persiapan Lingkungan dan Baseline
- Menyalin seluruh artefak dari `pertemuan-10\` ke direktori `pertemuan-11\` tanpa mengubah artefak P10.
- Memastikan layanan Apache dan MySQL aktif melalui Laragon serta basis data `db_pwd_2611500002` dan tabel `tbl_kontak_2611500002` tersedia di phpMyAdmin.
## 2. Implementasi Koneksi PHP-MySQL (`koneksi.php`)
- Membuat berkas `koneksi.php` dengan parameter koneksi lokal (`localhost`, `root`, password kosong, basis data `db_pwd_2611500002`).
- Mengatur `mysqli_report(MYSQLI_REPORT_OFF)` dan membuat koneksi menggunakan `mysqli_connect()`, disertai penanganan kegagalan menggunakan `if (!$koneksi) { die("Koneksi ke basis data gagal."); }`.
- Mengintegrasikan `koneksi.php` ke halaman utama `index.php` menggunakan `require_once("koneksi.php")`..
