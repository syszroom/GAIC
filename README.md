# GAIC Website — Static Prototype

Website statis awal untuk proyek GAIC (General AI Computing / Umbrella System).

## Menjalankan secara lokal
1. Ekstrak ZIP.
2. Buka `index.html` di browser, atau jalankan server lokal:
   - Python: `python -m http.server 8000`
   - Buka `http://localhost:8000`

## Deploy ke DigitalOcean App Platform (Static Site)
1. Upload isi folder ini ke repository GitHub.
2. Di DigitalOcean pilih **Create → App Platform**.
3. Hubungkan GitHub dan pilih repository serta branch (misalnya `main`).
4. Pilih komponen **Static Site**.
5. Pastikan source directory sesuai lokasi `index.html` (kosong jika di root).
6. Klik **Create Resources** dan tunggu build/deploy selesai.

## Catatan
- Ini hanya website statis/prototype tampilan.
- Belum ada backend, database, autentikasi, pembayaran, model AI, atau fitur GAIC penuh.
- Tidak menyatakan GAIC sudah online; alamat publik baru tersedia setelah deployment berhasil.
- Tautan Google Fonts memerlukan koneksi internet; sistem font cadangan tetap digunakan jika offline.
