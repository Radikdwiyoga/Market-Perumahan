<div align="center">

<img src="./public/images/umkm-logo.png" alt="Logo UMKM Mandiri" width="120" />

# UMKM Mandiri — Perumahan Villa Nusa

Platform *marketplace multi-vendor* khusus lingkungan perumahan yang memudahkan warga membeli dan menjual produk/kebutuhan harian langsung dari pedagang (UMKM) tetangga sendiri.

🌐 **Live Website (Vercel):** [https://market-perumahan.vercel.app](https://market-perumahan.vercel.app)  
📖 **Manual Book Lengkap (Guide Book):** [Lihat `MANUAL_BOOK.md`](./MANUAL_BOOK.md)

</div>

---

## ✨ Fitur Utama

### 🛒 Pembeli / Warga (`buyer`)
- Jelajahi katalog produk UMKM, banner iklan/sponsor katalog (foto & video), pencarian, dan filter kategori.
- Keranjang belanja lintas toko, catatan pesanan per produk, dan daftar produk favorit.
- **Checkout Multi-Seller** dengan pilihan *Diantar Penjual* (perhitungan ongkir & gratis ongkir otomatis) atau *Ambil di Toko* (verifikasi 6 digit kode *pickup*).
- Metode pembayaran **Transfer Bank**, **QRIS Toko**, dan **COD**, dilengkapi unggah bukti pembayaran & batas waktu bayar otomatis (15 menit).
- Notifikasi *real-time* (SSE), fitur **Chat** langsung ke pedagang, rating & ulasan produk, komplain pesanan dengan bukti foto, serta formulir pengajuan buka toko.

### 🏪 Penjual UMKM (`seller`)
- Dashboard analitik omzet, pesanan masuk, dan peringatan stok menipis.
- Manajemen produk lengkap dengan **Generator Deskripsi Produk Otomatis berbasis AI (Google Gemini)**.
- Pengaturan profil & jam buka toko, unggah QRIS & rekening bank, serta pengaturan tarif pengantaran lokal.
- **Notifikasi WhatsApp Otomatis (Fonnte API Gateway)** ke nomor HP penjual setiap kali ada pesanan baru masuk.
- Verifikasi bukti bayar, pembaruan status pengiriman, validasi kode *pickup*, dan ekspor laporan penjualan CSV.

### 🛡️ Pengelola / Admin (`admin`)
- Dashboard ringkasan ekosistem, statistik GMV, dan ekspor laporan transaksi CSV.
- **Manajemen Pengguna (Full CRUD):** Tambah, edit profil/reset password, aktif/nonaktifkan akun, hapus akun, serta setujui/tolak pengajuan verifikasi toko warga.
- Manajemen kategori produk serta halaman khusus **Kelola Iklan & Sponsor Katalog** (mendukung media gambar dan video pendek).
- Pengawasan pembayaran pesanan, mediasi komplain warga, sistem backup harian (`site:backup`), dan **Audit Log** aktivitas sistem.

### 🔌 REST API
- Endpoint REST API berbasis token **Laravel Sanctum** (`/api/...`) untuk integrasi aplikasi *mobile* atau klien eksternal.

---

## 🔑 Akun Demo (Siap Uji Coba)

Seluruh akun demo menggunakan kata sandi: **`password`**

| Peran | Nama | Email | Nomor HP | Keterangan |
| :--- | :--- | :--- | :--- | :--- |
| **Admin** | Demo Admin | `admin@example.com` | `081200000099` | Panel Admin (`/admin`) |
| **Seller 1** | Pak Budi | `seller1@example.com` | `081298765401` | Toko *Warung Berkah Tetangga* (`/seller`) |
| **Seller 2** | Bu Dewi | `seller2@example.com` | `081298765402` | Toko *Dapur Rasa Bunda Dewi* (`/seller`) |
| **Buyer** | Siti Aminah | `buyer@example.com` | `081200000001` | Akun warga pembeli |

---

## 🛠️ Teknologi yang Digunakan

- **Backend:** PHP 8.3+, Laravel 13, Laravel Sanctum
- **Frontend:** Blade Templates, Tailwind CSS v4, Vite 8
- **Database:** SQLite (pengembangan lokal / demo cepat), PostgreSQL (Supabase) / MySQL 8.0 (produksi)
- **Integrasi Pihak Ketiga:** Google Gemini API (AI Deskripsi Produk), Fonnte WhatsApp API Gateway (Notifikasi Order)
- **Quality & Testing:** PHPUnit 12, Laravel Pint

---

## 🚀 Panduan Instalasi Cepat

```bash
git clone https://github.com/Radikdwiyoga/Market-Perumahan.git
cd Market-Perumahan
composer setup
php artisan storage:link
php artisan db:seed
```

Menjalankan aplikasi pada lingkungan lokal:

```bash
composer run dev
```

Aplikasi dapat diakses melalui `http://localhost:8000`.

Untuk panduan lengkap mencakup **Kebutuhan Sistem, Konfigurasi `.env`, Deployment Produksi, Panduan Penggunaan Bergambar (User Manual), Pemeliharaan/Backup Database, serta Troubleshooting & FAQ**, silakan baca dokumen **[MANUAL_BOOK.md](./MANUAL_BOOK.md)**.

---

## 🧪 Pengujian & Standar Kode

```bash
# Menjalankan unit & feature test
php artisan test --compact

# Merapikan format kode PHP
vendor/bin/pint --dirty
```

---

## 📂 Struktur Direktori Utama

- `app/Http/Controllers/` — Controller aplikasi web (Pembeli, Seller, Admin) & `Api/` untuk REST API
- `app/Models/` — Model Eloquent (`User`, `SellerProfile`, `Product`, `Order`, `SellerOrder`, `Payment`, `SponsoredAd`, dll.)
- `app/Services/` & `app/Support/` — Layanan bisnis (`OrderService`, `WhatsappService`, `BackupManager`, `AuditLogger`, dll.)
- `resources/views/` — Antarmuka Blade (`marketplace`, `seller`, `admin`, `auth`, `checkout`, `orders`, `chat`)
- `routes/web.php` & `routes/api.php` — Definisi rute web dan REST API
- `database/migrations/` & `database/seeders/` — Skema tabel dan *seeder* data demo
- `screenshots-panduan/` & `references/` — Dokumentasi tangkapan layar antarmuka dan diagram alur pengguna
- `MANUAL_BOOK.md` — Dokumen Manual Book (Guide Book) lengkap sesuai standar struktur akademik
