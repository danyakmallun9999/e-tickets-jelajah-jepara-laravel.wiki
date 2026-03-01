# 🏝️ Kelola Destinasi Wisata

Menu ini adalah jantung dari pengelolaan pariwisata di aplikasi **Jelajah Jepara**. Admin Wisata dapat menambah, mengedit, dan menghapus destinasi yang akan ditampilkan ke publik.

## 📋 Struktur Data Wisata
Saat menambahkan destinasi wisata baru (**Menu: Destinasi > Tempat Wisata**), Anda perlu mengisi beberapa *tab* informasi:

### 1. Informasi Dasar (General Info)
- **Nama Tempat (ID & EN)**: Nama destinasi (contoh: *Pantai Kartini* / *Kartini Beach*).
- **Deskripsi (ID & EN)**: Gunakan editor untuk mendeskripsikan keindahan tempat tersebut.
- **Kategori**: Pilih kategori yang sesuai (Pantai, Pegunungan, Sejarah, dll).
- **Rekomendasi (is_recommended)**: Centang opsi ini jika Anda ingin destinasi tersebut tampil di halaman depan (*homepage*) sebagai bagian dari korsel "Wisata Pilihan".

### 2. Koordinat & Peta (Location)
Sangat penting untuk fitur *Explore Map*.
- Masukkan **Latitude (Garis Lintang)** dan **Longitude (Garis Bujur)**. Anda dapat memperoleh angka ini dari Google Maps.
- Lokasi ini akan menentukan posisi ikon (*marker*) pada peta interaktif GIS.

### 3. Galeri Media
Gunakan **Gallery Picker** untuk mengunggah kumpulan foto resolusi tinggi. Foto pertama otomatis akan dijadikan sebagai *Cover* utama di halaman detail wisata.

### 4. Pengaturan Tiket (Opsional)
Jika tempat wisata tersebut memberlakukan tarif masuk (berbayar), Anda harus menautkannya dengan sistem *e-ticketing*:
- Centang opsi "Berbayar".
- Tentukan **Harga Tiket Reguler** (misal: Rp 15.000).
- Tentukan jumlah ketersediaan tiket harian (kuota) untuk mencegah kepadatan pengunjung.

---

## 🗑️ Prosedur Penghapusan Aman
Jika Anda ingin menghapus destinasi wisata:
1. Pastikan Anda telah memeriksa bahwa tidak ada tiket aktif/belum digunakan (*pending*) yang tertaut dengan destinasi tersebut.
2. Klik tombol Hapus (tong sampah merah).
3. Sebuah dialog konfirmasi akan muncul (menggunakan fitur *data-attributes listener* agar aman dan anti-error).
4. Saat dihapus, sistem akan otomatis membersihkan gambar-gambar destinasi tersebut dari folder penyimpanan *server* Anda agar kapasitas server tidak penuh.