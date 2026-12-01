# Product Requirements Document (PRD): Schoolpay (Website Pembayaran SPP)

## 1. Overview & Pendahuluan
Schoolpay adalah platform berbasis web yang dirancang untuk mendigitalisasi dan menyederhanakan sistem pembayaran Sumbangan Pembinaan Pendidikan (SPP) dan iuran sekolah lainnya. Sistem ini dibangun untuk mempermudah pihak sekolah (tata usaha/bendahara) dalam mengelola tagihan, memonitor riwayat pembayaran, serta menyediakan kemudahan akses bagi orang tua/siswa untuk membayar SPP secara transparan.

* **Teknologi Utama:** PHP, Laravel Framework
* **Target Pengguna:** Administrator Sekolah (Admin/Bendahara), Siswa, dan Orang Tua/Wali Murid.

## 2. Tujuan & Sasaran (Objectives)
* Mengganti sistem pencatatan manual/buku kas fisik menjadi digital yang terpusat dan aman.
* Meminimalisir keterlambatan pembayaran SPP melalui fitur notifikasi dan rekapitulasi otomatis.
* Menyediakan laporan keuangan bulanan/tahunan yang akurat dan dapat diekspor dengan mudah.
* Memberikan transparansi riwayat pembayaran bagi orang tua dan siswa.

## 3. Peran Pengguna (User Roles & Permissions)

### 1. Administrator / Bendahara Sekolah
* Mengelola data master (Data Siswa, Kelas, Tahun Ajaran, Nominal SPP).
* Mengatur dan menghasilkan (*generate*) tagihan bulanan secara massal atau per individu.
* Memvalidasi pembayaran (jika menggunakan metode verifikasi manual/transfer bank) atau memantau *webhook payment gateway*.
* Mencetak laporan pembayaran dan rekap tunggakan siswa.

### 2. Siswa / Orang Tua
* Melakukan *login* menggunakan akun pribadi.
* Melihat status pembayaran SPP (Lunas / Belum Lunas) bulan berjalan maupun tunggakan sebelumnya.
* Melihat instruksi pembayaran dan melakukan konfirmasi pembayaran (*upload* bukti transfer jika manual).
* Mengunduh/mencetak kwitansi pembayaran digital.

## 4. Fitur Utama (Core Features)

### A. Modul Autentikasi & Manajemen Pengguna
* **Login Multi-Role:** Menggunakan sistem autentikasi Laravel (bisa memanfaatkan Laravel Breeze/Jetstream atau *custom auth* dengan *middleware* role).
* **Manajemen Profil:** Ubah kata sandi dan informasi profil dasar.

### B. Modul Dashboard & Statistik
* **Dashboard Admin:**
  * Ringkasan total siswa aktif, total pembayaran bulan ini, dan total siswa yang menunggak.
  * Grafik pemasukan SPP per bulan.
* **Dashboard Siswa/Orang Tua:**
  * Status tagihan aktif bulan ini.
  * Pintasan cepat untuk melihat riwayat pembayaran terakhir.

### C. Modul Data Master (Admin Only)
* **Manajemen Kelas & Jurusan:** Pengelompokan siswa berdasarkan kelas (misal: X RPL 1, XI TKJ 2).
* **Manajemen Data Siswa:** CRUD data siswa yang terhubung dengan NIS/NISN, Kelas, dan Kontak Orang Tua.
* **Pengaturan Tarif SPP:** Penentuan nominal SPP berdasarkan tahun ajaran atau kategori tertentu.

### D. Modul Transaksi & Pembayaran SPP
* **Generate Tagihan Bulanan:** Sistem otomatis membuat tagihan rutin setiap tanggal tertentu untuk setiap siswa aktif.
* **Pencatatan Pembayaran:**
  * *Manual:* Admin mencatat pembayaran secara tunai atau memvalidasi bukti transfer yang diunggah oleh siswa/orang tua.
  * *Otomatis (Opsional/Pengembangan Lanjutan):* Integrasi dengan Midtrans, Xendit, atau Tripay untuk *payment gateway* (Virtual Account, QRIS, E-Wallet).
* **Generasi Kwitansi:** Cetak PDF kwitansi pembayaran sah menggunakan package seperti `barryvdh/laravel-dompdf`.

### E. Modul Laporan & Rekapitulasi
* **Laporan Pembayaran Harian/Bulanan:** Filter laporan berdasarkan tanggal, kelas, atau status lunas/belum lunas.
* **Ekspor Data:** Fitur ekspor laporan ke format Excel (`maatwebsite/excel`) dan PDF untuk keperluan audit sekolah.

## 5. Arsitektur Teknis & Database (Laravel Stack)
* **Framework:** Laravel 10.x / 11.x
* **Database:** MySQL / MariaDB
* **Struktur Database Utama (Migration Schema):**
  * `users` (id, name, email, password, role [admin, student, parent])
  * `students` (id, user_id, nis, nisn, name, class_id, phone, address)
  * `classes` (id, class_name, major)
  * `tariffs` (id, major_id, amount, academic_year)
  * `invoices` (id, student_id, month, year, amount, status [unpaid, paid], paid_at)
  * `payments` (id, invoice_id, payment_method, proof_image, verified_by, created_at)

## 6. Non-Functional Requirements
* **Keamanan:** Mencegah celah keamanan umum seperti SQL Injection, XSS, dan CSRF menggunakan fitur bawaan Laravel. Password di-*hash* menggunakan bcrypt.
* **Responsif:** Antarmuka menggunakan Bootstrap 5 / Tailwind CSS agar nyaman diakses melalui perangkat seluler maupun komputer desktop.
* **Performa:** Waktu muat halaman optimal dengan penerapan *database indexing* pada kolom kunci (seperti `nis` dan `student_id`).

## 7. Rencana Pengembangan (Milestones)
1. **Fase 1 (Setup & Database):** Konfigurasi Laravel, perancangan migrasi database, dan autentikasi multi-role.
2. **Fase 2 (Core Features):** Pembuatan CRUD Data Master (Siswa & Kelas) dan modul *Generate Tagihan*.
3. **Fase 3 (Transaction & Reporting):** Implementasi alur pembayaran, unggah bukti bayar, cetak kwitansi PDF, dan laporan Excel.
4. **Fase 4 (Testing & Deployment):** Uji coba sistem, perbaikan *bug*, dan rilis ke server produksi.

*Dokumen PRD ini disesuaikan khusus untuk pengembangan menggunakan stack Laravel dan PHP.*