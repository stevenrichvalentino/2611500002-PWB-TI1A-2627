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