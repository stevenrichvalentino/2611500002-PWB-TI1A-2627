# PWD Pertemuan 13 — Steven Rich Valentino (2611500002)

## D.3 Pengujian Tautan Edit dan Pengiriman Primary Key
- **Berkas yang diubah:** `index.php` (di dalam perulangan `foreach ($dataKontak as $data)`)
- **Tautan Edit:** `index.php?id=<?= bersihkan($data["id"]); ?>#contact`
- **Hasil pengujian:** Setiap record pada daftar kontak menampilkan tautan `Edit`, mengarahkan URL sesuai nilai `id` record yang diklik, dan menggulir ke bagian `#contact`.
- **Status pengujian:** Berhasil
- **Catatan kendala:** Tidak ada.
## E.4 Pengujian Penerimaan dan Validasi Primary Key melalui GET
- **Filter:** `FILTER_VALIDATE_INT` dengan `min_range => 1` setelah `trim()`
- **Hasil pengujian:** ID bilangan bulat positif lolos validasi (tidak memunculkan `ID data tidak valid.`), sedangkan `abc` dan `0` menampilkan `ID data tidak valid.`.
- **Status pengujian:** Berhasil
- **Catatan kendala:** Tidak ada.
## F.7 Pengujian Pengambilan Satu Record Menggunakan MySQLi Prepared Statement
- **Kueri SELECT:** `SELECT * FROM tbl_kontak_2611500002 WHERE id = ?`
- **Prepared Statement:** `mysqli_prepare()`, `mysqli_stmt_bind_param($stmtEdit, "i", $idValid)`, `mysqli_stmt_execute()`, `mysqli_stmt_get_result()`, `mysqli_fetch_assoc()`, `mysqli_free_result()`, `mysqli_stmt_close()`
- **Hasil pengujian:** ID yang tersedia menampilkan `Data berhasil ditemukan.`, sedangkan ID positif yang tidak ada menampilkan `Data dengan ID tersebut tidak ditemukan.`.
- **Status pengujian:** Berhasil
- **Catatan kendala:** Tidak ada.
## G.1–G.5 Prefill Formulir Edit dan Penonaktifan Submit P13
- **Sumber nilai:** `$modeEdit`, `$recordDitemukan`, `$nilaiForm` (`$dataEdit` saat ditemukan, `$oldInput` saat tambah), dan `$minatForm` (`explode(",", ...)` + `array_map("trim", ...)`)
- **Hasil pengujian:** Data record tampil pada input, textarea, radio, checkbox, dan select; mode tambah tetap punya tombol `Kirim` & `Batal`; mode edit menampilkan keterangan P14 dan mencegah pengiriman formulir.
- **Status pengujian:** Berhasil
- **Catatan kendala:** Tidak ada.
## J. Penugasan Pertemuan 13
- **Direktori proyek:** `pertemuan-13/` (baseline `pertemuan-12/` tetap utuh)
- **Ekspor basis data:** `pertemuan-13/db_pwd_2611500002.sql`
- **Batasan P13:** Pemilihan record via `GET`, validasi ID, `SELECT` Prepared Statement, prefill formulir edit, serta pemeliharaan `CREATE` & `READ` (proses `UPDATE` & `DELETE` belum diterapkan).
- **Status akhir:** Selesai, siap di-push ke GitHub dan dikumpulkan di LMS Atma Luhur.