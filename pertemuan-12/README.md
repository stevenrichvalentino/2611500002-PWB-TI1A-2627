# Pertemuan 12 (P12) - CRUD - CREATE: Penyimpanan Data dengan MySQLi Prepared Statement

- **NIM:** 2611500002
- **Nama:** Steven Rich Valentino
- **Mata Kuliah:** Pemrograman Web Dasar (IS205)

## 1. Persiapan Lingkungan dan Baseline
- Menyalin seluruh artefak dari `pertemuan-11\` ke direktori `pertemuan-12\` tanpa mengubah artefak P11.
- Menambahkan pengaturan karakter koneksi `mysqli_set_charset($koneksi, "utf8mb4");` pada `koneksi.php` serta memperbarui gaya umpan balik pada `style.css`.

## 2. Pemrosesan dan Validasi Data Formulir (`index.php`)
- Mengaktifkan sesi di awal berkas menggunakan `session_start()`.
- Mengambil dan menormalisasi seluruh masukan formulir metode `POST` menggunakan `is_string()` dan `trim()`, serta memfilter pilihan checkbox `minat[]` (`HTML` dan `CSS`).
- Menerapkan validasi sisi peladen untuk seluruh 8 atribut formulir (panjang nama 3–50 karakter, format email, semester 1–14, format tanggal `YYYY-MM-DD`, jenis pesan, minimal satu minat, program studi `SI`/`TI`, dan pesan wajib diisi maksimal 300 karakter).

## 3. Implementasi Operasi CREATE dengan Prepared Statement
- Menyiapkan perintah `INSERT INTO tbl_kontak_2611500002` dengan 8 placeholder (`?`) menggunakan `mysqli_prepare()`.
- Mengikat parameter menggunakan `mysqli_stmt_bind_param()` dengan tipe `"ssisssss"`, mengeksekusi statement via `mysqli_stmt_execute()`, lalu menutupnya dengan `mysqli_stmt_close()`.

## 4. Penerapan PRG, Flash Message, dan Old Input
- Mengarahkan permintaan `POST` kembali ke `index.php#contact` (`header("Location: index.php#contact"); exit;`) untuk mencegah pengiriman ulang data saat halaman dimuat ulang.
- Menyimpan dan menampilkan pesan umpan balik sementara (`$_SESSION["status_validasi"]` dan `$_SESSION["form_errors"]`) serta mempertahankan nilai masukan lama (`$_SESSION["old_input"]`) dengan pengamanan `htmlspecialchars()`.

## 5. Hasil Pengujian Aktual
- **Penyimpanan Data Valid:** Formulir berhasil disimpan ke tabel `tbl_kontak_2611500002`, menampilkan pesan hijau `Data berhasil disimpan ke database.`, dan data baru langsung tampil pada bagian operasi READ.
- **Validasi Sisi Peladen & Old Input:** Pengujian masukan tidak valid menampilkan daftar pesan kesalahan dan mempertahankan isian formulir sebelumnya.
- **Ekspor SQL:** Basis data `db_pwd_2611500002` terbaru telah diekspor ke `pertemuan-12/db_pwd_2611500002.sql`.