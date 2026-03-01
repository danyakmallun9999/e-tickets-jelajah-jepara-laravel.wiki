# 🎟️ Manajemen & Scan E-Tiket

Menu ini adalah fitur andalan dari Jelajah Jepara, di mana seluruh arus kas, penjualan tiket, hingga pemindaian masuk (*gate checking*) terjadi. Menu ini berada di bawah payung **E-Tiket**.

## 📊 1. Dashboard & Laporan Keuangan
- **Dashboard Tiket**: Memperlihatkan ringkasan singkat jumlah pesanan hari ini, total pesanan tertunda (*pending*), dan tiket yang berhasil dibayar.
- **Laporan Keuangan**: Fitur esensial untuk audit. Sistem menampilkan grafik pendapatan per bulan, komparasi antar bulan, serta rincian uang masuk. Data ini hanya bisa diakses oleh *Super Admin* atau yang memiliki *role* khusus pelaporan. Laporan ini bisa diekspor sesuai kebutuhan dinas.

## 🛒 2. Kelola Tiket & Pesanan Masuk
- **Kelola Tiket**: Tempat di mana Admin Wisata mendefinisikan jenis tiket. Misal, untuk Pantai Kartini, Anda bisa membuat "Tiket Anak", "Tiket Dewasa", atau "Tiket Weekend" dengan harga dan stok kuota masing-masing.
- **Pesanan Masuk**: Daftar antrean (*queue*) pengunjung yang melakukan *checkout*. Di sini Anda bisa memantau apakah mereka sudah membayar via Midtrans (`PAID`) atau membatalkan pesanan (`EXPIRED`).
- **Riwayat Penjualan**: Catatan historis tiket yang telah terjual.

## 📱 3. Scan Barcode (Pengelola Wisata)
Menu **Scan Barcode** didesain khusus agar ringan (*mobile-friendly*) dan cepat saat diakses menggunakan *smartphone* milik petugas loket.
1. Petugas yang ditugaskan (*Pengelola Wisata*) login ke dalam aplikasi menggunakan HP mereka.
2. Mereka menekan tombol **Scan Barcode**. Browser akan meminta izin menggunakan Kamera.
3. Kamera HP langsung berubah menjadi pemindai (*scanner*). 
4. Ketika diarahkan ke QR Code pada tiket pengunjung, sistem akan memeriksa kecocokan token *cryptographic* di *database*.
   - Jika tiket **Valid**, status tiket berubah seketika menjadi `USED`, pengunjung dipersilakan masuk.
   - Jika tiket sudah di-scan sebelumnya (tiket ganda/pemalsuan), sistem akan membunyikan peringatan dan menampilkan status silang merah **Sudah Digunakan/Kedaluwarsa**.