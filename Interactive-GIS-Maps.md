# 🗺️ Panduan Peta Interaktif (GIS Maps)

Jelajah Jepara tidak hanya menampilkan daftar wisata berupa teks, tetapi juga **Geographic Information System (GIS)** yang memungkinkan wisatawan melihat secara spasial (*spatial view*) tata letak Kabupaten Jepara.

## 🛠️ Teknologi yang Digunakan
Sistem pemetaan menggunakan:
- **MapLibre GL JS** / **Leaflet.js**: Pustaka JavaScript sumber terbuka (*open-source*) untuk merender peta interaktif.
- **Stadia Maps / OpenStreetMap**: Penyedia *tile* (gambar ubin peta).
- **OSRM (Open Source Routing Machine)**: Untuk fitur navigasi / rute perjalanan (A ke B).

## 📍 Fitur di Halaman "Jelajah Peta"
Ketika pengunjung mengakses menu peta, mereka dapat melakukan:
1. **Distance-Based Sorting**: Saat pengunjung mengizinkan akses lokasi (GPS), sistem akan secara otomatis mengurutkan tempat wisata/kuliner dari yang **paling dekat** dengan posisi pengunjung saat ini.
2. **Penyaringan (Filtering)**: Peta akan menampilkan *marker* berbeda untuk:
   - 🏖️ Destinasi Wisata
   - 🍲 Lokasi Kuliner
   - 🏛️ Warisan Budaya
3. **Rute Perjalanan (A-B Routing)**: Pengunjung dapat mengklik sebuah destinasi dan memilih "Arahkan ke Sini". Peta akan menggambar garis biru dari lokasi mereka ke tempat tujuan (seperti Google Maps).

## 🔧 Panduan Mengatur Peta untuk Admin

Sebagai admin yang menginput data, Anda harus teliti dalam memasukkan angka **Latitude** (Garis Lintang) dan **Longitude** (Garis Bujur).

### Cara Mendapatkan Latitude & Longitude:
1. Buka [Google Maps](https://maps.google.com).
2. Cari lokasi yang ingin Anda input (misal: Pantai Bandengan).
3. Klik kanan pada titik tepat di peta (tepat di pantainya, jangan di nama jalannya).
4. Angka teratas yang muncul (contoh: `-6.568322, 110.648119`) adalah Latitude dan Longitude.
5. Salin dan tempel angka tersebut ke form di CMS aplikasi. 
   - *Latitude*: `-6.568322`
   - *Longitude*: `110.648119`

### Endpoint GeoJSON
Bagi *developer*, peta ini mengambil data titik lokasi secara asinkron (AJAX) melalui *endpoint* GeoJSON. 
- `/api/places/geojson` : Mengembalikan format GeoJSON untuk seluruh tempat wisata yang berstatus publik.
- `/api/culinary/geojson` : Mengembalikan titik kuliner. 

*(Pastikan konfigurasi CORS dan Content-Security-Policy/CSP di server Anda mengizinkan pemuatan script eksternal dari penyedia peta).*