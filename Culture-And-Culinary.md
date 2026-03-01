# 🎭 Kelola Budaya & Kuliner

Pariwisata bukan hanya tentang tempat wisata, tetapi juga tentang pengalaman lokal. Modul **Culture & Culinary** adalah fitur terbaru di Jelajah Jepara untuk mendokumentasikan kekayaan tradisi dan makanan khas daerah.

## 🥘 Manajemen Kuliner (Culinary)
Fitur ini dirancang seperti direktori rekomendasi tempat makan.

1. Masuk ke **CMS > Kuliner**.
2. **Tambah Kuliner**: 
   - Masukkan nama rumah makan atau jenis makanannya (misal: "Pindang Serani Mak Ndut").
   - Masukkan deskripsi menarik menggunakan *Editor.js*.
   - **Lokasi Geografis**: Anda dapat memasukkan titik koordinat (Latitude/Longitude) agar tempat makan ini masuk ke dalam fitur "Jelajah Peta (GIS)" dan pengunjung bisa mendapatkan rute (*routing*) ke sana.
3. **Kategori**: Anda dapat mengelompokkan kuliner (misal: "Seafood", "Kafe", "Oleh-Oleh").
4. **Detail Halaman**: Di sisi publik, halaman detail kuliner telah dioptimasi (*SEO Optimized*) dan dilengkapi dengan **Image Gallery Lightbox** (saat gambar diklik, akan membesar tanpa pindah halaman).

## 🏺 Manajemen Warisan Budaya (Culture)
Modul ini bertugas menjadi "Museum Digital" Jepara, mencatat sejarah, tarian, kesenian (seperti ukir kayu), dan tradisi turun-temurun.

1. Masuk ke **CMS > Budaya**.
2. **Tambah Budaya**:
   - **Bilingual**: Anda wajib memasukkan deskripsi dalam Bahasa Indonesia (ID) dan English (EN) agar wisatawan asing dapat memahaminya.
   - **Integrasi YouTube**: Anda dapat menempelkan (*paste*) URL video YouTube (misal: video dokumenter Tari Emprak). Sistem akan otomatis me-*render* video tersebut (di-*embed*) ke dalam halaman *website* secara dinamis tanpa merusak susunan halaman (*layout*).
   - **Galeri Gambar**: Gunakan komponen *Multiple Gallery Picker* untuk menambahkan foto-foto kegiatan tradisi tersebut.

## 🏷️ Halaman Kategori Khusus (Livewire)
Pada versi `1.1.0`, kami telah merefaktor fitur budaya. 
Sebelumnya, daftar budaya diload dengan sistem rahasia (*in-page Alpine.js*). Sekarang, sistem menggunakan **Livewire Navigation**.

**Keuntungan bagi Pengunjung:**
Ketika pengunjung berpindah dari Kategori Kuliner "Makanan Berat" ke "Jajanan Ringan", halaman tidak akan melakukan proses muat ulang penuh (*full page reload*). Transisi berlangsung secara instan bagaikan *Single Page Application* (SPA), membuat *website* terasa sangat mulus dan cepat.