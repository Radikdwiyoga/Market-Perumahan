<div align="center">

<img src="./public/images/umkm-logo.png" alt="Logo UMKM Mandiri Perumahan Villa Nusa" width="140" />

# MANUAL BOOK (GUIDE BOOK) APLIKASI WEB
## UMKM MANDIRI — MARKETPLACE UMKM PERUMAHAN VILLA NUSA

---

### INFORMASI DOKUMEN & IDENTITAS KELOMPOK

| Informasi Dokumen | Keterangan |
| :--- | :--- |
| **Nama Aplikasi Web** | **UMKM Mandiri — Marketplace UMKM Perumahan Villa Nusa** |
| **URL Produksi (Live)** | [https://market-perumahan.vercel.app](https://market-perumahan.vercel.app) |
| **Repositori Kode Sumber** | [https://github.com/Radikdwiyoga/Market-Perumahan](https://github.com/Radikdwiyoga/Market-Perumahan) |
| **Institusi** | Program Studi Sistem Informasi / Informatika — **Universitas Nusa Mandiri** |
| **Kelompok** | **Kelompok 5** |
| **Versi Dokumen** | Versi 1.0 |
| **Tanggal Pembuatan** | 26 November 2026 |

<br />

### DAFTAR ANGGOTA KELOMPOK

| No | Nama Lengkap | NIM | Peran dalam Proyek |
| :-: | :--- | :---: | :--- |
| 1 | **Cristina Putri** | *(Isi NIM)* | System Analyst & UI/UX Designer |
| 2 | **Radik Dwiyoga** | *(Isi NIM)* | Project Manager & DevOps |
| 3 | **Yohana Basuki** | *(Isi NIM)* | Fullstack / Frontend Developer |

*(Catatan: Sesuaikan kolom NIM di atas sebelum mengekspor dokumen ini ke format PDF A4 untuk pengumpulan akademik).*

</div>

---

## DAFTAR ISI

1. [Halaman Judul & Informasi Dokumen](#manual-book-guide-book-aplikasi-web)
2. [Bab I: Pendahuluan](#bab-i-pendahuluan)
   - [1.1 Deskripsi Aplikasi](#11-deskripsi-aplikasi)
   - [1.2 Fitur Utama Berdasarkan Peran (Role)](#12-fitur-utama-berdasarkan-peran-role)
3. [Bab II: Kebutuhan Sistem (System Requirements)](#bab-ii-kebutuhan-sistem-system-requirements)
   - [2.1 Kebutuhan Perangkat Keras (Hardware)](#21-kebutuhan-perangkat-keras-hardware)
   - [2.2 Kebutuhan Perangkat Lunak (Software)](#22-kebutuhan-perangkat-lunak-software)
4. [Bab III: Panduan Instalasi & Deployment](#bab-iii-panduan-instalasi--deployment)
   - [3.1 Langkah-Langkah Setup Lingkungan Lokal](#31-langkah-langkah-setup-lingkungan-lokal)
   - [3.2 Konfigurasi Environment Variables (.env)](#32-konfigurasi-environment-variables-env)
   - [3.3 Migrasi Database & Data Awal (Seeder)](#33-migrasi-database--data-awal-seeder)
   - [3.4 Langkah-Langkah Deployment ke Server Produksi](#34-langkah-langkah-deployment-ke-server-produksi)
5. [Bab IV: Panduan Penggunaan (User Manual)](#bab-iv-panduan-penggunaan-user-manual)
   - [4.1 Akun Demo Siap Pakai](#41-akun-demo-siap-pakai)
   - [4.2 Alur Proses Bisnis Utama](#42-alur-proses-bisnis-utama)
   - [4.3 Panduan Penggunaan: Pengunjung & Pembeli (Warga)](#43-panduan-penggunaan-pengunjung--pembeli-warga)
   - [4.4 Panduan Penggunaan: Penjual (Seller UMKM)](#44-panduan-penggunaan-penjual-seller-umkm)
   - [4.5 Panduan Penggunaan: Pengelola (Admin)](#45-panduan-penggunaan-pengelola-admin)
6. [Bab V: Panduan Administrator / Maintenance](#bab-v-panduan-administrator--maintenance)
   - [5.1 Cara Mengelola Backup Database & Media Upload](#51-cara-mengelola-backup-database--media-upload)
   - [5.2 Cara Mengelola User Role dan Hak Akses](#52-cara-mengelola-user-role-dan-hak-akses)
   - [5.3 Cara Melakukan Update atau Patch pada Sistem](#53-cara-melakukan-update-atau-patch-pada-sistem)
7. [Bab VI: Troubleshooting & FAQ](#bab-vi-troubleshooting--faq)
   - [6.1 Daftar Error Umum & Solusi Penanganannya](#61-daftar-error-umum--solusi-penanganannya)
   - [6.2 Frequently Asked Questions (FAQ)](#62-frequently-asked-questions-faq)

---

## BAB I: PENDAHULUAN

### 1.1 Deskripsi Aplikasi

**UMKM Mandiri (Marketplace UMKM Perumahan Villa Nusa)** adalah aplikasi web *marketplace multi-vendor* berbasis komunitas yang dirancang khusus untuk menghubungkan pelaku Usaha Mikro, Kecil, dan Menengah (UMKM) warga dengan para penghuni di lingkungan Perumahan Villa Nusa.

**Masalah yang Diselesaikan:**
1. **Promosi tidak terpusat:** Sebelum adanya aplikasi ini, penawaran makanan, sembako, dan jasa warga hanya tersebar di grup percakapan WhatsApp RT/RW sehingga cepat tertumpuk pesan lain dan sulit dicari kembali.
2. **Pencatatan pesanan & stok manual:** Pedagang rumahan kerap mengalami kesalahan rekap pesanan, kehabisan stok mendadak, serta kebingungan mengecek bukti transfer dari banyak pembeli.
3. **Keamanan dan kepercayaan warga:** Transaksi antarwarga membutuhkan verifikasi identitas toko oleh pengurus/admin, transparansi biaya antar (ongkir lokal), batas waktu pembayaran yang jelas, kode ambil di toko (*pickup code*), hingga jalur mediasi komplain yang terdokumentasi.

Melalui **UMKM Mandiri**, seluruh katalog dagangan warga terkumpul dalam satu etalase digital yang rapi, mendukung pemesanan lintas toko (*multi-seller checkout*), penulisan deskripsi produk otomatis berbasis kecerdasan buatan (**Google Gemini AI**), notifikasi **Server-Sent Events (SSE)** secara *real-time*, serta pengiriman notifikasi pesanan masuk otomatis ke **WhatsApp Penjual** melalui integrasi API Gateway **Fonnte**.

---

### 1.2 Fitur Utama Berdasarkan Peran (Role)

Aplikasi membagi hak akses ke dalam tiga peran pengguna terautentikasi (**Buyer**, **Seller**, **Admin**), ditambah akses publik (**Guest**) serta **REST API**:

#### A. Pengunjung Umum (Guest)
- Menjelajahi katalog produk UMKM, banner promosi/iklan sponsor katalog (foto maupun video singkat), dan daftar toko warga.
- Mencari produk berdasarkan kata kunci dan memfilter berdasarkan kategori.
- Melihat halaman detail produk, harga diskon, ketersediaan stok, ulasan pembeli, jam operasional toko, dan metode pembayaran yang didukung toko.
- Melakukan registrasi akun warga baru (lengkap dengan data Blok dan Nomor Rumah) serta login menggunakan Email atau Nomor HP.

#### B. Pembeli / Warga (Buyer)
- **Keranjang & Favorit:** Menyimpan produk favorit dan menambahkan produk dari satu atau beberapa toko sekaligus ke keranjang beserta catatan per item.
- **Checkout Multi-Toko:** Memilih metode pengiriman per toko (*Diantar Penjual* dengan perhitungan ongkir/gratis ongkir otomatis, atau *Ambil di Toko*), serta memilih metode pembayaran (**Transfer Bank**, **QRIS Toko**, atau **COD / Bayar di Tempat**).
- **Manajemen Pembayaran & Pesanan:** Mengunggah foto bukti pembayaran (dengan batas waktu bayar otomatis 15 menit sebelum kedaluwarsa), memantau status pengiriman, melihat kode *pickup* 6 karakter, dan mengonfirmasi pesanan diterima.
- **Interaksi & Purna Jual:** Mengirim pesan langsung ke penjual melalui fitur **Chat Dalam Aplikasi** maupun tautan WhatsApp, menerima notifikasi *real-time*, memberikan rating & ulasan bintang, serta mengajukan **Komplain Pesanan** disertai foto bukti.
- **Pengajuan Buka Toko:** Mengajukan pendaftaran sebagai pedagang UMKM langsung dari akun warga untuk diverifikasi oleh Admin.

#### C. Penjual / Pedagang (Seller)
- **Dashboard Analitik Toko:** Memantau ringkasan pesanan baru, omzet penjualan, status verifikasi toko, dan peringatan produk dengan stok menipis.
- **Manajemen Katalog & AI Deskripsi Produk:** Menambah, mengubah, mengatur harga & persentase diskon, memperbarui stok, mengunggah foto produk (terkompresi otomatis), serta membuat deskripsi produk yang menarik secara otomatis dari nama/foto produk menggunakan **Google Gemini AI**.
- **Pengaturan Operasional Toko:** Mengatur profil & foto toko, jam buka–tutup otomatis, rekening bank & unggah gambar **QRIS Statis**, serta konfigurasi pengantaran (tarif ongkir, minimal belanja, dan ambang batas gratis ongkir).
- **Pemrosesan Pesanan & Notifikasi WhatsApp:** Menerima peringatan pesanan baru secara otomatis ke nomor **WhatsApp** penjual, memverifikasi bukti pembayaran pembeli, memperbarui status pengantaran, serta memvalidasi kode *pickup* saat pembeli mengambil barang di toko.
- **Laporan Penjualan:** Melihat statistik pendapatan berdasarkan rentang tanggal dan mengekspor laporan transaksi ke format **CSV**.

#### D. Pengelola Lingkungan (Admin)
- **Dashboard Eksekutif:** Memantau total pengguna, seller, toko aktif, produk, pesanan, kategori, komplain terbuka, dan antrean pengajuan verifikasi toko.
- **Manajemen Pengguna (Full CRUD) & Verifikasi Seller:** Menambah akun buyer/seller baru, mengedit profil & mereset kata sandi pengguna, menghapus akun non-admin, mengaktifkan/menonaktifkan akses login warga, serta menyetujui atau menolak pengajuan pembukaan toko beserta alasan penolakannya.
- **Manajemen Kategori Produk:** Menambah, mengubah, serta mengaktifkan/menonaktifkan kategori katalog.
- **Kelola Iklan & Sponsor Katalog:** Mengunggah dan mengatur tayangan promosi sponsor berupa gambar atau video singkat di bagian atas halaman katalog utama.
- **Pengawasan Pesanan & Mediasi Komplain:** Memverifikasi atau menolak pembayaran, meninjau bukti foto komplain dari pembeli, dan memperbarui status penyelesaian komplain.
- **Laporan GMV & Audit Log Keamanan:** Mengekspor laporan transaksi keseluruhan (GMV) ke CSV dan memantau rekam jejak aktivitas penting sistem (*Audit Log* berisi waktu, pelaku, alamat IP, dan detail aksi).

#### E. Integrasi REST API (Mobile / Eksternal)
- Menyediakan endpoint RESTful API terproteksi **Laravel Sanctum** (`/api/...`) untuk autentikasi token, katalog produk, kategori, toko, keranjang, favorit, checkout, pembayaran, pengiriman, dan manajemen pesanan seller.

---

## BAB II: KEBUTUHAN SISTEM (SYSTEM REQUIREMENTS)

### 2.1 Kebutuhan Perangkat Keras (Hardware)

Spesifikasi minimal dan rekomendasi perangkat keras untuk pengembangan lokal maupun *server* produksi:

| Komponen | Spesifikasi Minimal (Lokal / Dev) | Spesifikasi Rekomendasi (Server Produksi) |
| :--- | :--- | :--- |
| **Prosesor (CPU)** | Dual-Core 2.0 GHz (x64 / ARM64) | 2 vCPU atau lebih tinggi |
| **Memori (RAM)** | 4 GB RAM | 4 GB – 8 GB RAM (Serverless Function 1024 MB) |
| **Penyimpanan (Storage)** | 2 GB ruang kosong (SSD disarankan) | 10 GB SSD (untuk database, log, dan media upload) |
| **Jaringan (Network)** | Koneksi internet untuk instalasi paket & API | Koneksi internet stabil dengan sertifikat SSL (HTTPS) |

Spesifikasi perangkat pengguna akhir (*Client / Warga*):
- Smartphone (Android / iOS) atau Komputer/Laptop dengan layar responsif dan peramban modern (Google Chrome, Mozilla Firefox, Microsoft Edge, atau Safari versi terbaru).

---

### 2.2 Kebutuhan Perangkat Lunak (Software)

Daftar perangkat lunak, bahasa pemrograman, basis data, ekstensi, dan pustaka utama yang dibutuhkan aplikasi:

| Kategori | Perangkat Lunak / Paket | Versi | Keterangan |
| :--- | :--- | :--- | :--- |
| **Sistem Operasi** | Windows 10/11, Linux (Ubuntu 22.04+), macOS | 64-bit | Lingkungan lokal mendukung Laragon / Herd / Docker |
| **Bahasa Pemrograman** | PHP | **^8.3** (8.3 / 8.4) | Wajib mengaktifkan ekstensi: `pdo_sqlite`, `pdo_mysql`, `pdo_pgsql`, `gd`, `mbstring`, `openssl`, `curl`, `fileinfo` |
| **Framework Backend** | Laravel Framework | **^13.17** | Arsitektur MVC dengan Blade, Eloquent ORM, Queue & Scheduler |
| **Autentikasi API** | Laravel Sanctum | **^4.3** | Token autentikasi untuk REST API |
| **Package Manager PHP** | Composer | **2.x** | Manajemen dependensi PHP |
| **Runtime Frontend** | Node.js & NPM | **Node.js 20.x / 22.x+** | Kompilasi aset CSS dan JavaScript |
| **Bundler & Styling** | Vite & Tailwind CSS | **Vite ^8.0**, **Tailwind ^4.0** | Desain antarmuka modern dan responsif |
| **Database** | SQLite / PostgreSQL / MySQL | SQLite 3.x / PG 15+ / MySQL 8.0+ | SQLite untuk lokal/demo cepat; PostgreSQL (Supabase) atau MySQL 8.0 untuk produksi |
| **Layanan Eksternal** | Google Gemini API & Fonnte API | REST API HTTPS | Opsional: AI pembuat deskripsi produk & WhatsApp API Gateway |
| **Testing & Linter** | PHPUnit & Laravel Pint | PHPUnit ^12.5, Pint ^1.27 | Pengujian otomatis dan perapihan standar kode PSR-12 |

---

## BAB III: PANDUAN INSTALASI & DEPLOYMENT

### 3.1 Langkah-Langkah Setup Lingkungan Lokal

Ikuti tahapan berikut untuk menjalankan proyek di komputer lokal (misalnya menggunakan **Laragon**, **XAMPP**, atau **Laravel Herd**):

1. **Clone Repositori dari GitHub**
   Buka terminal (PowerShell / Command Prompt / Bash), lalu jalankan perintah:
   ```bash
   git clone https://github.com/Radikdwiyoga/Market-Perumahan.git
   cd Market-Perumahan
   ```

2. **Setup Otomatis Satu Perintah (Rekomendasi)**
   Proyek telah dilengkapi skrip `composer setup` yang mengotomatiskan instalasi dependensi PHP, penyalinan `.env`, pembuatan `APP_KEY`, migrasi database, instalasi paket Node.js, dan *build* aset frontend:
   ```bash
   composer setup
   ```

3. **Setup Manual (Alternatif Langkah demi Langkah)**
   Apabila ingin menjalankan proses instalasi satu per satu:
   ```bash
   composer install
   cp .env.example .env
   php artisan key:generate
   npm install
   npm run build
   ```

4. **Buat Symbolic Link Penyimpanan Media**
   Agar foto produk, foto toko, banner promosi, QRIS, dan bukti pembayaran dapat diakses publik melalui `/storage`:
   ```bash
   php artisan storage:link
   ```

5. **Menjalankan Server Lokal**
   Jalankan seluruh layanan pengembangan (server HTTP Laravel, *queue worker*, log *viewer* Pail, dan Vite HMR) secara serentak:
   ```bash
   composer run dev
   ```
   Atau jalankan secara terpisah pada dua terminal:
   ```bash
   # Terminal 1 - Server Aplikasi PHP
   php artisan serve

   # Terminal 2 - Asset Bundler Vite (opsional saat mengubah tampilan)
   npm run dev
   ```
   Buka peramban dan akses alamat **`http://localhost:8000`**.

---

### 3.2 Konfigurasi Environment Variables (`.env`)

Buka file `.env` di direktori utama proyek dan sesuaikan parameter penting berikut:

```ini
# Identitas & Mode Aplikasi
APP_NAME="UMKM Mandiri"
APP_ENV=local
APP_KEY=base64:ISI_OTOMATIS_DARI_KEY_GENERATE
APP_DEBUG=true
APP_URL=http://localhost:8000
APP_LOCALE=id

# Konfigurasi Database Lokal (Default: SQLite)
DB_CONNECTION=sqlite

# Contoh Konfigurasi Database Produksi (MySQL 8.0 / PostgreSQL Supabase)
# DB_CONNECTION=pgsql
# DB_HOST=aws-0-ap-southeast-1.pooler.supabase.com
# DB_PORT=6543
# DB_DATABASE=postgres
# DB_USERNAME=postgres.projectref
# DB_PASSWORD=kata_sandi_database
# DB_SSLMODE=require

# Session, Queue, dan Cache
SESSION_DRIVER=database
QUEUE_CONNECTION=database
CACHE_STORE=database

# Konfigurasi Bisnis Marketplace
PAYMENT_EXPIRY_MINUTES=15
BACKUP_RETENTION_DAYS=90

# Integrasi AI Deskripsi Produk (Google AI Studio - Gemini)
GOOGLE_AI_API_KEY=masukkan_api_key_gemini_anda
GOOGLE_AI_MODEL=gemini-3.8-flash
AI_DESCRIPTION_LIMIT_PER_MINUTE=6

# Integrasi Notifikasi WhatsApp Penjual (Fonnte API Gateway)
FONNTE_ENABLED=true
FONNTE_TOKEN=masukkan_token_device_fonnte_anda
```

**Penjelasan Variabel Kunci:**
- `PAYMENT_EXPIRY_MINUTES`: Durasi batas waktu pembayaran pesanan transfer bank/QRIS (default `15` menit) sebelum dibatalkan otomatis oleh sistem dan stok dikembalikan.
- `BACKUP_RETENTION_DAYS`: Lama penyimpanan arsip *backup* harian dalam satuan hari (default `90` hari).
- `GOOGLE_AI_API_KEY`: Kunci API dari [Google AI Studio](https://aistudio.google.com/apikey) untuk mengaktifkan tombol *"Buat deskripsi dengan AI"* di halaman produk penjual. Biarkan kosong jika ingin menonaktifkan fitur AI.
- `FONNTE_ENABLED` & `FONNTE_TOKEN`: Mengaktifkan pengiriman pesan WhatsApp otomatis ke nomor HP penjual setiap kali ada pesanan baru masuk (token diperoleh dari dashboard [Fonnte](https://fonnte.com)).

---

### 3.3 Migrasi Database & Data Awal (Seeder)

1. **Untuk Database SQLite:**
   Pastikan file kosong `database/database.sqlite` sudah tersedia (dibuat otomatis saat `composer setup`), lalu jalankan migrasi:
   ```bash
   php artisan migrate
   ```

2. **Untuk Database MySQL / PostgreSQL:**
   Buat *database* kosong terlebih dahulu di MySQL/PostgreSQL, sesuaikan `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, dan `DB_PASSWORD` pada `.env`, kemudian jalankan:
   ```bash
   php artisan migrate --force
   ```

3. **Mengisi Data Contoh / Akun Demo & Katalog Dummy (Seeding):**
   Jalankan perintah *seeder* untuk membuat akun demo (Admin, Buyer, 2 Seller terverifikasi) beserta 5 kategori dan 10 produk contoh lengkap dengan foto:
   ```bash
   php artisan db:seed
   ```
   *(Tips: Gunakan `php artisan migrate:fresh --seed` pada lingkungan lokal apabila ingin mengosongkan seluruh tabel dan mengisi ulang data demo dari awal).*

---

### 3.4 Langkah-Langkah Deployment ke Server Produksi

Aplikasi ini telah dikonfigurasi siap tayang (*production-ready*) baik pada arsitektur **Serverless (Vercel)** maupun **Container / VPS / PaaS (Nixpacks / Linux Server)**.

#### A. Deployment ke Vercel (Serverless PHP — Aktif Saat Ini)
Proyek dilengkapi file `vercel.json` (runtime `vercel-php`) dan *entrypoint* `api/index.php` yang secara otomatis menyiapkan direktori tulis sementara (`/tmp/storage`) pada lingkungan *serverless*.

1. Pastikan aset frontend telah di-*build* dan terbarui:
   ```bash
   npm run build
   ```
2. Pasang Vercel CLI dan login ke akun Vercel:
   ```bash
   npm install -g vercel
   vercel login
   ```
3. Hubungkan repositori GitHub `Radikdwiyoga/Market-Perumahan` ke project Vercel:
   ```bash
   vercel link --project market-perumahan
   ```
4. Atur *Environment Variables* produksi melalui Dashboard Vercel (**Settings -> Environment Variables**) atau CLI:
   - `APP_NAME="UMKM Mandiri"`
   - `APP_ENV=production`
   - `APP_DEBUG=false`
   - `APP_KEY=base64:...`
   - `FONNTE_ENABLED=true` & `FONNTE_TOKEN=...`
   - Kredensial database eksternal (`DB_CONNECTION=pgsql` beserta `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`) untuk penyimpanan persisten.
5. Publikasikan ke produksi:
   ```bash
   vercel --prod
   ```
   Aplikasi dapat diakses langsung melalui **[https://market-perumahan.vercel.app](https://market-perumahan.vercel.app)**.

#### B. Deployment ke VPS / Cloud Container (Ubuntu + Nginx / PaaS Nixpacks)
1. Tarik kode terbaru di server, pasang paket produksi tanpa paket *dev*, dan *build* aset:
   ```bash
   composer install --no-dev --optimize-autoloader
   npm ci && npm run build
   ```
2. Atur hak akses folder `storage` dan `bootstrap/cache`, jalankan tautan publik, migrasi skema, dan optimasi cache konfigurasi:
   ```bash
   chmod -R 775 storage bootstrap/cache
   php artisan storage:link --force
   php artisan migrate --force
   php artisan optimize
   ```
3. Aktifkan *Cron Job* sistem operasi (setiap menit) untuk mengeksekusi penjadwalan otomatis Laravel (pembatalan pesanan kedaluwarsa & *backup* harian):
   ```cron
   * * * * * cd /path/ke/Market-Perumahan && php artisan schedule:run >> /dev/null 2>&1
   ```

---

## BAB IV: PANDUAN PENGGUNAAN (USER MANUAL)

### 4.1 Akun Demo Siap Pakai

Untuk mempermudah pengujian seluruh peran pengguna pada sistem, tersedia akun demo berikut (seluruh akun menggunakan kata sandi **`password`**):

| Peran (Role) | Nama Pengguna | Email Login | Nomor HP Login | Keterangan Akses |
| :--- | :--- | :--- | :--- | :--- |
| **Admin** | Demo Admin | `admin@example.com` | `081200000099` | Panel Admin (`/admin`), kelola user, kategori, iklan sponsor, verifikasi toko & komplain |
| **Seller 1** | Pak Budi | `seller1@example.com` | `081298765401` | Panel Penjual (`/seller`) — Toko **Warung Berkah Tetangga** (Sembako) |
| **Seller 2** | Bu Dewi | `seller2@example.com` | `081298765402` | Panel Penjual (`/seller`) — Toko **Dapur Rasa Bunda Dewi** (Kuliner & Minuman) |
| **Buyer** | Siti Aminah | `buyer@example.com` | `081200000001` | Akun warga pembeli untuk simulasi keranjang, checkout, chat & ulasan |

---

### 4.2 Alur Proses Bisnis Utama

#### 1. Alur Registrasi Warga & Persetujuan Pembukaan Toko (Seller Onboarding)
1. Warga mendaftar akun baru di halaman **Daftar** dengan mengisi nama lengkap, nomor HP aktif, email (opsional), alamat, blok, nomor rumah, dan kata sandi. Akun otomatis berstatus **Buyer Aktif**.
2. Warga yang memiliki usaha rumahan membuka menu **Ajukan Toko UMKM** (`/seller/apply`), lalu mengisi nama toko, nomor WhatsApp toko, alamat, dan deskripsi usaha.
3. Pengajuan masuk ke antrean **Menunggu Verifikasi (`pending`)** di Panel Admin.
4. **Admin** meninjau kelengkapan data toko:
   - Jika **Disetujui (`approved`)**: Peran akun berubah menjadi **Seller**, status toko dibuka (`open`), dan penjual menerima notifikasi bahwa toko siap berjualan.
   - Jika **Ditolak (`rejected`)**: Admin wajib mencantumkan alasan penolakan; pendaftar menerima notifikasi beserta alasan agar dapat memperbaiki pengajuannya.

```mermaid
flowchart LR
    A["Warga Registrasi Akun"] --> B["Akun Buyer Aktif"]
    B --> C["Isi Form Pengajuan Toko"]
    C --> D{"Review oleh Admin"}
    D -- "Disetujui" --> E["Role Seller & Toko Terbuka"]
    D -- "Ditolak + Alasan" --> F["Notifikasi Perbaikan Data"]
    F --> C
```

#### 2. Alur Belanja, Checkout Multi-Toko, Pembayaran & Penyelesaian Pesanan
1. **Pemilihan Produk:** Pembeli memilih produk dari satu atau beberapa toko warga dan memasukkannya ke **Keranjang**.
2. **Checkout Multi-Seller:** Sistem otomatis mengelompokkan isi keranjang per toko (*Sub-Order*). Pembeli menentukan metode pengiriman masing-masing toko (*Diantar Penjual* atau *Ambil di Toko*) dan metode pembayaran (*Transfer Bank*, *QRIS*, atau *COD*).
3. **Kunci Stok & Notifikasi Otomatis:** Begitu pesanan dibuat, stok produk langsung dikurangi, sistem mengirim notifikasi dalam aplikasi ke pembeli & penjual, serta mengirimkan **pesan WhatsApp otomatis** ke nomor penjual berisi rincian pesanan.
4. **Verifikasi Pembayaran (Batas 15 Menit):**
   - Untuk *Transfer Bank / QRIS*, pembeli wajib mengunggah foto bukti bayar sebelum **15 menit**. Jika melewati batas waktu tanpa pembayaran, penjadwal sistem (`orders:cancel-expired`) otomatis membatalkan pesanan dan memulihkan stok produk.
   - Penjual (atau Admin) memeriksa bukti bayar lalu menekan **Verifikasi Pembayaran**. Untuk metode *COD*, pesanan dapat langsung diproses dan pembayaran diselesaikan saat barang diserahkan.
5. **Pengiriman / Pengambilan & Selesai:**
   - Jika *Diantar Penjual*: Penjual memperbarui status bertahap (`Diproses` -> `Sedang Diantar` -> `Tiba di Tujuan`), lalu Pembeli menekan **Konfirmasi Pesanan Diterima**.
   - Jika *Ambil di Toko*: Sistem menerbitkan **6 digit Kode Pickup** pada detail pesanan pembeli; saat warga mengambil barang, penjual memasukkan kode tersebut untuk menandai transaksi selesai.
6. **Ulasan atau Komplain:** Setelah pesanan berstatus selesai/diterima, pembeli dapat memberikan rating bintang & ulasan produk, atau mengajukan tiket komplain disertai foto bukti apabila barang tidak sesuai.

<div align="center">
  <img src="./references/buyer-market-umkm.png" alt="Poster Alur Transaksi Pembeli" width="820" />
  <p><em>Gambar 4.1 — Ringkasan Visual Alur Belanja & Transaksi Warga pada Aplikasi UMKM Mandiri</em></p>
</div>

---

### 4.3 Panduan Penggunaan: Pengunjung & Pembeli (Warga)

#### Langkah 1: Menjelajahi Beranda Katalog & Detail Produk
1. Buka alamat aplikasi **[https://market-perumahan.vercel.app](https://market-perumahan.vercel.app)**.
2. Pada halaman utama, warga dapat melihat banner promosi sponsor di bagian atas, mencari produk melalui kolom pencarian, atau menekan tombol filter kategori (*Sembako*, *Makanan & Kuliner*, *Minuman Segar*, *Camilan & Snack*, *Rumah Tangga*).
3. Klik salah satu kartu produk untuk melihat foto ukuran penuh, deskripsi lengkap, ketersediaan stok, profil toko penjual, metode pembayaran yang diterima toko, serta ulasan pembeli sebelumnya.

<div align="center">
  <table>
    <tr>
      <td align="center" width="33%">
        <img src="./screenshots-panduan/guest/marketplace-mobile.png" alt="Halaman Beranda dan Katalog" width="230" /><br />
        <sub><em>Gambar 4.2 — Halaman Beranda & Katalog Produk UMKM</em></sub>
      </td>
      <td align="center" width="33%">
        <img src="./screenshots-panduan/guest/product-detail-1-mobile.png" alt="Halaman Detail Produk" width="230" /><br />
        <sub><em>Gambar 4.3 — Halaman Detail Produk & Informasi Stok</em></sub>
      </td>
      <td align="center" width="33%">
        <img src="./screenshots-panduan/guest/store-detail-1-mobile.png" alt="Halaman Profil Toko Warga" width="230" /><br />
        <sub><em>Gambar 4.4 — Halaman Profil & Etalase Toko Warga</em></sub>
      </td>
    </tr>
  </table>
</div>

---

#### Langkah 2: Registrasi Akun Warga & Login
1. Klik tombol **Daftar** pada pojok kanan atas untuk membuat akun warga baru.
2. Lengkapi formulir pendaftaran: **Nama Lengkap**, **Nomor HP Aktif**, **Email** (opsional), **Alamat Rumah**, **Blok**, **Nomor Rumah**, serta **Kata Sandi** beserta konfirmasinya, lalu klik **Daftar Sekarang**.
3. Jika sudah memiliki akun, klik menu **Masuk**, ketik **Nomor HP atau Email** beserta **Kata Sandi**, lalu tekan tombol **Masuk**.

<div align="center">
  <table>
    <tr>
      <td align="center" width="50%">
        <img src="./screenshots-panduan/guest/register-mobile.png" alt="Formulir Registrasi Warga" width="240" /><br />
        <sub><em>Gambar 4.5 — Formulir Pendaftaran Akun Warga Baru</em></sub>
      </td>
      <td align="center" width="50%">
        <img src="./screenshots-panduan/guest/login-mobile.png" alt="Halaman Login Pengguna" width="240" /><br />
        <sub><em>Gambar 4.6 — Halaman Login (Mendukung Nomor HP atau Email)</em></sub>
      </td>
    </tr>
  </table>
</div>

---

#### Langkah 3: Mengelola Keranjang Belanja, Favorit & Melakukan Checkout
1. Setelah login sebagai pembeli, buka produk yang diinginkan, atur jumlah pembelian, lalu tekan **Tambah ke Keranjang** (atau tekan ikon hati untuk menyimpan ke daftar **Favorit**).
2. Buka halaman **Keranjang** untuk meninjau daftar belanjaan, mengubah kuantitas, atau menulis catatan khusus pada produk (misalnya *"Sambal dipisah"*), lalu tekan **Lanjut ke Checkout**.
3. Pada halaman **Checkout**:
   - Pilih metode pengiriman pada masing-masing toko (**Diantar penjual** atau **Ambil di toko**).
   - Periksa alamat pengantaran rumah dan tambahkan patokan rumah jika diperlukan.
   - Pilih metode pembayaran (**Transfer Bank**, **QRIS**, atau **COD**) lalu klik **Buat Pesanan**.

<div align="center">
  <table>
    <tr>
      <td align="center" width="33%">
        <img src="./screenshots-panduan/buyer/favorites-mobile.png" alt="Daftar Produk Favorit" width="230" /><br />
        <sub><em>Gambar 4.7 — Daftar Produk Favorit Pembeli</em></sub>
      </td>
      <td align="center" width="33%">
        <img src="./screenshots-panduan/buyer/cart-with-product-mobile.png" alt="Halaman Keranjang Belanja" width="230" /><br />
        <sub><em>Gambar 4.8 — Halaman Keranjang Belanja dengan Produk</em></sub>
      </td>
      <td align="center" width="33%">
        <img src="./screenshots-panduan/buyer/checkout-mobile.png" alt="Halaman Checkout Multi-Toko" width="230" /><br />
        <sub><em>Gambar 4.9 — Halaman Checkout & Pilihan Pengiriman/Pembayaran</em></sub>
      </td>
    </tr>
  </table>
</div>

---

#### Langkah 4: Upload Bukti Pembayaran, Pantau Pesanan, Chat & Komplain
1. Setelah pesanan dibuat, sistem mengarahkan ke halaman **Detail Pesanan**. Apabila memilih Transfer Bank atau QRIS, unggah foto struk/tangkapan layar bukti bayar pada formulir **Upload Bukti Pembayaran** sebelum batas waktu 15 menit berakhir.
2. Pembeli dapat menghubungi penjual kapan saja melalui fitur **Chat** di dalam aplikasi untuk menanyakan ketersediaan atau detail pengiriman.
3. Pantau perubahan status pesanan melalui menu **Pesanan Saya** dan ikon lonceng **Notifikasi**. Ketika pesanan telah sampai, klik tombol **Pesanan Diterima** dan berikan ulasan bintang.
4. Apabila terdapat kendala pada barang yang diterima, klik **Ajukan Komplain** pada detail pesanan, isi kronologi masalah, dan lampirkan foto bukti untuk ditindaklanjuti Admin.

<div align="center">
  <table>
    <tr>
      <td align="center" width="25%">
        <img src="./screenshots-panduan/buyer/order-detail-1-mobile.png" alt="Detail Pesanan dan Upload Bukti Bayar" width="200" /><br />
        <sub><em>Gambar 4.10 — Detail Pesanan, QRIS/Rekening & Upload Bukti Bayar</em></sub>
      </td>
      <td align="center" width="25%">
        <img src="./screenshots-panduan/buyer/chat-detail-1-mobile.png" alt="Fitur Chat Pembeli dan Penjual" width="200" /><br />
        <sub><em>Gambar 4.11 — Ruang Percakapan (Chat) Langsung dengan Penjual</em></sub>
      </td>
      <td align="center" width="25%">
        <img src="./screenshots-panduan/buyer/notifications-mobile.png" alt="Halaman Notifikasi Realtime" width="200" /><br />
        <sub><em>Gambar 4.12 — Daftar Notifikasi Status Transaksi Warga</em></sub>
      </td>
      <td align="center" width="25%">
        <img src="./screenshots-panduan/buyer/complaint-create-1-mobile.png" alt="Form Pengajuan Komplain" width="200" /><br />
        <sub><em>Gambar 4.13 — Formulir Pengajuan Komplain Beserta Bukti Foto</em></sub>
      </td>
    </tr>
  </table>
</div>

---

#### Langkah 5: Mengajukan Pembukaan Toko UMKM (Dari Akun Buyer)
1. Buka **Dashboard Akun** pembeli, kemudian klik tombol **Ajukan Jadi Penjual / Buka Toko**.
2. Isi **Nama Toko**, **Nomor HP/WhatsApp Toko**, **Alamat Lengkap Lokasi Usaha**, dan **Deskripsi Usaha**, lalu tekan **Kirim Pengajuan** dan tunggu verifikasi dari pengelola (Admin).

<div align="center">
  <table>
    <tr>
      <td align="center" width="50%">
        <img src="./screenshots-panduan/buyer/dashboard-mobile.png" alt="Dashboard Akun Pembeli" width="240" /><br />
        <sub><em>Gambar 4.14 — Dashboard Akun Pembeli & Menu Akses Cepat</em></sub>
      </td>
      <td align="center" width="50%">
        <img src="./screenshots-panduan/buyer/seller-application-mobile.png" alt="Formulir Pengajuan Toko Seller" width="240" /><br />
        <sub><em>Gambar 4.15 — Formulir Pengajuan Pembukaan Toko UMKM Warga</em></sub>
      </td>
    </tr>
  </table>
</div>

---

### 4.4 Panduan Penggunaan: Penjual (Seller UMKM)

<div align="center">
  <img src="./references/seller-market-umkm.png" alt="Poster Panduan Panel Penjual" width="820" />
  <p><em>Gambar 4.16 — Ringkasan Alur Operasional Panel Penjual UMKM</em></p>
</div>

#### Langkah 1: Mengatur Profil Toko, Pembayaran (Rekening/QRIS) & Pengiriman
1. Login menggunakan akun Seller dan buka **Dashboard Seller** (`/seller`).
2. Masuk ke menu **Pengaturan Toko** untuk memperbarui nama toko, deskripsi, foto banner toko, status buka/tutup, serta jam operasional harian.
3. Masuk ke menu **Pengaturan Pembayaran** untuk mengisi nama bank, nomor rekening, nama pemilik rekening, serta mengunggah gambar **QRIS Toko** agar pembeli dapat memilih pembayaran QRIS saat *checkout*.
4. Masuk ke menu **Pengaturan Pengiriman** untuk mengaktifkan layanan *Diantar Penjual* dan/atau *Ambil di Toko*, mengatur tarif ongkir lokal, minimal nominal pesanan, dan batas nominal belanja untuk **Gratis Ongkir**.

<div align="center">
  <table>
    <tr>
      <td align="center" width="25%">
        <img src="./screenshots-panduan/seller/dashboard-mobile.png" alt="Dashboard Seller UMKM" width="200" /><br />
        <sub><em>Gambar 4.17 — Dashboard Utama Penjual & Ringkasan Tokonya</em></sub>
      </td>
      <td align="center" width="25%">
        <img src="./screenshots-panduan/seller/store-edit-mobile.png" alt="Pengaturan Profil dan Jam Buka Toko" width="200" /><br />
        <sub><em>Gambar 4.18 — Pengaturan Profil & Jam Operasional Toko</em></sub>
      </td>
      <td align="center" width="25%">
        <img src="./screenshots-panduan/seller/payment-edit-mobile.png" alt="Pengaturan Rekening dan QRIS" width="200" /><br />
        <sub><em>Gambar 4.19 — Pengaturan Rekening Bank & Upload QRIS Statis</em></sub>
      </td>
      <td align="center" width="25%">
        <img src="./screenshots-panduan/seller/shipping-edit-mobile.png" alt="Pengaturan Pengiriman dan Ongkir" width="200" /><br />
        <sub><em>Gambar 4.20 — Pengaturan Metode Kirim, Ongkir & Gratis Ongkir</em></sub>
      </td>
    </tr>
  </table>
</div>

---

#### Langkah 2: Mengelola Produk & Membuat Deskripsi Otomatis dengan AI
1. Buka menu **Produk Toko** (`/seller/products`) lalu klik **Tambah Produk**.
2. Isi nama produk, pilih kategori, masukkan harga satuan, diskon opsional (%), stok awal, dan unggah foto produk.
3. Klik tombol **Buat Deskripsi dengan AI** — sistem akan menganalisis nama, kategori, dan foto produk melalui Google Gemini AI untuk menuliskan deskripsi produk yang menarik secara otomatis.
4. Klik **Simpan Produk** untuk menayangkan barang di katalog warga.

<div align="center">
  <table>
    <tr>
      <td align="center" width="50%">
        <img src="./screenshots-panduan/seller/products-mobile.png" alt="Daftar Produk Toko Seller" width="240" /><br />
        <sub><em>Gambar 4.21 — Daftar Manajemen Produk Milik Penjual</em></sub>
      </td>
      <td align="center" width="50%">
        <img src="./screenshots-panduan/seller/product-create-mobile.png" alt="Form Tambah Produk dan AI Deskripsi" width="240" /><br />
        <sub><em>Gambar 4.22 — Form Tambah Produk Dilengkapi Generator Deskripsi AI</em></sub>
      </td>
    </tr>
  </table>
</div>

---

#### Langkah 3: Memproses Pesanan Masuk, Verifikasi Bayar & Laporan Penjualan
1. Saat pembeli membuat pesanan baru, penjual langsung menerima **pesan WhatsApp otomatis** beserta tautan menuju daftar pesanan masuk (`/seller/orders`).
2. Buka detail pesanan untuk memeriksa rincian item dan catatan pembeli:
   - Tekan **Verifikasi Pembayaran** setelah memastikan dana transfer/QRIS telah masuk.
   - Perbarui status pengiriman menjadi **Diproses**, **Siap Diambil / Sedang Diantar**, hingga **Terkirim**.
   - Untuk pesanan *Ambil di Toko*, masukkan **6 digit Kode Pickup** yang ditunjukkan oleh pembeli lalu klik **Verifikasi Pengambilan**.
3. Buka menu **Laporan Penjualan** (`/seller/reports`) untuk memantau total omzet dan mengunduh rekap transaksi dalam bentuk file **CSV**.

<div align="center">
  <table>
    <tr>
      <td align="center" width="33%">
        <img src="./screenshots-panduan/seller/orders-mobile.png" alt="Daftar Pesanan Masuk Seller" width="230" /><br />
        <sub><em>Gambar 4.23 — Daftar Pesanan Masuk di Panel Penjual</em></sub>
      </td>
      <td align="center" width="33%">
        <img src="./screenshots-panduan/seller/order-detail-1-mobile.png" alt="Detail Pemrosesan Pesanan Seller" width="230" /><br />
        <sub><em>Gambar 4.24 — Verifikasi Pembayaran & Update Pengiriman</em></sub>
      </td>
      <td align="center" width="33%">
        <img src="./screenshots-panduan/seller/reports-mobile.png" alt="Laporan Penjualan dan Ekspor CSV Seller" width="230" /><br />
        <sub><em>Gambar 4.25 — Statistik Omzet & Ekspor CSV Penjual</em></sub>
      </td>
    </tr>
  </table>
</div>

---

### 4.5 Panduan Penggunaan: Pengelola (Admin)

<div align="center">
  <img src="./references/admin-market-umkm.png" alt="Poster Panduan Panel Admin" width="820" />
  <p><em>Gambar 4.26 — Ringkasan Tata Kelola Lingkungan pada Panel Admin</em></p>
</div>

#### Langkah 1: Dashboard Admin, Manajemen Pengguna & Verifikasi Seller
1. Login menggunakan akun Admin (`admin@example.com`) dan akses **Panel Admin** (`/admin`).
2. Pada kartu **Manajemen Pengguna**, klik **Kelola Pengguna** (`/admin/users`) untuk melihat seluruh daftar warga, memfilter berdasarkan peran (*Buyer*, *Seller*, *Admin*) maupun status verifikasi toko (*Menunggu Verifikasi* / *Ditolak*).
3. Admin dapat melakukan tindakan:
   - **Buat Akun:** Menambahkan akun buyer atau seller baru (beserta profil tokonya) secara langsung.
   - **Setujui / Tolak Pengajuan Toko:** Memverifikasi pembukaan toko warga baru atau menolak disertai alasan tertulis.
   - **Edit / Nonaktifkan / Hapus Akun:** Memperbarui data profil/kata sandi pengguna, membekukan akses login pengguna bermasalah, atau menghapus akun.

<div align="center">
  <table>
    <tr>
      <td align="center" width="33%">
        <img src="./screenshots-panduan/admin/dashboard-mobile.png" alt="Halaman Dashboard Panel Admin" width="230" /><br />
        <sub><em>Gambar 4.27 — Halaman Dashboard Utama Panel Admin</em></sub>
      </td>
      <td align="center" width="33%">
        <img src="./screenshots-panduan/admin/users-mobile.png" alt="Manajemen Pengguna dan Verifikasi Toko" width="230" /><br />
        <sub><em>Gambar 4.28 — Manajemen Pengguna & Persetujuan Toko Warga</em></sub>
      </td>
      <td align="center" width="33%">
        <img src="./screenshots-panduan/admin/user-create-mobile.png" alt="Form Tambah Akun oleh Admin" width="230" /><br />
        <sub><em>Gambar 4.29 — Formulir Pembuatan Akun Baru oleh Admin</em></sub>
      </td>
    </tr>
  </table>
</div>

---

#### Langkah 2: Mengelola Kategori, Iklan Sponsor, Komplain, Laporan & Audit Log
1. **Kelola Kategori (`/admin/categories`):** Menambah kategori produk baru, mengedit nama/deskripsi kategori, atau menonaktifkan kategori yang tidak lagi digunakan.
2. **Kelola Iklan & Sponsor (`/admin/promotions`):** Mengunggah foto poster atau video pendek sponsor lengkap dengan judul, subjudul, tautan tujuan, urutan tampil, dan masa tayang aktif di halaman utama katalog.
3. **Monitoring Pesanan (`/admin/orders`) & Mediasi Komplain (`/admin/complaints`):** Memantau transaksi lintas toko, membantu memverifikasi/menolak bukti bayar, serta meninjau laporan komplain pembeli beserta foto buktinya hingga berstatus selesai (*resolved*).
4. **Statistik GMV (`/admin/reports`) & Audit Log (`/admin/audit-logs`):** Melihat nilai perputaran transaksi (*Gross Merchandise Value*), mengekspor laporan CSV, dan mengaudit riwayat aktivitas keamanan sistem.

<div align="center">
  <table>
    <tr>
      <td align="center" width="25%">
        <img src="./screenshots-panduan/admin/categories-mobile.png" alt="Manajemen Kategori Produk" width="200" /><br />
        <sub><em>Gambar 4.30 — Halaman Manajemen Kategori Katalog</em></sub>
      </td>
      <td align="center" width="25%">
        <img src="./screenshots-panduan/admin/complaints-mobile.png" alt="Tindak Lanjut Komplain Pembeli" width="200" /><br />
        <sub><em>Gambar 4.31 — Mediasi & Tindak Lanjut Komplain Warga</em></sub>
      </td>
      <td align="center" width="25%">
        <img src="./screenshots-panduan/admin/reports-mobile.png" alt="Laporan Statistik GMV Admin" width="200" /><br />
        <sub><em>Gambar 4.32 — Statistik Penjualan Perumahan & Ekspor CSV</em></sub>
      </td>
      <td align="center" width="25%">
        <img src="./screenshots-panduan/admin/audit-logs-mobile.png" alt="Rekam Jejak Audit Log Sistem" width="200" /><br />
        <sub><em>Gambar 4.33 — Audit Log Aktivitas Penting & Keamanan</em></sub>
      </td>
    </tr>
  </table>
</div>

---

## BAB V: PANDUAN ADMINISTRATOR / MAINTENANCE

### 5.1 Cara Mengelola Backup Database & Media Upload

Aplikasi memiliki sistem pencadangan (*backup*) terintegrasi melalui kelas `App\Support\BackupManager` dan perintah Artisan `site:backup` yang mendukung tiga mesin database sekaligus (**SQLite**, **MySQL**, dan **PostgreSQL**), termasuk penyalinan seluruh berkas unggahan warga (`storage/app/public`).

1. **Menjalankan Backup Manual Kapan Saja:**
   Jalankan perintah berikut pada terminal server:
   ```bash
   php artisan site:backup
   ```
   Output yang dihasilkan akan membuat folder *snapshot* berstempel waktu di `storage/backups/YYYY-MM-DD_HHMMSS/` yang berisi:
   - `database/database.sqlite` (untuk SQLite) atau `database/database.sql.gz` terkompresi (hasil `mysqldump` / `pg_dump` untuk MySQL/PostgreSQL).
   - `uploads/` (salinan utuh foto produk, toko, QRIS, iklan, dan bukti pembayaran).

2. **Penjadwalan Backup Harian Otomatis & Retensi:**
   - Pada `routes/console.php`, perintah `site:backup` telah dijadwalkan berjalan otomatis **setiap hari pukul 02:30 dini hari** (`Schedule::command('site:backup')->dailyAt('02:30')->withoutOverlapping()`).
   - *Snapshot* yang usianya melebihi nilai `BACKUP_RETENTION_DAYS` pada `.env` (default `90` hari) akan dihapus otomatis (*pruned*) setiap kali proses backup berjalan agar ruang penyimpanan server tidak penuh.
   - Untuk database cloud seperti **Supabase PostgreSQL**, administrator juga dapat mengunduh snapshot cadangan melalui menu **Database -> Backups** pada dashboard Supabase.

---

### 5.2 Cara Mengelola User Role dan Hak Akses

Sistem menerapkan kontrol akses berbasis peran (*Role-Based Access Control*) dan pengamanan status akun berlapis:

| Peran (`role`) | Cakupan Hak Akses Utama | Proteksi Sistem |
| :--- | :--- | :--- |
| `buyer` | Belanja katalog, keranjang, favorit, checkout, upload bukti bayar, chat, ulasan, komplain, pengajuan buka toko | Dibatasi pada rute transaksi warga; tidak bisa mengakses `/seller` (kecuali `/seller/apply`) maupun `/admin` |
| `seller` | Seluruh fitur pengelolaan toko, produk + AI, QRIS/ongkir, pemrosesan order toko sendiri, laporan penjualan toko | Toko hanya tampil ke publik bila `status = active` **dan** `verification_status = approved` |
| `admin` | Kendali penuh `/admin`: CRUD pengguna, verifikasi toko, kategori, iklan sponsor, mediasi komplain, laporan GMV, audit log | Akun ber-role `admin` dilindungi agar tidak dapat dinonaktifkan atau dihapus dari panel demi mencegah *lockout* pengelola |

**Prosedur Pengelolaan oleh Administrator:**
1. **Menambah Pengguna Baru:** Buka `/admin/users/create`, pilih role `Buyer` atau `Seller`. Jika memilih `Seller`, isi pula informasi profil tokonya; akun akan langsung aktif.
2. **Mengubah Data / Mereset Kata Sandi Warga:** Buka `/admin/users`, klik tombol **Edit** pada baris pengguna. Kosongkan kolom password jika hanya ingin mengubah data profil/toko, atau isi password baru minimal 8 karakter apabila warga lupa kata sandi.
3. **Membekukan Akses Pengguna (`Nonaktifkan Akun`):** Klik tombol **Nonaktifkan akun** pada `/admin/users`. Middleware `EnsureUserIsActive` (`active`) akan langsung memutus akses pengguna yang dinonaktifkan pada seluruh rute terautentikasi, dan apabila pengguna tersebut adalah Seller, tokonya otomatis ikut ditutup sementara (`suspended`).
4. **Menghapus Akun:** Klik tombol **Hapus** dan konfirmasi dialog peringatan. Seluruh tindakan pengelolaan akun tercatat otomatis ke dalam tabel **Audit Log**.

---

### 5.3 Cara Melakukan Update atau Patch pada Sistem

Setiap kali terdapat penambahan fitur atau perbaikan *bug* (*patch*), lakukan langkah pemeliharaan berikut secara berurutan agar layanan tetap stabil:

1. **Verifikasi Kualitas Kode & Pengujian di Lokal Sebelum Rilis:**
   ```bash
   # Rapikan standar penulisan kode PHP dengan Laravel Pint
   vendor/bin/pint --dirty

   # Jalankan rangkaian pengujian otomatis (Unit & Feature Test)
   php artisan test --compact

   # Kompilasi ulang aset CSS & JS produksi
   npm run build
   ```
   *(Catatan: Jika menargetkan deployment pre-built Vercel pada direktori `dist`, salin pula hasil build terbaru dari `public/build` ke `dist/build`).*

2. **Unggah Pembaruan ke Repositori GitHub:**
   ```bash
   git add .
   git commit -m "fix: deskripsi pembaruan atau patch sistem"
   git push origin main
   ```

3. **Penerapan di Server Produksi:**
   - **Pada Vercel (Terhubung GitHub):** Push ke branch `main` akan memicu deployment baru secara otomatis, atau jalankan `vercel --prod --yes` melalui terminal.
   - **Pada VPS / Dedicated Hosting:**
     ```bash
     php artisan down
     git pull origin main
     composer install --no-dev --optimize-autoloader
     php artisan migrate --force
     php artisan optimize:clear
     php artisan optimize
     php artisan up
     ```

---

## BAB VI: TROUBLESHOOTING & FAQ

### 6.1 Daftar Error Umum & Solusi Penanganannya

| No | Gejala / Pesan Error | Penyebab Utama | Solusi Penanganan |
| :-: | :--- | :--- | :--- |
| 1 | **`ViteException: Unable to locate file in Vite manifest`** | Aset frontend belum dikompilasi ke folder `public/build`. | Jalankan `npm install && npm run build` untuk produksi, atau `npm run dev` saat pengembangan lokal. |
| 2 | **Foto produk / QRIS / bukti bayar tidak muncul (Broken Image 404)** | Symbolic link `public/storage` belum dibuat atau mengarah ke path komputer lama. | Jalankan perintah `php artisan storage:link --force` dan pastikan izin baca pada folder `storage/app/public`. |
| 3 | **Gagal mengunggah foto produk / Error kompresi gambar** | Ekstensi `gd` pada PHP belum aktif atau ukuran file melebihi batas `upload_max_filesize`. | Aktifkan `extension=gd` pada `php.ini`, pastikan ukuran foto sesuai batas form, dan cek izin tulis direktori `storage`. |
| 4 | **Notifikasi WhatsApp tidak terkirim ke penjual (`invalid token`)** | Variabel `FONNTE_ENABLED` masih `false`, `FONNTE_TOKEN` salah, atau perangkat WA di Fonnte terputus. | Buka dashboard Fonnte, pastikan status *device* **`connect`**, perbarui `FONNTE_TOKEN` di `.env` / Vercel, lalu bersihkan cache konfigurasi (`php artisan config:clear`). |
| 5 | **Tombol "Buat Deskripsi dengan AI" gagal / muncul peringatan kuota** | `GOOGLE_AI_API_KEY` belum diisi, kuota per menit terlampaui (batas 6x/menit), atau server model utama sibuk (HTTP 503). | Pastikan `GOOGLE_AI_API_KEY` valid di `.env`. Sistem telah dilengkapi *auto-fallback* model cadangan; tunggu 1 menit bila terkena pembatas laju (*rate limit*). |
| 6 | **Error `SQLSTATE[26000]` / Prepared Statement pada PostgreSQL Supabase** | Koneksi ke port *connection pooler* (PgBouncer) Supabase tanpa emulasi PDO. | Pastikan `PDO::ATTR_EMULATE_PREPARES => true` aktif pada konfigurasi `pgsql` di `config/database.php` (sudah terpasang secara bawaan pada proyek ini). |
| 7 | **Error `419 Page Expired` saat login atau submit formulir** | Sesi pengguna telah habis masa berlakunya atau domain cookie tidak sesuai `APP_URL`. | Muat ulang (*refresh*) halaman formulir, pastikan nilai `APP_URL` sesuai domain aktif, lalu ulangi pengiriman form. |

---

### 6.2 Frequently Asked Questions (FAQ)

**Q1: Apakah warga bisa berbelanja dari dua toko berbeda dalam satu kali *checkout*?**
> **A:** Bisa. Sistem mendukung **Multi-Seller Checkout**. Keranjang akan otomatis memisahkan rincian ongkos kirim dan membuat sub-pesanan (*Seller Order*) untuk masing-masing toko dalam satu nomor pesanan induk.

**Q2: Mengapa pesanan saya tiba-tiba berubah menjadi "Dibatalkan" secara otomatis?**
> **A:** Untuk metode pembayaran **Transfer Bank** dan **QRIS**, sistem memberikan waktu **15 menit** (`PAYMENT_EXPIRY_MINUTES`) untuk menyelesaikan pembayaran. Apabila melewati batas waktu tersebut tanpa pembayaran yang valid, pesanan dibatalkan otomatis agar stok barang dapat dibeli oleh warga lainnya.

**Q3: Mengapa metode pembayaran QRIS tidak bisa dipilih saat *checkout*?**
> **A:** Opsi pembayaran QRIS hanya diaktifkan apabila **seluruh toko** yang produknya ada di dalam keranjang Anda sudah mengunggah gambar QRIS toko mereka di menu *Pengaturan Pembayaran Seller*. Jika salah satu toko belum mengunggah QRIS, Anda tetap dapat menggunakan *Transfer Bank* atau *COD*.

**Q4: Apakah setiap penjual harus mendaftar ke Fonnte agar bisa menerima notifikasi WhatsApp?**
> **A:** **Tidak perlu.** Cukup 1 nomor WhatsApp pengirim resmi milik pengelola/marketplace yang dihubungkan ke Fonnte (`FONNTE_TOKEN`). Sistem akan otomatis mengirimkan notifikasi pesanan dari nomor resmi tersebut ke nomor HP masing-masing penjual yang terdaftar di profil toko/akunnya.

**Q5: Bagaimana jika saya lupa kata sandi akun saya?**
> **A:** Warga maupun penjual dapat menghubungi Pengurus / Admin lingkungan. Admin dapat langsung mengatur ulang kata sandi baru melalui menu **Panel Admin -> Manajemen Pengguna -> Edit**.

**Q6: Bagaimana cara mencetak dokumen Manual Book ini menjadi file PDF A4 sesuai format pengumpulan?**
> **A:** Anda dapat membuka file `MANUAL_BOOK.md` menggunakan ekstensi *Markdown PDF* di VS Code atau membukanya melalui pratinjau cetak browser/editor dengan pengaturan: **Ukuran Kertas A4**, **Font Arial / Times New Roman 11–12 pt**, **Spasi 1.15–1.5**, dan mengaktifkan opsi *Background Graphics* agar seluruh gambar tangkapan layar dan tabel tercetak tajam.
