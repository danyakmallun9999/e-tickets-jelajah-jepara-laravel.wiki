# ⚙️ Panduan Instalasi (Installation Guide)

Panduan ini ditujukan bagi **Developer** atau **IT Support** untuk melakukan *setup* aplikasi Jelajah Jepara di lingkungan *development* (lokal) maupun *production*.

## 📌 Persyaratan Sistem (System Requirements)
Sebelum memulai instalasi, pastikan server atau komputer lokal Anda telah memenuhi spesifikasi berikut:
- **PHP**: Versi 8.2 atau lebih baru.
- **Composer**: Versi 2.x.
- **Node.js**: Versi 18.x atau 20.x ke atas (beserta NPM).
- **Database**: MySQL (v8+) atau MariaDB (v10.6+) — *Wajib mendukung ekstensi spasial/GIS untuk fitur pemetaan.*
- Ekstensi PHP yang dibutuhkan: `BCMath`, `Ctype`, `JSON`, `Mbstring`, `OpenSSL`, `PDO`, `Tokenizer`, `XML`.

---

## 🛠️ Langkah-Langkah Instalasi (Local Development)

### 1. Clone Repository
Buka terminal dan lakukan *cloning* repositori aplikasi ini:
```bash
git clone https://github.com/danyakmallun9999/e-tickets-jelajah-jepara-laravel.git
cd e-tickets-jelajah-jepara-laravel
```

### 2. Install Dependensi (Backend & Frontend)
Instal paket PHP melalui Composer dan paket JavaScript melalui NPM:
```bash
composer install
npm install
```

### 3. Konfigurasi Environment (`.env`)
Salin file konfigurasi *template* bawaan menjadi file `.env` aktif:
```bash
cp .env.example .env
```
Setelah itu, *generate* kunci enkripsi aplikasi:
```bash
php artisan key:generate
```

Buka file `.env` di teks editor (seperti VS Code) dan sesuaikan konfigurasi *database* Anda:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nama_database_anda
DB_USERNAME=root
DB_PASSWORD=password_database_anda
```

### 4. Setup Keamanan Seeder (Penting!)
Untuk mencegah celah keamanan, pembuatan akun *Super Admin* pertama kali membutuhkan *password* yang disetel dari `.env`. Tambahkan baris berikut di file `.env` Anda:
```env
# Password untuk akun Super Admin utama (Wajib disetel!)
INITIAL_ADMIN_PASSWORD=PasswordRahasiaAnda123!

# Password untuk akun admin sampel lainnya (Opsional, untuk testing)
SAMPLE_ADMIN_PASSWORD=password
```

### 5. Migrasi Database & Seeding Data
Jalankan perintah ini untuk membangun struktur *database* beserta pengisian data awal (*dummy data*, akun admin, kategori, dan tempat wisata sampel):
```bash
php artisan migrate:fresh --seed
```
*Catatan: Anda akan melihat hasil generate akun dan informasi login default di konsol terminal Anda setelah perintah ini selesai.*

### 6. Link Storage Media
Agar gambar yang diunggah dapat diakses oleh publik, buat tautan (symlink) dari direktori `storage` ke direktori `public`:
```bash
php artisan storage:link
```

### 7. Jalankan Server Development
Buka dua tab terminal. 
Di terminal pertama, jalankan *local server* Laravel:
```bash
php artisan serve
```
Di terminal kedua, jalankan *compiler* Vite untuk memproses *asset frontend* (Tailwind CSS, JS):
```bash
npm run dev
```

Aplikasi kini dapat diakses melalui browser di alamat: **`http://localhost:8000`**

---

## 🚀 Panduan Deployment (Production)

Langkah untuk *production* mirip dengan di atas, dengan beberapa tambahan untuk optimalisasi:
1. Pastikan variabel lingkungan `APP_ENV` bernilai `production` dan `APP_DEBUG` bernilai `false`.
2. Jangan jalankan `npm run dev`, melainkan jalankan **`npm run build`** untuk menghasilkan *file asset* yang telah dikompresi.
3. Jalankan optimasi *cache* Laravel:
   ```bash
   php artisan config:cache
   php artisan route:cache
   php artisan view:cache
   ```
4. Pastikan folder `storage` dan `bootstrap/cache` memiliki izin baca-tulis (775) untuk pengguna *web server* (misal: `www-data`).