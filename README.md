# Validasi Cicilan Umroh BTravel · Mode Demo

Aplikasi web sederhana untuk memvalidasi cicilan umroh. Bukti transfer jamaah dicocokkan otomatis dengan mutasi rekening bank, lalu aplikasi membuat rekap dan bukti pembayaran per jamaah.

**Semua data di repo ini fiktif.** Tidak ada data jamaah atau transaksi asli.

## Fitur
- Daftar bukti transfer dengan status: cocok, perlu dicek, bukti ganda, belum ada di mutasi
- Impor mutasi bank dari file .xlsx
- Validasi satu per satu atau sekaligus
- Rekap cicilan dan saldo per jamaah, unduh rekap .xlsx
- Gambar bukti pembayaran harian siap kirim lewat WhatsApp

## Isi repo
- `index.html` — aplikasinya (satu file, tanpa server)
- `panduan.html` — panduan singkat pemakaian
- `bukti/` — foto bukti transfer contoh (fiktif)
- `contoh-mutasi-desember-2026.xlsx` — file mutasi contoh untuk mencoba fitur impor

## Catatan Mode Demo
Versi asli berjalan di Claude dengan penyimpanan data di akun pemilik dan pembacaan foto otomatis oleh AI. Versi demo ini menyimpan data di browser pengguna (localStorage) dan foto baru diisi manual.

Dibuat sebagai Final Project *Claude for Non-Tech Professional* (MBCL Cohort 4) oleh Cilya Marthalena.
