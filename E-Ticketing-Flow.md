# 🎟️ Alur Pembelian & Scan Tiket (E-Ticketing Flow)

Sistem E-Ticketing pada Jelajah Jepara mendigitalisasi proses pembelian tiket dari ujung ke ujung (End-to-End). Berikut adalah siklus hidup (*lifecycle*) sebuah tiket.

## 🔄 1. Fase Pemesanan (Oleh Wisatawan)
1. **Pilih Destinasi**: Wisatawan memilih tempat wisata yang berstatus "Berbayar" dan mengklik tombol "Beli Tiket".
2. **Pilih Tanggal & Jumlah**: Wisatawan menentukan tanggal kunjungan dan jumlah tiket (Sistem akan mengecek kuota harian dari destinasi tersebut).
3. **Checkout**: Wisatawan melengkapi data diri (Nama, Email, No. HP). Jika sudah login via Google, data akan terisi otomatis.

## 💳 2. Fase Pembayaran (Midtrans)
1. Setelah klik "Bayar", sistem akan mengirim data transaksi (Order ID) ke server **Midtrans**.
2. Jendela *pop-up* Midtrans (Snap) akan muncul. Wisatawan dapat memilih metode pembayaran:
   - GoPay / ShopeePay (QRIS).
   - Virtual Account (BCA, Mandiri, BNI, dll).
   - Indomaret / Alfamart.
3. Status tiket di *database* akan tercatat sebagai **`PENDING`**.

## ✅ 3. Fase Penerbitan Tiket
1. Setelah pengunjung membayar, Midtrans akan mengirimkan sinyal "Sukses" ke *Webhook* (*Notification Endpoint*) Jelajah Jepara.
2. Status tiket otomatis berubah menjadi **`PAID`** (Lunas).
3. Sistem membuat **QR Code Unik** yang berisi data token tiket.
4. E-Ticket (beserta *barcode* dan instruksi) dapat diunduh oleh pengunjung lewat *dashboard* akun mereka atau dikirim via Email.

## 📱 4. Fase Pengecekan di Lokasi (Scanning)
Fase ini dilakukan oleh staf **Pengelola Wisata** yang bertugas di pintu masuk.
1. Staf membuka *website* menggunakan HP, *login*, dan masuk ke menu **Scan Tiket**.
2. Aplikasi akan meminta izin mengakses kamera (*Security header geolocation dan kamera telah dikonfigurasi aman*).
3. Staf menyorot *QR Code* di HP pengunjung.
4. Sistem akan merespons:
   - 🟢 **Valid**: Jika tiket sah, cocok dengan destinasinya, dan tanggalnya sesuai. Status tiket akan diubah menjadi **`USED`** (Digunakan).
   - 🔴 **Tidak Valid / Kedaluwarsa**: Jika QR palsu, beda lokasi, atau tiket sudah pernah di-*scan* sebelumnya.

## 📊 5. Fase Laporan (Reporting)
Admin Wisata dapat melihat arus keuangan di menu **Laporan Penjualan**. Dasbor akan menampilkan:
- Total Pendapatan Bulan Ini.
- Grafik Tiket Terjual vs Tiket Digunakan.
- Laporan dapat di-*export* untuk keperluan audit Dinas Pariwisata.