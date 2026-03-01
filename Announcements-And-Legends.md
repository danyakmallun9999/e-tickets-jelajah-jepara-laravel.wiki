# 📢 Pengumuman (Pop-up)

Fitur ini dirancang untuk memudahkan **Super Admin** dalam menyampaikan informasi penting atau kilat kepada pengunjung website.

## 🔔 Sistem Pengumuman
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