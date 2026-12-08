# Project-Management-H_Kelompok15

Cara Menjalankan & Restore Database Demo (Untuk Dosen / Penguji)

Panduan ini disusun agar dosen atau penguji dapat menjalankan layanan Odoo di lingkungan Docker masing-masing dan me-restore file backup database demo pada port 10019 (http://localhost:10019).

Prasyarat

Docker & Docker Compose sudah terpasang dan berjalan di perangkat/server penguji.

File repositori ini sudah di-clone atau diunduh (Download ZIP) ke direktori kerja lokal, termasuk file backup database berformat .zip (serta odoo.conf dan filestore.zip jika diperlukan).

Port 10019 di perangkat/server penguji tidak sedang dipakai aplikasi lain (atau disesuaikan pada pemetaan port container Odoo, misalnya 10019:8069).

Langkah 1: Menjalankan Layanan Odoo di Port 10019

Pastikan layanan Odoo dan PostgreSQL di Docker milik penguji sudah aktif dan terhubung ke port 10019:

Jika menggunakan konfigurasi/skrip Docker milik penguji, pastikan port Odoo diarahkan ke 10019 sehingga dapat diakses melalui:
http://localhost:10019

Tunggu beberapa saat hingga layanan Odoo selesai melakukan booting dan siap menerima koneksi HTTP.

(Catatan: Jika menggunakan odoo.conf dari repositori ini, sesuaikan jalur direktori seperti data_dir atau addons_path agar sesuai dengan struktur folder di dalam container Docker penguji).

Langkah 2: Restore Database Demo di Database Manager

Buka browser lalu akses halaman Database Manager pada port 10019:
http://localhost:10019/web/database/manager

Klik tombol Restore Database.

Klik Choose File / Select File dan pilih file backup .zip database demo dari repositori ini.

Masukkan Master Password Odoo milik penguji.

Ketik Database Name baru (misalnya demo_viewticket_10019) agar tidak menimpa database lain yang sudah ada.

Centang opsi This database was moved / copied jika diminta oleh Odoo, lalu klik Continue / Restore.

Tunggu hingga proses restore selesai tanpa pesan error dan nama database baru tampil di daftar database.

Langkah 3: Membuka & Memeriksa Aplikasi / Website Demo

Akses Halaman Utama / Website:
http://localhost:10019

Akses Halaman Login Odoo:
http://localhost:10019/web/login

Login / Email: [isi_akun_login_demo]

Password: [isi_password_demo]

Catatan Tambahan

Apabila hanya terdapat filestore.zip terpisah tanpa file backup .zip gabungan, ekstrak filestore.zip ke folder filestore database terkait di lingkungan Odoo penguji lalu sesuaikan hak akses foldernya.

Jika proses restore melalui browser terkendala batas ukuran unggahan atau timeout, file .zip dapat diekstrak untuk me-restore dump SQL ke PostgreSQL dan menempatkan folder filestore secara langsung sesuai konfigurasi 
