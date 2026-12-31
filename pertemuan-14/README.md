# PWD Pertemuan 14 (UPDATE II)

## Identitas Pengembangan
- Mata kuliah: Pemrograman Web Dasar
- Pertemuan: 14
- Topik: CRUD UPDATE II: Validasi dan Penyimpanan Perubahan Data
- Mahasiswa: Steven Rich Valentino (2611500002)
- Direktori pengembangan: `pertemuan-14/`
- Baseline: Kode final P13 (`pertemuan-13/`)

## B.1 Pemeriksaan Artefak P13
- Status aplikasi: Dapat dijalankan
- Tampilan profil dan navigasi: Berfungsi
- Fitur READ: Data berhasil ditampilkan
- Formulir edit: Data record berhasil ditampilkan
- Fitur CREATE: Berhasil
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
## C. Pemahaman Alur Validasi dan Penyimpanan Perubahan Data
- Status pembelajaran: Selesai
- Perubahan kode: Belum ada pada bagian C.

## D.1 Pemeriksaan Struktur Formulir Edit
- Pencegahan pengiriman pada mode edit: Ditemukan pada baseline, lalu dihapus pada D.2
- Status pemeriksaan: Selesai

## D.2 Mengaktifkan Pengiriman Formulir Edit
- Atribut `onsubmit="return false;"`: Sudah dihapus
- Status: Selesai

## D.3 Menambahkan Aksi Formulir dan Primary Key
- Mode edit (record ditemukan): `aksi=update` dan `id`
- Mode tambah: `aksi=tambah`
- Status: Selesai

## D.4 Pemisahan Tombol Formulir Tambah dan Edit
- Mode edit (record ditemukan): `Simpan Perubahan` dan tautan `Batal` ke `index.php#contact`
- Mode tambah: `Kirim` dan `Batal`
- Record tidak ditemukan: Tombol pengiriman tidak ditampilkan
- Status: Selesai
## E.1 Pemeriksaan Metode Permintaan
- `$_SERVER["REQUEST_METHOD"] === "POST"`: Tetap tersedia
- Status: Selesai

## E.2 Pemeriksaan Aksi Formulir
- Nilai diizinkan: `tambah`, `update` via `in_array()`
- Status: Selesai

## E.3 Validasi Primary Key
- Fungsi: `FILTER_VALIDATE_INT` (`min_range => 1`) untuk `aksi === "update"`
- Status: Selesai

## E.4 Pemeriksaan Penanganan Permintaan Tidak Valid
- Session error, redirect, dan `exit`: Sesuai
- Status: Selesai

## F.1–F.2 Pengambilan & Normalisasi Data Masukan
- `trim()` pada teks, `in_array()` + `array_values(array_unique())` pada `minat`
- Status: Selesai

## F.3 Validasi Data Masukan
- Nama, email, semester, tanggal, jenis pesan, minat, prodi, pesan: Sesuai
- Status: Selesai

## F.4–F.5 Penyusunan `$oldInput` & Penanganan Kesalahan Validasi
- 8 elemen `$oldInput` tersimpan ke `$_SESSION["old_input"]` saat error
- Status: Selesai
## G.1 Pemeriksaan Keberadaan Record
- Kueri: `SELECT id FROM tbl_kontak_2611500002 WHERE id = ?` (tipe `i`)
- Status: Selesai

## G.2–G.3 Penyusunan & Persiapan Kueri UPDATE
- Tabel: `tbl_kontak_2611500002` (8 atribut + `WHERE id = ?`) via `mysqli_prepare()`
- Status: Selesai

## G.4–G.6 Pengikatan, Eksekusi, & Penanganan Kegagalan UPDATE
- Tipe parameter: `ssisssssi` (9 parameter), statement ditutup, kode CREATE dipertahankan
- Status: Selesai
## H.1–H.5 PRG & Flash Message
- Redirect gagal UPDATE: `index.php?id={id}#contact`
- Redirect berhasil UPDATE / CREATE: `index.php#contact`
- Pengelolaan session (`form_errors`, `status_validasi`, `old_input`, `blokir_form`) & `unset()`: Sesuai
- Status: Selesai

## I.1–I.5 Pemertahanan Nilai Masukan & Penanganan ID/Record
- `$hasOldInput` digunakan pada `$nilaiForm` dan `$minatForm`
- PK tidak valid: formulir diblokir (`$blokirForm = true`)
- Record tidak ditemukan: pesan tampil, tombol `Simpan Perubahan` tidak tampil
- Status pengujian: Berhasil

## J.1–J.4 Penyempurnaan Alur & Verifikasi READ
- Pemisahan aksi `tambah`/`update`, kondisi `if (!$blokirForm)`, dan verifikasi hasil UPDATE melalui READ: Berhasil

## K. Penugasan Pertemuan 14
- Ekspor basis data `db_pwd_2611500002.sql` ditempatkan di `pertemuan-14/`
- Status: Selesai