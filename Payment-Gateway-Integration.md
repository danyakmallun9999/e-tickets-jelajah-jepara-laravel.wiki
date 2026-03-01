# 💳 Integrasi Payment Gateway (Midtrans)

Sistem E-Ticketing aplikasi Jelajah Jepara menggunakan **Midtrans** sebagai pihak ketiga pemroses pembayaran lintas bank (GoPay, QRIS, Virtual Account, Minimarket).

Halaman ini mendokumentasikan cara kerja teknis dari integrasi tersebut bagi *Developer*.

## 🔑 Kredensial Environment
Agar integrasi berjalan, server harus memiliki kunci (*keys*) yang didapat dari *Dashboard* Midtrans. Simpan di file `.env`:
```env
MIDTRANS_MERCHANT_ID=Gxxxxxxxxx
MIDTRANS_CLIENT_KEY=SB-Mid-client-xxxxxxxxxx
MIDTRANS_SERVER_KEY=SB-Mid-server-xxxxxxxxxx
# Ubah menjadi false jika sudah naik ke Production (Server Asli)
MIDTRANS_IS_PRODUCTION=false
```

## 🔄 Alur Komunikasi Server (Webhook / Callback)

Integrasi tidak hanya mengandalkan *frontend*, tetapi juga komunikasi antar-server (*Server-to-Server*) melalui **Webhook**.

1. **Snap Token Generation (`/api/checkout`)**
   Saat pengunjung klik "Bayar", fungsi di *controller* Laravel akan menyatukan data belanjaan pengunjung (Harga Tiket x Jumlah) dan mengirim permintaan ke API Midtrans. Midtrans akan membalas dengan memberikan `Snap_Token`. Token ini digunakan frontend untuk memunculkan jendela *pop-up* pembayaran.

2. **Proses Pembayaran (Oleh User di Midtrans)**
   Pengunjung melakukan *scan* QRIS atau transfer *Virtual Account*. Di tahap ini, aplikasi Jelajah Jepara tidak menyimpan atau memproses data rahasia kartu kredit/bank (Sehingga aplikasi dijamin aman dan mematuhi regulasi PCI-DSS).

3. **Notification Callback Endpoint (`/api/midtrans/callback`)**
   **Ini adalah bagian paling krusial.**
   Setelah uang diterima oleh Midtrans, sistem Midtrans akan langsung "mengetuk" pintu server Jelajah Jepara (mengirimkan HTTP POST *request*) ke rute *webhook callback* kita secara otomatis (di *background*).

   Logika *controller* di rute ini akan:
   - Memverifikasi *Signature Key* Midtrans (untuk memastikan bahwa yang "mengetuk" pintu benar-benar Midtrans, bukan *hacker*).
   - Membaca status (`transaction_status`).
   - Jika `status == settlement` atau `capture`, maka sistem Laravel akan memperbarui baris pesanan tersebut di *database* menjadi `PAID` (Lunas).
   - Membangkitkan *QR Code* tiket elektronik, dan siap mengirimkannya melalui Email ke pengunjung.

## ⚠️ Trouble-shooting (Penyelesaian Masalah)
- **Tiket Tidak Berubah Jadi PAID Padahal Sudah Dibayar?**
  Pastikan URL server Anda dapat diakses publik (menggunakan *domain* asli atau *tunnel* seperti *ngrok* saat di *localhost*). Jika menggunakan `localhost:8000`, Midtrans tidak dapat mengirim sinyal balik ke komputer Anda. Pastikan juga URL *Notification* di *Dashboard* Midtrans telah diatur ke `https://domainanda.com/api/midtrans/callback`.
- **CSRF Token Mismatch Error di Callback?**
  Pastikan rute `/api/midtrans/callback` atau `/midtrans/*` dikecualikan (*exempted*) dari perlindungan *middleware VerifyCsrfToken* milik Laravel, karena *request* datang dari pihak ketiga.