# 🖼️ Pengaturan Beranda (Hero Section)

Tampilan paling atas (Hero) di halaman utama *website* (`/`) dirancang agar sepenuhnya dinamis dan dapat dikustomisasi langsung oleh **Super Admin** tanpa memerlukan modifikasi kode.

Fitur ini dikelola melalui menu **Pengaturan (Settings) > Hero Section** di *dashboard* admin.

## 🔀 Tipe Latar Belakang (Media Types)
Anda dapat memilih tiga jenis tipe tampilan visual untuk menyambut pengunjung:

### 1. Peta Interaktif (GIS Map)
- **Visual**: Menampilkan peta 3D interaktif Kabupaten Jepara secara *fullscreen* menggunakan MapLibre GL JS.
- **Kelebihan**: Memberikan kesan modern dan teknologis, memungkinkan pengunjung untuk langsung melihat lanskap wilayah.
- **Konfigurasi**: Jika tipe ini dipilih, Anda tidak perlu mengunggah gambar atau video tambahan. Sistem otomatis memuat komponen peta.

### 2. Video Latar Belakang (Video Background)
- **Visual**: Memutar video klip pariwisata yang berulang secara otomatis (*autoplay, loop, muted*) di latar belakang tulisan utama.
- **Konfigurasi Khusus Mobile**: Sistem Jelajah Jepara mengenali perangkat *mobile* (HP). Oleh karena itu, form akan meminta Anda mengunggah dua file terpisah:
  - **Video Desktop (Landscape - 16:9)**: Untuk layar laptop/PC.
  - **Video Mobile (Portrait - 9:16)** *(Opsional)*: Untuk layar vertikal di *smartphone*. Jika video mobile dihapus atau dikosongkan, sistem akan kembali memotong (*crop*) video desktop untuk layar HP.

### 3. Galeri Slider (Image Carousel)
- **Visual**: Menampilkan transisi gambar-gambar indah wisata Jepara secara bergantian (meluncur).
- **Konfigurasi Lanjutan**: 
  - Gunakan **Gallery Picker** untuk mengunggah lebih dari satu gambar secara bersamaan.
  - Sama seperti video, Anda disediakan kolom untuk mengunggah kumpulan **Gambar Desktop (Landscape)** dan kumpulan **Gambar Mobile (Portrait)**.
  - *Aturan Penting:* Jumlah file gambar *mobile* yang diunggah **harus sama jumlahnya** dengan gambar desktop (contoh: 3 gambar landscape, maka siapkan 3 gambar portrait pasangannya). Jika tidak ingin repot, Anda dapat mengosongkan gambar *mobile* (centang opsi "Gunakan Desktop") dan sistem akan mengatur rasio secara otomatis.

---

## ✍️ Pengaturan Teks (Typografi)
Selain latar belakang visual, teks sapaan juga bisa diubah sesuai *campaign* pemasaran yang sedang berlangsung.
- **Teks Utama (Title)**: Ditulis dalam huruf besar (contoh: *JELAJAH JEPARA*).
- **Teks Sub-judul (Subtitle)**: Penjelasan kalimat pendukung (contoh: *The Beauty of Java*).
- Form ini sudah dilengkapi fitur *live preview*, sehingga perubahan teks yang Anda ketik akan langsung tergambar bayangannya di panel sebelah kiri.

---

### 🗑️ Menghapus atau Mengganti Media
Jika Anda beralih dari tipe **Image** ke tipe **Video**, sistem telah dirancang dengan cerdas untuk **menghapus secara otomatis** gambar-gambar lama dari *storage server* Anda agar ruang penyimpanan tidak membengkak oleh file "sampah" yang tidak terpakai (*auto-cleanup*).