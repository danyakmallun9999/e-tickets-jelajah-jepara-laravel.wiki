# 🗄️ Arsitektur Database

Halaman ini berisi referensi teknis bagi **Developer** mengenai struktur inti *database* dan skema tabel penting pada aplikasi Jelajah Jepara.

## 🔗 Relasi Utama (ERD Overview)

Sistem menggunakan model *Relational Database* standar Laravel (Eloquent ORM) dengan beberapa tambahan fitur spasial.

### 1. Tabel `users` dan `roles` (Spatie Permission)
- `users`: Menyimpan data admin, pengelola wisata, dan wisatawan yang *login*.
- `model_has_roles`: Tabel pivot (*pivot table*) yang menghubungkan seorang `user` dengan `role`-nya (Super Admin, Admin Wisata, dll).

### 2. Tabel Destinasi Wisata (`places` / `destinations`)
Merupakan tabel inti (Pusat).
- Atribut penting: `name`, `slug` (sebagai URL), `description`, `latitude`, `longitude`.
- Atribut _flagging_: `is_featured` (unggulan), `is_recommended` (rekomendasi editor), `status` (published/draft).
- Relasi: Memiliki *One-to-Many* dengan tabel `tickets` (jika tempat tersebut berbayar).

### 3. Tabel Transaksi & E-Ticketing (`tickets` & `transactions`)
Ini adalah tabel kritikal yang menangani uang dan validasi tiket.
- **`tickets` (Master Data Tiket)**: Berisi informasi tipe tiket (misal: "Tiket Masuk Dewasa", "Tiket Weekend"), `price` (harga), dan `quota` (stok). Relasi: `place_id`.
- **`transactions` / `orders` (Data Pembelian)**: 
  - Menyimpan histori pembelian oleh pengunjung.
  - `status`: **`PENDING`** (Menunggu pembayaran), **`PAID`** (Lunas), **`EXPIRED`** (Gagal bayar), **`USED`** (Tiket telah disekening/dipakai).
  - `midtrans_transaction_id`: Bukti kode transaksi sah dari Midtrans.
  - `qr_code_token`: *String* acak (UUID) yang dienkripsi ke dalam gambar QR Code. Jika QR Code ini dicocokkan oleh scanner petugas dengan nilai di _database_, maka statusnya akan berubah menjadi `USED`.

### 4. Tabel Konten (`posts`, `events`, `cultures`, `culinaries`)
Menggunakan struktur serupa untuk manajemen konten.
- Semuanya menggunakan kolom bertipe `JSON` atau `TEXT` besar untuk menyimpan susunan data dari komponen **Editor.js**.
- Fitur Multi-bahasa ditangani dengan menyimpan atribut tertentu (seperti *title_id*, *title_en*) atau menggunakan sistem *JSON Translation attribute* (tergantung implementasi model).

## 🚀 Migrasi & Seeder
Jika Anda merombak *database*, pastikan merujuk ke direktori `database/migrations/`.
- File `DatabaseSeeder.php` diatur untuk memanggil *seeder* spesifik seperti `PariwisataSeeder` (pengisi data wisata palsu/awal) dan `FlagshipKarimunjawaSeeder`.
- Pembersihan total dan pengisian data: `php artisan migrate:fresh --seed`.