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
