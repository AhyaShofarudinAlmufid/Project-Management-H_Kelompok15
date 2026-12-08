# Project-Management-H_Kelompok15 (ViewTicket)

## Anggota Kelompok
1. Ahya Shofarudin Almufid (250605110025)
2. Syahrial Azrul Yuska (250605110024)
3. Mochamad Ustadi Wahyu Saputra  (250605110197)

# Panduan Pengujian & Restore Proyek ViewTicket (Untuk Dosen / Penguji)

Dokumen ini berisi panduan bagi **Dosen / Penguji** untuk memulihkan (*restore*) dan menguji aplikasi **ViewTicket** (sistem penjualan tiket konser berbasis **Odoo 19** dengan mata uang IDR dan fitur E-Ticket QR) menggunakan lingkungan **Docker** yang sudah tersedia di perangkat penguji.

---

## 1. File di Repositori & Fungsinya

* **`[nama_file_backup].zip`** — File *backup* bawaan Odoo yang memuat struktur database PostgreSQL sekaligus berkas `filestore` (gambar, poster, dan aset media). File ini digunakan untuk me-*restore* database beserta datanya secara utuh.
* **`filestore.zip`** — Arsip cadangan direktori `filestore` Odoo.
* **`odoo.conf`** — Referensi konfigurasi layanan Odoo (port, direktori data, dan parameter sistem).

---

## 2. Langkah Restore Database di Docker (Via Browser)

1. Unduh file **`[nama_file_backup].zip`** dari repositori ini ke perangkat Anda.
2. Pastikan *container* **Odoo 19** dan **PostgreSQL** di Docker Anda sudah berjalan.
3. Buka *browser* lalu akses halaman **Database Manager** Odoo sesuai port Docker Anda (contoh: `http://localhost:10019/web/database/manager` atau `http://localhost:8069/web/database/manager`).
4. Klik **Restore Database**, lalu isi data berikut:
   * **Master Password:** Masukkan *Master Password* instance Odoo milik Anda.
   * **File:** Pilih file **`[nama_file_backup].zip`** yang sudah diunduh.
   * **Database Name:** Masukkan nama database baru yang belum dipakai (misalnya `viewticket_uji`).
   * **Neutralize:** **Jangan dicentang** (biarkan kosong) agar fitur dan alur aplikasi berjalan normal saat diuji.
5. Klik **Continue / Restore** dan tunggu hingga proses selesai serta database baru muncul pada daftar database Odoo.

---

## 3. Akses Website, Login, & Pembuatan Akun Mandiri

Setelah database hasil *restore* dipilih sebagai database aktif, penguji dapat mengakses sistem melalui dua jalur berikut:

### A. Login dengan Akun yang Sudah Tersedia (Backend / Admin & Pengujian)
Di Odoo, akun tersimpan di dalam database. Untuk masuk ke halaman *login* (`http://localhost:[PORT_ODOO]/web/login`) atau mengakses fitur *backend*, gunakan kredensial yang sudah terdaftar di database:
* **Email / Login:** `[isi_email_atau_login_uji_coba]`
* **Password:** `[isi_password_uji_coba]`

### B. Membuat Akun Sendiri Lewat Fitur Sign Up (Sisi Website)
Apabila opsi **Free sign up** diaktifkan pada pengaturan **Website → Configuration → Settings → Customer Account** sebelum *backup* dibuat (atau langsung di database hasil *restore*), pengunjung/dosen dapat membuat akun baru sendiri:
1. Buka halaman utama website (`http://localhost:[PORT_ODOO]/`).
2. Klik **Sign in**, lalu pilih tautan **Sign up / Create an account**.
3. Isi nama, email, dan *password* baru untuk mendaftar.

> **Catatan penting:** Akun yang dibuat melalui fitur **Sign Up** di halaman website berstatus sebagai **Portal user** (akun pengguna/pembeli website), bukan *Administrator* / *Internal user* untuk membuka menu konfigurasi *backend* Odoo. Untuk pemeriksaan menu *backend*, gunakan akun admin/penguji yang disediakan pada poin **A**.

---

## 4. Catatan Tambahan Jika Terkendala
* **Halaman `/web/database/manager` tidak muncul:** Pastikan `list_db = True` aktif pada file `odoo.conf` di *container* Odoo Anda, lalu *restart* *container*.
* **Gambar/aset tidak muncul:** Pastikan file yang di-*restore* adalah file *backup* `.zip` lengkap (bukan hanya *dump* SQL), atau salin isi `filestore.zip` ke folder `filestore/[nama_database]` sesuai `data_dir` Odoo di Docker Anda.
