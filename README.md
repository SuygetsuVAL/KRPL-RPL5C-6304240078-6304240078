# Portofolio Praktikum Keamanan Perangkat Lunak

Repositori ini disusun sebagai dokumentasi portofolio praktikum mata kuliah **Keamanan Perangkat Lunak (Semester 5)** pada program studi **D4 Rekayasa Perangkat Lunak, Jurusan Teknik Informatika, Politeknik Negeri Bengkalis**.

---

## 👥 Identitas Mahasiswa / Kelompok

| Data Mahasiswa | Keterangan |
| :--- | :--- |
| **Nama Anggota 1** | Wan Nur Habibi |
| **NIM 1** | 6304240078 |
| **Nama Anggota 2** | Muhammad Rezkiawan |
| **NIM 2** | 6304240069 |
| **Kelas** | RPL 5C |
| **Program Studi** | D4 Rekayasa Perangkat Lunak |
| **Institusi** | Politeknik Negeri Bengkalis |
| **Repositori GitHub** | [https://github.com/SuygetsuVAL/KRPL-RPL5C-6304240078-6304240078](https://github.com/SuygetsuVAL/KRPL-RPL5C-6304240078-6304240078) |

---

## 🎯 Nama Aplikasi Latihan

* **Aplikasi Sasaran:** **OWASP Juice Shop** (versi terbaru via Docker: `bkimminich/juice-shop`)
* **Lingkungan Pengujian:** Lokal (`http://localhost:3000`)
* **Deskripsi Singkat:** OWASP Juice Shop adalah aplikasi web berbasis Node.js, Express, dan Angular yang sengaja dibuat tidak aman (*intentionally insecure web application*) oleh OWASP Foundation untuk tujuan pembelajaran pengujian keamanan, analisis kerentanan, dan perbaikan perangkat lunak secara legal dan aman.

---

## ⚖️ Ringkasan Tata Tertib Laboratorium

Seluruh aktivitas pengujian, analisis celah, dan simulasi dalam praktikum ini tunduk pada aturan ketat laboratorium:

1. **Lingkungan Terisolasi & Terbatas:** Pengujian hanya diizinkan terhadap aplikasi latihan resmi (**OWASP Juice Shop**) yang dijalankan secara mandiri di komputer lokal (`localhost`) menggunakan kontainer Docker.
2. **Larangan Pengujian Ilegal:** Dilarang keras melakukan pemindaian (*scanning*), pengujian penetrasi (*penetration testing*), maupun eksploitasi terhadap Sistem Informasi Akademik kampus, portal jurnal kampus, jaringan Politeknik Negeri Bengkalis, maupun situs pihak ketiga manapun tanpa izin tertulis resmi.
3. **Kerahasiaan & Etika:** Dilarang membagikan metode eksploitasi perusak, salinan data pelanggan fiktif, maupun kredensial ke ruang publik atau repositori terbuka di luar lingkungan kelas.
4. **Prinsip Pembelajaran Defensif:** Tujuan utama praktikum adalah **membangun perangkat lunak yang aman** (*defensive security*). Setiap temuan masalah wajib disertai bukti (*evidence*), analisis dampak terhadap CIA Triad, rekomendasi perbaikan (*patching*), dan bukti verifikasi uji ulang.
5. **Akses Repositori:** Repositori GitHub disetel berstatus **Private** dan mengundang dosen pengampu sebagai kolaborator resmi.

---

## 📂 Struktur Repositori

```text
.
├── README.md               # Informasi kelompok, acuan lab, dan navigasi portofolio
├── docs/                   # Dokumen materi dan jobsheet praktikum
│   ├── Jobsheet-P1-Pengantar-Setup-Lab.docx
│   └── P1-Pengantar-dan-Setup-Lab.pptx
├── evidence/               # Bukti tangkapan layar dan artefak praktikum per pertemuan
│   └── p1/
│       ├── 01_docker_version.png       # Bukti Docker Client & Server aktif
│       ├── 02_docker_ps.png            # Bukti container status Up di port 3000
│       ├── 03_juice_shop_homepage.jpg  # Bukti beranda Juice Shop di localhost:3000
│       ├── 04_terminal_logs.png        # Bukti log server container listening
│       └── 05_network_devtools.png     # Bukti inspeksi tab Network DevTools
└── reports/                # Laporan resmi dan analisis teknis temuan celah keamanan
    ├── P1_RPL5C-6304240078-6304240078.pdf
    └── laporan_kerentanan_juice_shop.md
```

---

## 📝 Ringkasan Praktikum Pertemuan 1

### 1. Tugas A — Klasifikasi Ancaman, Kelemahan, dan Risiko
* **A1 (Ancaman):** Seseorang mencoba mengakses laman pesanan orang lain (menjelaskan aksi aktif pelaku/ancaman).
* **A2 (Kelemahan):** Layanan tidak memvalidasi kepemilikan data / *Broken Access Control*.
* **A3 (Risiko):** Daftar surel pelanggan tersebar ke grup percakapan (kerugian nyata kerahasiaan data).
* **A4 (Kelemahan):** Kredensial rahasia terunggah ke repositori publik (kecerobohan konfigurasi/manajemen kunci).
* **A5 (Risiko):** Toko daring tidak dapat diakses pada jam diskon (dampak hilangnya ketersediaan layanan).
* **A6 (Kelemahan):** Mode jejak kesalahan (*debug mode*) aktif di lingkungan produksi (*Security Misconfiguration*).

### 2. Tugas B — Pemetaan CIA Triad pada Aset Juice Shop
* **Akun Pelanggan:**
  * *Confidentiality:* Password disimpan dalam format *hash*, data profil hanya dapat dilihat oleh pemilik akun.
  * *Integrity:* Modifikasi data profil dibatasi hanya untuk pemilik akun terautentikasi melalui verifikasi.
  * *Availability:* Layanan pendaftaran dan masuk akun harus selalu tersedia setiap saat.
* **Data Pesanan:**
  * *Confidentiality:* Riwayat pesanan bersifat privat bagi pemesan; data pembayaran disamarkan/dimasking.
  * *Integrity:* Detail barang, jumlah, dan nilai tagihan tidak boleh dimanipulasi setelah order disetujui.
  * *Availability:* Riwayat pesanan dan status transaksi harus tetap dapat diakses saat lonjakan trafik.
* **Katalog Produk:**
  * *Confidentiality:* Informasi produk terbuka untuk umum; tidak mengekspos data internal/rahasia.
  * *Integrity:* Perubahan harga dan deskripsi produk dibatasi khusus untuk pengguna tingkat administrator.
  * *Availability:* Katalog produk harus memiliki waktu muat cepat dan tetap aktif melayani seluruh pengunjung.

### 3. Tugas C — Setup Docker & Pengamatan Jaringan
* Menjalankan kontainer: `docker run --rm -p 3000:3000 bkimminich/juice-shop`
* Layanan beroperasi di `http://localhost:3000` dengan status kontainer **Up**.
* Hasil inspeksi header dokumen utama (`GET /`):
  * **Metode:** `GET`
  * **Kode Status:** `200 OK`
  * **Content-Type:** `text/html; charset=UTF-8`
  * **Header Keamanan Teramati:** `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`
  * **Catatan Kerentanan Awal:** `Access-Control-Allow-Origin: *` mengindikasikan konfigurasi CORS yang terlalu permisif.

### 4. Refleksi
Pemanfaatan aplikasi latihan lokal seperti OWASP Juice Shop menjadi sangat penting karena sistem kampus mengelola data riil yang sensitif (data mahasiswa, nilai, administrasi) di mana pengujian tanpa izin dapat menimbulkan gangguan operasional fatal serta melanggar etika dan regulasi hukum. Melalui Juice Shop di lingkungan lokal, mahasiswa dapat belajar menganalisis celah keamanan, menguji batas sistem, dan menyusun solusi perbaikan secara etis dan bertanggung jawab.

---

## 🤝 Kolaborasi
Repositori ini dikelola secara bersama oleh anggota kelompok dan dapat diakses oleh dosen pengampu mata kuliah Keamanan Perangkat Lunak, Politeknik Negeri Bengkalis.
