# 🖼️ Galeri Foto (Media)

Menu **CMS > Galeri Foto** adalah pusat pengelolaan aset visual pada Jelajah Jepara. Semua gambar yang diunggah dari berbagai modul (Destinasi, Budaya, Kuliner, Event) akan tersimpan di dalam galeri terpusat ini.

## 🚀 Fitur Utama
1. **Gallery Picker Terpusat**: Saat Admin mengklik "Pilih Gambar" di menu manapun, mereka akan melihat daftar seluruh gambar yang pernah diunggah. Admin tidak perlu mengunggah ulang foto yang sama jika foto tersebut ingin dipakai di banyak tempat.
2. **Multiple Uploads**: Mendukung *drag & drop* banyak file sekaligus.
3. **Optimasi Otomatis**: (Sesuai konfigurasi server), foto dapat dikompres untuk mempercepat muat halaman (*page load*).

## 🧹 Sinkronisasi Media
Kadang, saat *developer* atau admin memindahkan server, beberapa gambar di *database* bisa jadi tidak sinkron dengan *file* aslinya. 
Terdapat perintah kustom yang bisa dijalankan di *server*:
```bash
php artisan media:sync
```
Perintah ini akan melakukan penyesuaian *database* dan pembersihan gambar yang tidak lagi digunakan (yatim piatu) untuk menghemat kapasitas server.