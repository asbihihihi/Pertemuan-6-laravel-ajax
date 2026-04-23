# 📚 Laporan Praktikum Laravel + AJAX

## 👤 Identitas
Nama: Falah Asbi Pangestu 
NIM: 2311102045
Kelas: IF 11 04

---

## 📌 Deskripsi Project
Project ini merupakan aplikasi sederhana berbasis Laravel yang menampilkan data mahasiswa menggunakan AJAX tanpa reload halaman.

Data diambil dari file JSON lokal dan ditampilkan dalam bentuk card.

---

## ⚙️ Teknologi yang Digunakan
- Laravel
- AJAX (jQuery)
- Bootstrap 5
- JSON (tanpa database)

---

## 📂 Struktur Fitur

### 1. Halaman Utama
Menampilkan:
- Judul halaman
- Tombol "Tampilkan Data"
- Tombol "Ubah Mode"
- Area hasil data

---

### 2. AJAX
Saat tombol diklik:
- Mengambil data dari route `/get-mahasiswa`
- Data ditampilkan tanpa reload halaman

---

### 3. Controller
Controller membaca file JSON:

```php
$data = json_decode(file_get_contents(public_path('mahasiswa.json')), true);
