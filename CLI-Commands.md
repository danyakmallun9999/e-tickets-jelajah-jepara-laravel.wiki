# 💻 Daftar Command CLI Kustom

Selain perintah bawaan Laravel (`php artisan serve`, `migrate`, dll), tim pengembang Jelajah Jepara telah menambahkan *Console Commands* kustom (buatan sendiri) untuk mengotomatisasi pekerjaan rutin *server* dan *database*.

Semua perintah ini dijalankan di dalam antarmuka baris perintah (Terminal/Command Prompt) di dalam direktori proyek.

---

## 1. Media Synchronization (`media:sync`)

**Perintah:**
```bash
php artisan media:sync
```

**Fungsi:**
Aplikasi ini memiliki *Gallery Picker* canggih dan banyak fitur unggah gambar (*upload*). Terkadang, saat perpindahan server, atau saat ada *error* ketika mengunggah gambar, bisa terjadi ketidaksinkronan (*desync*) antara file yang ada di direktori `storage/app/public/` dengan *path* (alamat) yang tercatat di dalam *database* relasional.

Perintah `media:sync` akan:
- Memindai seluruh *database* (Tabel tempat wisata, budaya, kuliner, berita) untuk mencari *path* gambar.
- Memeriksa ke dalam *folder storage server* apakah file fisik gambarnya benar-benar ada.
- **[Aksi Tambahan]**: Jika *developer* menambahkan logika "Cleanup", perintah ini juga bisa menghapus gambar-gambar "yatim piatu" (*orphaned files*) di *storage* yang sudah tidak lagi digunakan atau tercatat di *database*, sehingga menghemat *disk space* (kapasitas server).

*Kapan digunakan?*
- Setelah melakukan migrasi server atau pindah *hosting*.
- Secara rutin (misal: 1 bulan sekali via *Cron Job* `Schedule`) untuk membersihkan media.

---

## 2. Pembersihan Konfigurasi Menyeluruh (Optimize)

Bukan perintah buatan khusus, namun ini adalah "Mantra Wajib" di Jelajah Jepara setiap kali Anda mengubah file `.env` (misalnya saat mengubah *Feature Flags* untuk menyalakan/mematikan E-Ticketing):

**Perintah:**
```bash
php artisan optimize:clear
```
(Atau versi panjangnya: `php artisan config:clear`, `route:clear`, `view:clear`, `cache:clear`).

**Fungsi:**
Menghapus seluruh file statis sementara yang dibuat Laravel untuk mempercepat kerja aplikasi. Jika ini tidak dijalankan, perubahan `FEATURE_E_TICKET=true` di file `.env` Anda tidak akan pernah terbaca oleh sistem.

---

## 3. Storage Link (Wajib Saat Instalasi)

**Perintah:**
```bash
php artisan storage:link
```

**Fungsi:**
Laravel menyimpan file unggahan secara aman di folder `/storage/app/public` yang **tidak dapat diakses oleh browser/publik** demi keamanan. Perintah ini membuat "jalan pintas" (*symlink*) sebuah folder bernama `storage` di dalam folder `/public` yang mengarah ke *folder* rahasia tadi. Tanpa menjalankan perintah ini, semua gambar (foto wisata, profil admin, galeri) akan rusak (*broken link* / 404 Not Found) di halaman *website*.