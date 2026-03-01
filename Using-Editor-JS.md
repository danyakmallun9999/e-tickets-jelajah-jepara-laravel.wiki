# 📝 Menulis dengan Editor.js

Aplikasi Jelajah Jepara kini tidak lagi menggunakan form input teks sederhana (Textarea biasa), melainkan telah terintegrasi dengan **Editor.js** — sebuah *Rich Text Editor* modern berbasis blok (*block-style editor*).

## 🌟 Keunggulan Editor.js
Berbeda dengan editor lawas seperti TinyMCE atau CKEditor yang menghasilkan kode HTML berantakan, Editor.js menyimpan artikel Anda dalam bentuk blok JSON yang rapi. Keuntungannya:
- Desain antarmuka saat menulis lebih bersih dan mirip aplikasi seperti Notion atau Medium.
- Sangat aman dari serangan *Cross-Site Scripting* (XSS).
- Memungkinkan fitur "Drag and Drop" paragraf atau gambar.
- Fitur *Undo / Redo* yang sangat responsif (Plugin Undo/Redo telah diintegrasikan).

## ✍️ Cara Menggunakan Editor (Panduan Admin Konten)

Saat Anda membuat Artikel, Berita, Event, atau Budaya:

1. **Mulai Menulis**: Klik di area teks kosong, dan langsung mengetik. Blok pertama otomatis adalah paragraf biasa.
2. **Menambahkan Blok Baru (Menu Plus)**: 
   - Tekan tombol `Enter` untuk pindah baris.
   - Akan muncul ikon `+` (Tambah) di sebelah kiri kursor Anda. Klik ikon tersebut untuk memilih jenis konten yang ingin dimasukkan:
     - **Heading**: Untuk sub-judul (H2, H3, H4).
     - **List**: Untuk daftar poin (*bullet* atau nomor).
     - **Quote**: Untuk kutipan menarik.
     - **Image / Media**: Untuk menyisipkan gambar di tengah artikel (jika diizinkan).
3. **Menggeser Paragraf (Drag & Drop)**:
   - Arahkan mouse ke sebelah kiri blok teks mana saja.
   - Akan muncul ikon "enam titik" (Drag handle).
   - Klik dan tahan ikon tersebut, lalu geser ke atas atau ke bawah untuk menata ulang urutan tulisan.
4. **Format Teks Cepat**:
   - Blok (seleksi) teks kata yang Anda inginkan dengan mouse.
   - Sebuah menu kecil akan muncul melayang di atas teks.
   - Anda bisa membuat teks menjadi **Tebal (Bold)**, *Miring (Italic)*, atau menyisipkan Tautan (Link URL).

## ⚙️ Di Balik Layar (Untuk Developer)
- **Ekstraksi Teks (Excerpts)**: Kami telah mengimplementasikan logika *Content Text Extraction* di sisi *backend*. Walaupun Editor.js mengirimkan data ke *database* dalam bentuk *string* JSON, sistem Laravel (*Content Rendering Service*) mampu mengekstrak paragraf pertama saja untuk dijadikan tulisan cuplikan singkat (Excerpt/Snippet) di halaman depan *website*.
- **Penyimpanan**: Artikel disimpan dalam format teks JSON, dan di-render (*parse*) kembali menjadi tag HTML ketika ditampilkan di halaman *website* publik (blade view).