# 🎭 Warisan Budaya

Kabupaten Jepara sangat kaya akan tradisi, tarian, serta peninggalan seni ukir. Modul **Pariwisata > Budaya** ini ditujukan agar admin dapat membuat "Museum Digital" untuk melestarikan dan memperkenalkan kekayaan tak benda (*intangible heritage*) kepada wisatawan.

## 🏛️ Fitur Manajemen Budaya
Admin dengan hak akses `manage culture` dapat melakukan hal berikut:

1. **Multi-Bahasa (Bilingual)**: Semua informasi harus dimasukkan dalam Bahasa Indonesia (ID) dan Bahasa Inggris (EN) agar bisa dibaca oleh turis mancanegara.
2. **Editor.js**: Tuliskan sejarah dan cara pelaksanaan tradisi budaya tersebut secara mendalam menggunakan blok teks berformat rapi.
3. **Integrasi Video (YouTube)**: Admin dapat memasukkan URL video dokumenter (misal: Video Tari Emprak) dari YouTube. Sistem secara cerdas akan langsung mengubah (*embed*) tautan tersebut menjadi pemutar video (*player*) di halaman publik pengunjung.
4. **Gallery Picker**: Masukkan galeri foto tentang kegiatan atau objek budaya tersebut.

## 🚀 Fitur Halaman Publik (Kategori Dinamis Livewire)
Pada sisi *front-end*, kami menggunakan teknologi **Livewire**. Hal ini membuat pengunjung yang sedang menelusuri halaman "Budaya" dan menekan tombol filter "Tarian" atau "Kerajinan" tidak akan merasakan *loading* (muat ulang halaman) yang mengganggu. Tampilan akan berubah secara instan, sangat responsif layaknya *Single Page Application* (SPA).