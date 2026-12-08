# Project-Management-H_Kelompok15 (ViewTicket)

## Anggota Kelompok
1. Ahya Shofarudin Almufid (250605110025)
2. Syahrial Azrul Yuska (250605110024)
3. Mochamad Ustadi Wahyu Saputra  (250605110197)

## Cara Menjalankan & Restore Database Demo (Untuk Dosen / Penguji)

Panduan ini disiapkan agar dosen atau penguji dapat menjalankan lingkungan Odoo pada port **10019** dan memulihkan (*restore*) data demo beserta *filestore*-nya menggunakan Docker yang sudah tersedia.

### Prasyarat
* **Docker & Docker Compose** sudah terpasang dan aktif di perangkat penguji.
* File repositori / berkas pendukung dari GitHub (`odoo.conf`, `filestore.zip`, dan/atau file *backup* `.zip` database jika tersedia) sudah diunduh ke komputer penguji.

---

### 1. Menjalankan Layanan Odoo di Port `10019`
1. Pastikan layanan **PostgreSQL** dan **Odoo** pada Docker milik penguji sudah berjalan dan terhubung ke port **`10019`** (misalnya pemetaan port `10019:8069`).
2. Jika menggunakan berkas konfigurasi `odoo.conf` dari repositori, sesuaikan direktori data (*data_dir* / *addons_path*) agar sesuai dengan struktur *container* atau *volume* Docker yang digunakan.
3. Buka *browser* dan pastikan halaman awal Odoo dapat diakses melalui:
   * `http://localhost:10019`

---

### 2. Restore Database Demo (.zip)
Gunakan langkah berikut apabila tersedia file *backup* `.zip` bawaan Odoo (yang berisi struktur database PostgreSQL sekaligus *filestore*):

1. Buka halaman **Database Manager** di *browser*:
   `http://localhost:10019/web/database/manager`
2. Klik tombol **Restore Database**.
3. Pilih file *backup* `.zip` yang telah diunduh dari repositori.
4. Masukkan **Master Password** Odoo sesuai pengaturan pada instance Odoo penguji.
5. Ketik **nama database baru** untuk demo (contoh: `viewticket_demo`) agar tidak bentrok dengan database lain yang sudah ada.
6. Klik **Continue / Restore** dan tunggu hingga proses selesai.

*(Catatan: jika repositori hanya memuat `filestore.zip` terpisah tanpa dump/backup database utuh, salin/ekstrak `filestore.zip` ke direktori filestore database terkait sesuai konfigurasi data Odoo di Docker).*

---

### 3. Mengakses Halaman Demo & Login
Setelah proses *restore* selesai, database baru akan muncul pada daftar database Odoo:

* **Tampilan Website / Frontend:** `http://localhost:10019/`
* **Halaman Login Backend / Admin:** `http://localhost:10019/web/login`
  * **Email / Username:** `[isi_email_atau_username_demo]`
  * **Password:** `[isi_password_demo]`

---

### 4. Troubleshooting Singkat
* **Port `10019` tidak dapat dibuka:** Periksa status *container* Docker (`docker ps`), pastikan tidak ada aplikasi lain yang memakai port `10019`, dan cek konfigurasi *port mapping* Docker.
* **Gagal saat *Restore Database*:** Pastikan *Master Password* sudah benar, nama database baru belum dipakai sebelumnya, serta ruang penyimpanan dan izin folder data di Docker mencukupi.
