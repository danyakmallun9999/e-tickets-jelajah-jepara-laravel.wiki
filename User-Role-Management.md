# 🛡️ Manajemen Hak Akses (User Roles)

Sistem Jelajah Jepara menggunakan sistem otorisasi berbasis **Role-Based Access Control (RBAC)** yang ditenagai oleh paket `spatie/laravel-permission`. Dengan sistem ini, menu navigasi dan batasan aksi setiap *user* dapat dikontrol secara ketat.

## 👥 Daftar Peran (Roles) Utama

Terdapat empat level *Role* administratif yang tersedia di dalam sistem:

### 1. Super Admin
- **Deskripsi**: Merupakan tingkat tertinggi. Memiliki akses mutlak (bypass) terhadap seluruh fitur dan fungsi aplikasi.
- **Tugas Utama**: Mengelola *user* lain (membuat akun, mengubah *password*), mengatur konfigurasi sistem (*Hero Section*, *Footer*), dan mengelola data inti seperti kategori wisata.
- **Akun Default**: `admin@jepara.go.id` (Dibuat saat *seeder* dijalankan pertama kali).

### 2. Admin Wisata
- **Deskripsi**: Dikhususkan untuk staf atau instansi yang fokus mengelola pariwisata.
- **Tugas Utama**: 
  - Menambah, mengedit, dan menghapus Destinasi Wisata.
  - Memantau penjualan tiket dan pesanan.
  - Melihat laporan pendapatan dan statistik kunjungan.
- **Batasan**: Tidak bisa mengakses menu pengaturan sistem (*Settings*) dan manajemen *user*.
- **Akun Default**: `wisata@jepara.go.id`

### 3. Admin Berita
- **Deskripsi**: Bertugas sebagai *content creator* atau tim humas.
- **Tugas Utama**:
  - Menulis dan mempublikasikan Artikel / Berita Pariwisata.
  - Mengelola Agenda / *Event* bulanan.
  - Mengelola halaman Warisan Budaya (Culture) dan Kuliner lokal.
  - Mengelola Pengumuman *Pop-up*.
- **Batasan**: Tidak memiliki akses ke data tiket dan laporan keuangan.
- **Akun Default**: `berita@jepara.go.id`

### 4. Pengelola Wisata (Pemeriksa Tiket Lapangan)
- **Deskripsi**: Petugas yang berada langsung di lokasi loket pintu masuk wisata.
- **Tugas Utama**:
  - Melakukan *Scan* QR Code dari *e-ticket* pengunjung.
  - Memvalidasi status tiket (apakah tiket sah, sudah digunakan, atau kedaluwarsa).
- **Batasan**: Hanya diberikan akses ke halaman pemindai (*scanner*) tiket. Tidak bisa mengubah konten *website*.

---

## 🛠️ Cara Mendaftarkan Akun Admin Baru

Jika Anda login sebagai **Super Admin**, Anda dapat membuat akun petugas baru:
1. Di *Sidebar* kiri, klik menu **Pengguna (Users)**.
2. Klik tombol **Tambah Pengguna**.
3. Isi data profil petugas (Nama, Email, dan Password).
4. Pada bagian opsi **Role / Hak Akses**, pilih satu atau lebih peran yang sesuai dengan tugasnya (misal: pilih *Admin Wisata*).
5. Klik **Simpan**.

Petugas yang baru didaftarkan dapat langsung melakukan login dan secara otomatis akan melihat tampilan dasbor (*dashboard*) yang telah disesuaikan (*tailored*) dengan perannya.