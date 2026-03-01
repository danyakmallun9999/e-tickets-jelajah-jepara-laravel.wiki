# 🎛️ Manajemen Fitur (Feature Flags)

Aplikasi Jelajah Jepara dilengkapi dengan sistem **Feature Flags (Toggles)**. Fitur ini memungkinkan Super Admin atau Developer untuk mengaktifkan (menyalakan) atau menonaktifkan (mematikan) fitur-fitur besar tanpa perlu merombak *source code*.

Semua pengaturan ini dilakukan murni melalui file **`.env`** di direktori utama (root) proyek.

---

## 🎟️ Sistem E-Ticketing
Anda dapat mematikan seluruh alur sistem pembelian tiket. Jika fitur ini dinonaktifkan:
- Tombol "Beli Tiket" di halaman publik akan menghilang.
- Menu "Penjualan Tiket", "Laporan Pendapatan", dan "Scan QR Code" di *dashboard admin* akan disembunyikan.
- Rute (URL) yang berkaitan dengan tiket tidak dapat diakses (mengembalikan halaman 404).

**Cara Mengatur:**
Buka file `.env` dan atur variabel `FEATURE_E_TICKET`:
```env
# Untuk menyalakan sistem E-Ticketing
FEATURE_E_TICKET=true

# Untuk mematikan sistem E-Ticketing
FEATURE_E_TICKET=false
```

---

## 🔑 Login Menggunakan Google (SSO)
Aplikasi mendukung proses otentikasi cepat bagi wisatawan menggunakan akun Google. Jika dimatikan, tombol "Masuk dengan Google" pada halaman Login dan Register akan disembunyikan.

**Cara Mengatur:**
Buka file `.env` dan atur variabel `FEATURE_GOOGLE_LOGIN`:
```env
# Menyediakan opsi login Google
FEATURE_GOOGLE_LOGIN=true

# Menyembunyikan opsi login Google
FEATURE_GOOGLE_LOGIN=false
```
*Catatan: Jika fitur ini diaktifkan (`true`), Anda juga wajib mengisi kredensial Google Client ID & Secret di file `.env` (variabel `GOOGLE_CLIENT_ID` dan `GOOGLE_CLIENT_SECRET`).*

---

## ⚠️ Perhatian Penting Setelah Mengubah `.env`
Setiap kali Anda mengubah nilai apa pun di dalam file `.env`, konfigurasi yang tersimpan di dalam *cache* Laravel tidak akan langsung menyadarinya.

**Wajib lakukan pembersihan cache konfigurasi setelah menyimpan file `.env` dengan perintah:**
```bash
php artisan config:clear
```
Jika aplikasi sedang berjalan menggunakan `php artisan serve`, matikan terlebih dahulu (Ctrl+C), lalu jalankan ulang.