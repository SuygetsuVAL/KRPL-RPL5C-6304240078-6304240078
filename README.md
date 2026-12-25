# Portofolio Praktikum Keamanan Perangkat Lunak

Repositori ini disusun sebagai dokumentasi portofolio komprehensif praktikum mata kuliah **Keamanan Perangkat Lunak (Semester 5)** pada program studi **D4 Rekayasa Perangkat Lunak, Jurusan Teknik Informatika, Politeknik Negeri Bengkalis**. Seluruh rangkaian pengujian dan analisis dilakukan secara etis dan bertanggung jawab dalam lingkungan laboratorium terisolasi.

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
| **Jurusan** | Teknik Informatika |
| **Institusi** | Politeknik Negeri Bengkalis |
| **Dosen Pengampu** | Muhammad Asep Subandri, M.Kom |
| **Tahun Akademik** | 2025/2026 |
| **Repositori GitHub** | [https://github.com/SuygetsuVAL/KRPL-RPL5C-6304240078-6304240078](https://github.com/SuygetsuVAL/KRPL-RPL5C-6304240078-6304240078) |

---

## 🎯 Lingkungan Lab & Aplikasi Sasaran

* **Aplikasi Sasaran:** **OWASP Juice Shop** (versi terbaru via Docker: `bkimminich/juice-shop` v20.3.0)
* **Lingkungan Pengujian:** Lokal terisolasi (`http://localhost:3000` / `127.0.0.1:3000`)
* **Perangkat Bantu Audit:**
  * **Docker Desktop / Docker CLI** (container runtime)
  * **Chromium DevTools** (inspeksi Network, Application/Storage, Security Headers, dan Console)
  * **OWASP ZAP (Zed Attack Proxy)** v2.15.0 (analisis proxy dan riwayat HTTP Request/Response secara pasif)
* **Deskripsi Singkat:** OWASP Juice Shop adalah aplikasi web modern berbasis Node.js, Express, dan Angular yang sengaja dirancang mengandung kerentanan (*intentionally insecure web application*) oleh OWASP Foundation. Aplikasi ini digunakan sebagai media edukasi legal dan aman untuk memahami arsitektur kerentanan, pemodelan ancaman, serta implementasi pertahanan perangkat lunak (*defensive engineering*).

---

## ⚖️ Ringkasan Tata Tertib & Etika Laboratorium

Seluruh aktivitas audit, analisis, dan simulasi dalam repositori ini tunduk pada standar etika keamanan siber:

1. **Strictly Isolated Local Environment:** Seluruh aktivitas pengujian hanya diizinkan pada aplikasi latihan resmi (**OWASP Juice Shop**) di localhost container Docker.
2. **Larangan Pengujian Non-Otoritas:** Dilarang keras memindai (*scanning*), menguji penetrasi (*penetration testing*), maupun mengeksploitasi infrastruktur SIAKAD kampus, portal web Politeknik Negeri Bengkalis, atau jaringan publik mana pun tanpa izin tertulis resmi.
3. **Kerahasiaan & Etika Akademik:** Tidak mempublikasikan metode destruktif, payload eksploitasi berbahaya, atau kredensial nyata ke ranah publik.
4. **Fokus pada Keamanan Defensif:** Tujuan utama audit adalah mengidentifikasi celah untuk merancang strategi mitigasi (*secure code, secure configuration, defense-in-depth*), pemetaan CWE, serta perhitungan risiko (CVSS / Risk Matrix).
5. **Akses Repositori:** Dikelola secara privat/kolaboratif dengan akses penilaian oleh dosen pengampu.

---

## 📂 Struktur Repositori

```text
.
├── README.md               # Dokumentasi utama dan navigasi portofolio praktikum
├── .gitignore              # Konfigurasi pengabaian file sementara dan cache sistem
├── docs/                   # Modul materi kuliah, jobsheet, dan slide presentasi
│   ├── Jobsheet-P1-Pengantar-Setup-Lab.docx
│   ├── P1-Pengantar-dan-Setup-Lab.pptx
│   ├── Jobsheet-02-Asset-Threat-Vulnerability-Risk.docx
│   ├── Pertemuan-02-Asset-Threat-Vulnerability-Risk (1).pptx
│   ├── Jobsheet-03-Secure-SDLC-Attack-Surface-Threat-Modeling.docx
│   ├── Pertemuan-03-Secure-SDLC-Attack-Surface-Threat-Modeling.pptx
│   ├── Jobsheet-04-OWASP-Top-10-2025 copy.docx
│   ├── Pertemuan-04-OWASP-Top-10-2025.pptx
│   ├── Jobsheet-05-Injection.docx
│   └── Pertemuan-05-Injection.pptx
├── evidence/               # Bukti tangkapan layar (evidence) audit dan analisis per pertemuan
│   ├── p1/                 # Bukti Praktikum Pertemuan 1 (Setup Lab Docker & Network)
│   │   ├── 01_docker_version.png
│   │   ├── 02_docker_ps.png
│   │   ├── 03_juice_shop_homepage.jpg
│   │   ├── 04_terminal_logs.png
│   │   └── 05_network_devtools.png
│   ├── p2/                 # Bukti Praktikum Pertemuan 2 (Asset, Vulnerability & Risk Register)
│   │   ├── 01_login_brute_force_cwe307.png
│   │   ├── 02_weak_password_form_cwe521.png
│   │   ├── 02b_weak_password_registered_cwe521.png
│   │   ├── 03_error_info_disclosure_cwe209.png
│   │   ├── 04_security_headers_missing_cwe693.png
│   │   ├── 05_token_storage_cookies_cwe1004_cwe922.png
│   │   ├── 06_basket_idor_identifier_cwe639.png
│   │   ├── 07_internal_route_scoreboard_cwe200.png
│   │   ├── headers_view.html
│   │   └── storage_view.html
│   ├── p3/                 # Bukti Praktikum Pertemuan 3 (Attack Surface, DFD & STRIDE)
│   │   ├── as_01_login_form.png
│   │   ├── as_02_catalog_add_basket.png
│   │   ├── as_03_basket_view.png
│   │   ├── as_04_checkout_address.png
│   │   ├── as_05_checkout_payment.png
│   │   ├── as_06_network_zap_history.png
│   │   └── as_07_dfd_level1_diagram.png
│   └── p4/                 # Bukti Praktikum Pertemuan 4 (OWASP Top 10:2025 Pasif)
│       ├── bukti-lingkungan-version.png
│       ├── bukti-r09.png   # A10: CWE-209 - Error message teknis pada invalid route
│       ├── bukti-r10.png   # A07: CWE-521 - Registrasi lolos password lemah
│       ├── bukti-r11.png   # A07: CWE-307 - Login gagal berulang tanpa rate limit
│       ├── bukti-r12.png   # A02: CWE-693 - Absence of critical security headers
│       ├── bukti-r13.png   # A04: CWE-922 - Penyimpanan token JWT di localStorage
│       ├── bukti-r14.png   # A01: CWE-639 - Pola ID keranjang belanja sekuensial (IDOR)
│       ├── bukti-r15.png   # A05: CWE-79  - Reflected search parameter pada DOM
│       └── bukti-r16.png   # A08: CWE-830 - CDN library eksternal tanpa SRI
└── reports/                # Laporan resmi hasil praktikum (PDF / DOCX / Markdown)
    ├── P1_RPL5C-6304240078-6304240078.pdf
    ├── laporan_kerentanan_juice_shop.md
    ├── P2_RPL5C_6304240078_6304240069.pdf
    ├── P3_RPL5C_6304240078_6304240069.docx
    ├── P4_RPL5C_6304240078_6304240069.docx
    ├── UTS_RPL5C_6304240078.docx
    └── UTS_RPL5C_6304240078.pdf
```

---

## 📚 Ringkasan Portofolio Praktikum per Pertemuan

### 🔹 Pertemuan 1 — Pengantar & Setup Lingkungan Laboratorium
* **Fokus Utama:** Instalasi dan verifikasi lingkungan kerja lokal dengan kontainerisasi Docker, pemetaan dasar prinsip **CIA Triad (Confidentiality, Integrity, Availability)**, dan klasifikasi komponen keamanan (Asset, Threat, Vulnerability, Risk).
* **Aktivitas & Temuan:**
  * Menjalankan kontainer OWASP Juice Shop: `docker run --rm -p 3000:3000 bkimminich/juice-shop`.
  * Verifikasi status kontainer via `docker ps` dan inspeksi tanggapan server via Chromium DevTools.
  * Audit awal response header: teramati `X-Content-Type-Options: nosniff` dan `X-Frame-Options: SAMEORIGIN`, serta catatan konfigurasi CORS `Access-Control-Allow-Origin: *` yang permisif.
  * Pemetaan risiko awal pada entitas akun pengguna, transaksi pesanan, dan katalog produk.
* **Laporan Terkait:** `reports/P1_RPL5C-6304240078-6304240078.pdf`, `reports/laporan_kerentanan_juice_shop.md`

---

### 🔹 Pertemuan 2 — Asset, Threat, Vulnerability, dan Risk
* **Fokus Utama:** Mengidentifikasi dan mengklasifikasikan aset sistem (Data, Software, Infrastruktur, Human, Reputation), mengidentifikasi ancaman dan aktor ancaman (*threat actors*), observasi kelemahan pasif, pemetaan ke katalog CWE, penyusunan **Asset & Risk Register**, serta skoring keparahan dengan **CVSS v3.1**.
* **Aktivitas & Temuan:**
  * Inventarisasi aset kritis (A-01 Kredensial Pengguna, A-02 Database Transaksi & Keranjang Belanja, A-03 Server Backend & REST API, dsb.).
  * Observasi celah pasif di aplikasi:
    * **CWE-307:** Ketiadaan proteksi brute-force / pembatasan laju (*rate limiting*) pada endpoint login.
    * **CWE-521:** Kebijakan kata sandi lemah (*weak password requirements*) pada registrasi.
    * **CWE-209:** Pengungkapan informasi sensitif melalui pesan galat teknis (*error stack trace*).
    * **CWE-693:** Ketiadaan header keamanan esensial (`Content-Security-Policy`, `Strict-Transport-Security`).
    * **CWE-922 / CWE-1004:** Penyimpanan token otentikasi JWT pada Web Storage / cookie tanpa flag `HttpOnly`.
    * **CWE-639:** Kerentanan otorisasi pada identifier keranjang belanja (*Insecure Direct Object References - IDOR*).
    * **CWE-200:** Akses rute internal aplikasi (*Score Board disclosure*).
  * Menghitung nilai risiko menggunakan matriks $Likelihood \times Impact$ dan kalkulasi nilai dasar CVSS.
* **Laporan Terkait:** `reports/P2_RPL5C_6304240078_6304240069.pdf`

---

### 🔹 Pertemuan 3 — Secure SDLC, Attack Surface & Threat Modeling
* **Fokus Utama:** Penerapan prinsip *Shift-Left Security* pada fase perancangan sistem, inventarisasi *Attack Surface* pada alur fungsional kritis (Login & Checkout), pembuatan **Data Flow Diagram (DFD) Level 1**, penentuan batas kepercayaan (**Trust Boundary**), dan pemodelan ancaman komprehensif menggunakan metodologi **STRIDE**.
* **Aktivitas & Temuan:**
  * **Cakupan Sistem:** Analisis aliran data Login dan Checkout dari aktor Tamu, Pelanggan Terdaftar, hingga Administrator.
  * **Attack Surface Mapping (Lampiran A):** Mengidentifikasi 7 titik masuk data (*entry points* AS-01 s/d AS-07) mencakup antarmuka UI login, form registrasi, pencarian produk, REST API item keranjang (`POST /api/BasketItems`), penentuan alamat (`POST /api/Addresss`), metode pembayaran, dan finalisasi checkout (`POST /rest/basket/:id/checkout`).
  * **DFD Level 1 & Trust Boundary (Lampiran B):** Memetakan relasi antara browser klien (Zona Tidak Tepercaya) menembus *Trust Boundary* menuju kontainer server Juice Shop (Zona Tepercaya) dan database relasional backend.
  * **Pemodelan STRIDE (Lampiran C):**
    * **S**poofing: Pemalsuan kredensial identitas pengguna pada form login akibat ketiadaan MFA/rate limit.
    * **T**ampering: Manipulasi jumlah pesanan dan ID keranjang belanja pada REST API request.
    * **R**epudiation: Penyangkalan transaksi pembayaran akibat minimnya penandatanganan log audit transaksi.
    * **I**nformation Disclosure: Kebocoran token JWT dari *localStorage* dan data sensitif via *unhandled error*.
    * **D**enial of Service: Kehabisan sumber daya server akibat serangan *brute force* / *request flooding*.
    * **E**levation of Privilege: Eksploitasi IDOR keranjang belanja untuk mengakses data keranjang pelanggan lain.
* **Laporan Terkait:** `reports/P3_RPL5C_6304240078_6304240069.docx`

---

### 🔹 Pertemuan 4 — OWASP Top 10:2025 & Pemetaan ke CWE
* **Fokus Utama:** Audit keamanan berbasis observasi pasif berpedoman pada standar **OWASP Top 10:2025**, pemetaan temuan terhadap taksonomi **CWE (Common Weakness Enumeration)**, serta analisis terhadap kategori ancaman modern.
* **Aktivitas & Temuan:**
  * **Vulnerability Checklist (R-09 s/d R-19):** Memenuhi seluruh 10 kategori OWASP Top 10:2025 (A01 - A10) dengan 7 kategori berbukti langsung tangkapan layar:
    1. **A01:2025 - Broken Access Control:** R-14 (CWE-639) — Pola identifier numerik sekuensial pada keranjang belanja.
    2. **A02:2025 - Cryptographic & Security Configuration Failures:** R-12 (CWE-693) — Absennya header CSP dan HSTS.
    3. **A03:2025 - Software Supply Chain Failures:** Analisis integritas paket dependensi pihak ketiga.
    4. **A04:2025 - Insecure Design:** R-13 (CWE-922) — Desain penyimpanan token JWT di `localStorage` peramban klien.
    5. **A05:2025 - Injection:** R-15 (CWE-79) — Refleksi karakter input pencarian katalog langsung ke DOM tanpa sanitasi konteks.
    6. **A07:2025 - Identification and Authentication Failures:** R-10 (CWE-521) & R-11 (CWE-307) — Penerimaan password lemah '12345' dan pengujian login gagal berulang tanpa mekanisme lockout.
    7. **A08:2025 - Software and Data Integrity Failures:** R-16 (CWE-830) — Pemuatan skrip eksternal pihak ketiga tanpa verifikasi Subresource Integrity (SRI).
    8. **A10:2025 - Mishandling of Exceptional Conditions:** R-09 (CWE-209) — Pengungkapan rincian teknis internal server saat memproses rute HTTP yang tidak valid.
  * **Refleksi Kategori Baru A03 & A10:** Pembahasan dampak kerentanan rantai pasok (*supply chain*) pada ekosistem package manager (seperti Composer / npm) serta mitigasi *exception handling* (penonaktifan mode debug produksi dan perancangan *custom error page*).
* **Laporan Terkait:** `reports/P4_RPL5C_6304240078_6304240069.docx`

---

### 🔹 Pertemuan 5 — Injection & Keamanan Input (Materi & Modul)
* **Materi:** `docs/Jobsheet-05-Injection.docx` & `docs/Pertemuan-05-Injection.pptx`.
* **Fokus:** Analisis mendalam celah injeksi (SQL Injection, NoSQL Injection, Command Injection, XSS), pemisahan antara jalur instruksi dan jalur data, serta strategi pencegahan menggunakan *Parameterized Queries*, ORM, dan *Context-Aware Output Encoding*.

---

### 🔹 Ujian Tengah Semester (UTS) — Eksplorasi OWASP Juice Shop dan Pemetaan Permukaan Serangan
* **Fokus Utama:** Konsolidasi menyeluruh hasil eksplorasi arsitektur tiga lapis OWASP Juice Shop v20.3.0 pada Docker lokal (`127.0.0.1:3000`), pemetaan rute antarmuka dan hak akses, pemeriksaan pasif (*read-only*) terhadap endpoint REST API, serta integrasi matriks temuan lintas Pertemuan 2 hingga Pertemuan 5 ke standar **OWASP Top 10:2025** dan **CWE**.
* **Aktivitas & Temuan:**
  * Verifikasi lingkungan kontainer Docker lokal (`bkimminich/juice-shop` v20.3.0) dan dokumentasi antarmuka utama (Katalog Produk, *About Us*, *Customer Feedback* dengan CAPTCHA aritmatika, *Score Board*, dan direktori terbuka `/ftp/`).
  * Pemetaan 12 rute utama aplikasi beserta pemisahan akses publik dan terautentikasi.
  * Pemindaian pasif (*HTTP GET*) pada 12 endpoint backend (termasuk `/rest/admin/application-configuration`, `/api-docs/`, `/ftp/`, dan `/metrics`) yang seluruhnya merespons `HTTP 200 OK` tanpa autentikasi.
  * Integrasi 10 temuan keamanan (`R-01` s/d `R-09` dan `R-20`) lengkap dengan keterkaitan aset, klasifikasi OWASP Top 10:2025, CWE, skor risiko (3 Kritis, 3 Tinggi, 3 Sedang, 1 Rendah), status verifikasi, serta urutan prioritas mitigasi.
* **Laporan Terkait:** `reports/UTS_RPL5C_6304240078.docx`, `reports/UTS_RPL5C_6304240078.pdf`

---

## 🚀 Panduan Menjalankan Lingkungan Lab Lokal

1. **Prasyarat:**
   * Pastikan Docker Desktop telah terpasang dan berjalan di sistem operasi.
   * Browser modern (Google Chrome, Chromium, atau Firefox).

2. **Menjalankan OWASP Juice Shop:**
   ```bash
   docker run --rm -d -p 3000:3000 --name juiceshop bkimminich/juice-shop
   ```

3. **Verifikasi Kontainer Aktif:**
   ```bash
   docker ps
   ```

4. **Akses Antarmuka Web:**
   Buka peramban dan navigasikan ke alamat:
   ```text
   http://localhost:3000
   ```

5. **Menghentikan Kontainer Setelah Praktikum:**
   ```bash
   docker stop juiceshop
   ```

---

## 🤝 Kolaborasi & Kontak

Repositori ini dikelola dan dikembangkan secara bersama oleh mahasiswa program studi **D4 Rekayasa Perangkat Lunak, Politeknik Negeri Bengkalis**:
* **Wan Nur Habibi** ([@SuygetsuVAL](https://github.com/SuygetsuVAL)) — NIM: 6304240078
* **Muhammad Rezkiawan** — NIM: 6304240069
