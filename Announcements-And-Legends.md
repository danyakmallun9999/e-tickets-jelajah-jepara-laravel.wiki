# 📢 Pengumuman & Legenda

Fitur ini dirancang untuk memudahkan **Super Admin** atau **Admin Berita** dalam menyampaikan informasi penting atau menceritakan sejarah lokal (mitos) Kabupaten Jepara.

## 🔔 Sistem Pengumuman (Announcements)
Fitur ini akan memunculkan *Pop-up Modal* secara otomatis ketika pengunjung pertama kali membuka halaman utama *website* (`/`). Sangat cocok digunakan untuk:
- Mengumumkan penutupan sementara tempat wisata.
- Promo diskon tiket liburan.
- Informasi acara besar (seperti Festival Kartini).

### Cara Mengelola Pengumuman:
1. Buka menu **CMS > Pengumuman**.
2. Klik **Tambah Baru**.
3. **Penting:** Kolom Judul (*Title*) dan Konten (*Content*) bersifat **opsional (nullable)**. Anda dapat mengosongkannya jika pengumuman hanya berupa gambar poster.
4. Unggah gambar (contoh: poster acara).
5. Atur status **Aktif**. (Jika ada lebih dari satu pengumuman yang aktif, sistem secara otomatis akan mengambil pengumuman *terbaru* untuk ditampilkan).
6. Pengumuman di sisi publik dilengkapi dengan tombol "Tutup" dan menggunakan penyimpanan *session/cookies* agar tidak terus-menerus muncul dan mengganggu pengunjung yang telah menutupnya.

---

## 📜 Legenda (Legends)
Menyajikan cerita rakyat, sejarah, atau mitos dari daerah Jepara. Fitur ini dirancang dengan dukungan **Multi-bahasa (Auto-Translation)**.

### Fitur Auto-Translation
Aplikasi Jelajah Jepara menggunakan sistem terjemahan. Saat Anda membuat sebuah "Legenda", Anda diwajibkan mengisi dua versi:
- **Bahasa Indonesia (ID)**: Judul dan isi konten.
- **Bahasa Inggris (EN)**: Terjemahan langsung. Ini akan digunakan ketika wisatawan asing menekan tombol "EN" di navigasi *website*.

### Cara Menambahkan Legenda:
1. Akses menu **CMS > Legenda**.
2. Klik **Tambah Legenda**.
3. Masukkan **Judul (ID & EN)** dan **Deskripsi (ID & EN)**. Anda dapat menggunakan *Rich Text Editor* (jika diaktifkan) atau format teks rapi.
4. Gunakan komponen **Gallery Picker** untuk mengunggah gambar-gambar yang mendeskripsikan cerita tersebut (misal: Foto Makam Sultan Hadlirin atau relief).
5. Simpan data. Pengunjung dapat membaca legenda ini di halaman khusus warisan budaya.