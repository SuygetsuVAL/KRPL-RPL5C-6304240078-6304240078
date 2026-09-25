# Laporan Analisis Kerentanan & Temuan Keamanan (Security Assessment Report)
## Sasaran Uji: OWASP Juice Shop (Docker Environment)

---

## 📌 1. Ringkasan Eksekutif (Executive Summary)

Pada pengujian dan observasi laboratorium Pertemuan 1, aplikasi latihan **OWASP Juice Shop** (versi kontainer `bkimminich/juice-shop`) berhasil dijalankan pada lingkungan lokal (`http://localhost:3000`). Melalui observasi pasif pada respon HTTP, inspeksi berkas, dan analisis struktur arsitektur aplikasi web modern, ditemukan beberapa potensi celah keamanan (*vulnerabilities/bugs*) yang relevan dengan standar **OWASP Top 10 (2025)** serta prinsip **CIA Triad** (*Confidentiality, Integrity, Availability*).

Aplikasi ini sengaja dirancang memiliki kelemahan arsitektural dan implementasi kode untuk menguji ketahanan aplikasi web pada lapisan presentasi (Angular), lapisan API (Express/Node.js), dan lapisan basis data (SQLite/Sequelize).

---

## 🔍 2. Rincian Temuan Kerentanan & Bug

### 🔴 Temuan 1: Permissive Cross-Origin Resource Sharing (CORS) Misconfiguration
* **Kategori OWASP 2025:** A02: Security Misconfiguration
* **Dampak CIA:** Confidentiality (Kerahasiaan), Integrity (Keutuhan)
* **Tingkat Keparahan:** Medium / Sedang
* **Bukti Teknis (HTTP Response Header):**
  ```http
  HTTP/1.1 200 OK
  Access-Control-Allow-Origin: *
  X-Content-Type-Options: nosniff
  X-Frame-Options: SAMEORIGIN
  ```
* **Deskripsi Kerentanan:**
  Header `Access-Control-Allow-Origin: *` mengizinkan seluruh domain luar (*wildcard origin*) untuk membuat permintaan silang (*cross-origin requests*) ke aplikasi. Jika endpoint API sensitif mengadopsi konfigurasi ini tanpa pembatasan origin tepercaya, situs web pihak ketiga yang jahat dapat mengekstrak data respon pengguna jika digabungkan dengan manipulasi sesi atau token.
* **Rekomendasi Perbaikan:**
  Batasi origin yang diizinkan hanya pada daftar domain terpercaya (*whitelisted domains*), hindari penggunaan karakter *wildcard* (`*`) pada rute yang menangani data pengguna.

---

### 🔴 Temuan 2: SQL Injection (SQLi) pada Form Autentikasi Login
* **Kategori OWASP 2025:** A05: Injection
* **Dampak CIA:** Confidentiality (Kerahasiaan), Integrity (Keutuhan)
* **Tingkat Keparahan:** High / Tinggi
* **Lokasi End-point:** `POST /rest/user/login`
* **Vektor Serangan:**
  Memasukkan karakter kutip tunggal dan logika bypass pada kolom input email:
  ```sql
  ' OR 1=1--
  ```
* **Deskripsi Kerentanan:**
  Backend aplikasi menggabungkan input pengguna secara langsung ke dalam klausa kueri SQL tanpa melalui *parameterized query* atau *prepared statements*. Akibatnya, penyerang dapat masuk (*bypass login*) sebagai akun administrator pertama (`admin@juice-sh.op`) tanpa mengetahui kata sandi aslinya.
* **Rekomendasi Perbaikan:**
  Gunakan *parameterized queries* atau fitur ORM (Sequelize) dengan *prepared statements* secara konsisten, serta terapkan validasi tipe data input di sisi server.

---

### 🔴 Temuan 3: Broken Access Control & Ketiadaan Proteksi Halaman Administrasi
* **Kategori OWASP 2025:** A01: Broken Access Control
* **Dampak CIA:** Confidentiality, Integrity
* **Tingkat Keparahan:** High / Tinggi
* **Lokasi Rute:** `/#/administration` dan `/#/score-board`
* **Deskripsi Kerentanan:**
  Pemeriksaan otorisasi dilakukan hanya pada antarmuka pengguna (sisi klien / Angular Route Guard) tanpa validasi otorisasi yang ketat di tingkat API backend (`/api/Users`, `/rest/admin`). Penyerang dapat langsung menavigasi ke halaman administrasi atau memanggil API backend secara langsung untuk melihat seluruh data pengguna terdaftar dan mengubah peran pengguna.
* **Rekomendasi Perbaikan:**
  Terapkan kontrol otorisasi berbasis peran (*Role-Based Access Control / RBAC*) di tingkat controller/endpoint backend. Setiap permintaan API harus memeriksa validitas klaim peran dalam token JWT sebelum mengembalikan data administratif.

---

### 🔴 Temuan 4: Informasi Sensitif Terbuka pada Direktori Publik (/ftp) & Path Traversal
* **Kategori OWASP 2025:** A01: Broken Access Control / Information Disclosure
* **Dampak CIA:** Confidentiality (Kerahasiaan)
* **Tingkat Keparahan:** Medium / Sedang
* **Lokasi Rute:** `http://localhost:3000/ftp`
* **Deskripsi Kerentanan:**
  Direktori `/ftp` dapat diakses oleh publik tanpa otentikasi. Di dalamnya terdapat berkas cadangan (*backup files*), log transaksi lama, dan dokumen internal seperti `coupons_2013.md.bak` dan `package.json.bak`. Selain itu, penanganan nama file rentan terhadap trik karakter *null-byte* (`%2500`) yang memungkinkan pengunduhan berkas sistem internal (*Local File Inclusion / Path Traversal*).
* **Rekomendasi Perbaikan:**
  Nonaktifkan *directory listing*, pindahkan berkas internal ke luar dari *web root directory*, dan terapkan validasi jalur berkas (*canonical path check*) terhadap setiap permintaan unduhan.

---

### 🔴 Temuan 5: Broken Object Level Authorization (IDOR) pada Keranjang Belanja
* **Kategori OWASP 2025:** A01: Broken Access Control
* **Dampak CIA:** Confidentiality (Kerahasiaan), Integrity (Keutuhan)
* **Tingkat Keparahan:** High / Tinggi
* **Lokasi API:** `GET /rest/basket/{BasketId}`
* **Deskripsi Kerentanan:**
  Parameter `{BasketId}` pada URL permintaan keranjang belanja menggunakan penomoran sekuensial (angka integer berurutan: 1, 2, 3...). Server tidak memverifikasi apakah `BasketId` yang diminta cocok dengan identitas pengguna pemilik token sesi saat ini. Hal ini memungkinkan pengguna A melihat dan memodifikasi isi keranjang belanja milik pengguna B hanya dengan mengganti angka ID pada permintaan HTTP.
* **Rekomendasi Perbaikan:**
  Gunakan referensi berbasis sesi (`/rest/basket/mine`) daripada mengekspos ID mentah di URL, atau lakukan validasi kepemilikan objek di lapisan database sebelum mengeksekusi operasi baca/tulis.

---

### 🔴 Temuan 6: DOM-Based Cross-Site Scripting (XSS) pada Fitur Pencarian Produk
* **Kategori OWASP 2025:** A05: Injection
* **Dampak CIA:** Integrity (Keutuhan), Confidentiality (Kerahasiaan)
* **Tingkat Keparahan:** Medium / Sedang
* **Lokasi Komponen:** Kotak input pencarian produk (`/#/search`)
* **Vektor Serangan:**
  ```html
  <iframe src="javascript:alert(`XSS_Detected`)">
  ```
* **Deskripsi Kerentanan:**
  Kueri pencarian dari input pengguna dicerminkan langsung ke dalam DOM (*Document Object Model*) menggunakan fungsi perenderan HTML tanpa proses sanitasi (*output encoding*) yang memadai. Penyerang dapat menyisipkan muatan skrip berbahaya untuk mencuri token sesi (*session hijacking*) atau melakukan aksi atas nama korban.
* **Rekomendasi Perbaikan:**
  Lakukan sanitasi input dan gunakan mekanisme *contextual output encoding* bawaan framework (seperti DOMPurify atau Angular Sanitizer) saat menampilkan data masukan pengguna kembali ke antarmuka.

---

## 📊 3. Matriks Pemetaan Temuan ke CIA Triad

| ID Temuan | Nama Kerentanan | C | I | A | Tingkat Risiko |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **SEC-01** | Permissive CORS (`Access-Control-Allow-Origin: *`) | ✅ | ✅ | ❌ | Sedang |
| **SEC-02** | SQL Injection pada Login Pengguna | ✅ | ✅ | ❌ | Tinggi |
| **SEC-03** | Broken Access Control pada Admin & Score Board | ✅ | ✅ | ❌ | Tinggi |
| **SEC-04** | Direktori FTP Terbuka & Path Traversal | ✅ | ❌ | ❌ | Sedang |
| **SEC-05** | IDOR / BOLA pada Keranjang Belanja | ✅ | ✅ | ❌ | Tinggi |
| **SEC-06** | DOM-Based XSS pada Kolom Pencarian | ✅ | ✅ | ❌ | Sedang |

---

## 🛡️ 4. Kesimpulan & Rencana Tindak Lanjut

Pengamatan awal pada OWASP Juice Shop menunjukkan bahwa kelemahan keamanan sebagian besar berakar pada:
1. **Kurangnya validasi sisi server (Server-Side Validation)** untuk otorisasi dan kontrol akses data.
2. **Ketergantungan yang berlebihan pada validasi antarmuka klien (Client-Side Guards)** yang dapat dilewati dengan mudah menggunakan alat pengembang (*DevTools*) atau klien HTTP seperti Bruno/Postman/curl.
3. **Kesalahan konfigurasi keamanan (*Security Misconfigurations*)** pada respon header HTTP.

Temuan-temuan ini menjadi dasar kajian praktikum pada pertemuan-pertemuan berikutnya untuk mempelajari mekanisme eksploitasi terarah, analisis kode sumber (*code review*), dan implementasi perbaikan defensif (*secure coding*) secara bertahap.
