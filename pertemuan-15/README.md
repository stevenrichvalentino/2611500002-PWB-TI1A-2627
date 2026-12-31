# PWD Pertemuan 15 (DELETE melalui POST dan Integrasi CRUD)

## Identitas Pengembangan
- Mata kuliah: Pemrograman Web Dasar
- Pertemuan: 15
- Topik: CRUD DELETE melalui POST dan Persiapan UAS
- Mahasiswa: Steven Rich Valentino (2611500002)
- Direktori pengembangan: `pertemuan-15/`
- Baseline: Kode final P14 (`pertemuan-14/`)

## B.1 Pemeriksaan Artefak P14
- Status aplikasi: Dapat dijalankan
- Fitur READ: Data berhasil ditampilkan
- Fitur CREATE: Berhasil
- Fitur UPDATE: Berhasil
- Fitur DELETE: Belum tersedia pada baseline P14
- Status pemeriksaan: Berhasil
- Catatan kendala: Tidak ada.

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan
- Berkas tersedia: `index.php`, `fungsi.php`, `koneksi.php`, `script.js`, `style.css`, `img/foto-profil.jpeg`
- Layanan: Apache dan MySQL berjalan
- Status pemeriksaan: Berhasil
- Catatan kendala: Tidak ada.

## B.3 Pemeriksaan Basis Data dan Tabel Kontak
- Basis data: `db_pwd_2611500002`
- Tabel: `tbl_kontak_2611500002` (`id` INT PRIMARY KEY AUTO_INCREMENT)
- Status pemeriksaan: Berhasil
- Catatan kendala: Tidak ada.

### Tahap C Memahami Konsep dan Alur Operasi DELETE
- Operasi: DELETE berdasarkan primary key (`id`)
- Metode pengiriman: POST setelah konfirmasi pengguna
- Pemrosesan: Validasi primary key dan MySQLi Prepared Statement
- Penanganan hasil: PRG dan flash message berbasis session
- Status: Alur operasi DELETE telah dipahami.

### D.1 Menambahkan Aksi DELETE
- Berkas: `index.php`
- Aksi yang diizinkan: `tambah`, `update`, `hapus`
- Status: Selesai.

### D.2 Validasi Primary Key DELETE
- Variabel: `$idInput` dan `$idHapus` (`FILTER_VALIDATE_INT`, minimum `1`)
- Pengujian fungsional: Dilakukan pada tahap G.
- Status: Selesai.

### E. Menjalankan Operasi DELETE
- Kueri: `DELETE FROM tbl_kontak_2611500002 WHERE id = ?` (tipe `i`, `mysqli_stmt_affected_rows()`, `mysqli_stmt_close()`)
- Pengujian fungsional: Dilakukan pada tahap G.
- Status: Selesai.

### F. Menerapkan PRG dan Flash Message
- Pengalihan: `index.php#contact` + `exit`, flash message berbasis session (`form_errors`, `status_validasi`) + `unset()`
- Pengujian fungsional: Dilakukan pada tahap G.
- Status: Selesai.

### G. Menambahkan Formulir DELETE
- Berkas: `index.php` dan `style.css`
- Formulir: POST dengan `aksi=hapus`, `id`, dan konfirmasi `confirm()`
- Tampilan: Tombol Edit dan Delete sejajar pada setiap record
- Pengujian pembatalan penghapusan: Berhasil
- Pengujian penghapusan & flash message (`Data berhasil dihapus.`): Berhasil
- Pemeriksaan persistensi setelah reload: Berhasil
- Status: Selesai.

### H. Persiapan UAS
- Ruang lingkup: CRUD satu tabel (`tbl_kontak_2611500002`)
- Materi: HTML, CSS, PHP, MySQLi Prepared Statement, validasi, session, PRG, Git/GitHub
- Durasi UAS: 100 menit | Lingkungan: Laragon/localhost | Pengumpulan: GitHub & LMS
- Status: Persiapan teknis dan materi telah diperiksa.

### I. Penugasan Pertemuan 15
- Ekspor basis data `db_pwd_2611500002.sql` ditempatkan di `pertemuan-15/`
- Status: Selesai.
