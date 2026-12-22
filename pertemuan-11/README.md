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
## 3. Implementasi Operasi READ dan Penyajian Data (`index.php`)
- Menjalankan kueri `SELECT * FROM tbl_kontak_2611500002` menggunakan `mysqli_query()` dan memeriksa kegagalan kueri.
- Mengambil setiap baris hasil kueri menjadi larik asosiatif `$dataKontak` menggunakan perulangan `while ($baris = mysqli_fetch_assoc($hasil))`.
- Menampilkan seluruh data kontak pada bagian `#hasilKontak` menggunakan perulangan `foreach` serta mengamankan keluaran HTML menggunakan fungsi `bersihkan()` (`htmlspecialchars()`) dan `nl2br()` untuk kolom `pesan`.
- Menangani kondisi tabel kosong menggunakan percabangan `if (count($dataKontak) > 0)` untuk menampilkan pesan `Belum ada data kontak yang tersimpan.`.
## 4. Hasil Pengujian Aktual
- **Koneksi Basis Data:** Pengujian koneksi berhasil terhubung ke `db_pwd_2611500002`; pengujian simulasi nama basis data salah berhasil menampilkan pesan `Koneksi ke basis data gagal.`.
- **Kueri SELECT & Penyajian Data:** Halaman `pertemuan-11/index.php` berhasil mengambil dan menampilkan seluruh data dari `tbl_kontak_2611500002`. Saat tabel dikosongkan sementara, halaman menampilkan pesan `Belum ada data kontak yang tersimpan.`.
- **Ekspor SQL:** Basis data `db_pwd_2611500002` telah diekspor ulang ke `pertemuan-11/db_pwd_2611500002.sql`.