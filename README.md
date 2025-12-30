# Lab9Web – PHP Modular & Routing

Repository ini dibuat untuk memenuhi tugas **Praktikum 9 – PHP Modular**  
mata kuliah **Pemrograman Web** Universitas Pelita Bangsa.

## 📌 Tujuan Praktikum
- Memahami konsep modularisasi program menggunakan PHP
- Menggunakan `require` / `require_once`
- Mengimplementasikan routing sederhana
- Menerapkan template tampilan yang sama pada setiap halaman

---

## 🗂️ Struktur Direktori

```text
lab9_php_modular/
├── index.php
├── config/
│   └── database.php
├── layout/
│   ├── header.php
│   └── footer.php
├── pages/
│   ├── home.php
│   ├── about.php
│   └── kontak.php
└── user/
    └── list.php
```

---

## ⚙️ Cara Menjalankan Project
1. Pastikan **XAMPP** sudah terinstall
2. Jalankan **Apache** (dan MySQL jika menggunakan database)
3. Letakkan folder project ke dalam:
4. Buka browser dan akses: http://localhost/lab9_php_modular/

---

## 🔀 Routing yang Digunakan
Routing dilakukan menggunakan parameter `page` pada `index.php`.

Contoh:

http://localhost/lab9_php_modular/index.php?page=home

http://localhost/lab9_php_modular/index.php?page=about

http://localhost/lab9_php_modular/index.php?page=kontak

http://localhost/lab9_php_modular/index.php?page=user/list

---

## 🧩 Modularisasi
- `header.php` dan `footer.php` digunakan sebagai template
- Setiap halaman konten hanya memuat bagian isi
- Semua halaman menggunakan template yang sama melalui `require_once`

---

## 📝 Kesimpulan
Dengan penerapan modularisasi dan routing, struktur program menjadi:
- Lebih rapi
- Mudah dikembangkan
- Mudah dikelola

Praktikum ini menunjukkan penerapan konsep dasar modularisasi PHP sesuai dengan instruksi dosen.

---
