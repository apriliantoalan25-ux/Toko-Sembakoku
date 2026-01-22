# 🛒 Toko Sembako Online

Aplikasi e-commerce modern untuk toko sembako dengan fitur lengkap menggunakan Laravel 12 dan Filament Admin Panel.

## 👥 Tim Pengembang

- **Ryan Tarigan** - Project Manager
- **John** - UI/UX Designer
- **Alan** - Programmer
- **Charlos** - Analyst
- **Brigita Sagala** - Operational Manager
- **Paigo Siagian** - Backend Developer

## 🎯 Fitur Utama

### Untuk Pelanggan:
- ✅ Registrasi & Login
- ✅ Browse produk dengan search & filter
- ✅ Keranjang belanja
- ✅ Checkout dengan 15 metode pembayaran
- ✅ Sistem voucher & diskon
- ✅ Review & rating produk
- ✅ Wishlist/Favorites
- ✅ Order history & tracking
- ✅ Profile management dengan avatar
- ✅ Buy Now (direct checkout)

### Untuk Admin:
- ✅ Dashboard statistik
- ✅ Manajemen produk (CRUD)
- ✅ Manajemen pesanan
- ✅ Manajemen user
- ✅ Update status pesanan
- ✅ Modern admin panel (Filament)

## 🛠️ Teknologi yang Digunakan

- **Backend**: Laravel 12.19.3
- **Frontend**: Blade Templates, TailwindCSS
- **Admin Panel**: Filament v3.3.30
- **Database**: MySQL
- **PHP**: 8.4.16
- **JavaScript**: Vanilla JS (AJAX, Modal System)
- **Maps**: Leaflet.js

## 📦 Instalasi

### 1. Clone Repository
```bash
git clone [repository-url]
cd TokoSembaako
```

### 2. Install Dependencies
```bash
composer install
npm install
```

### 3. Setup Environment
```bash
cp .env.example .env
php artisan key:generate
```

### 4. Konfigurasi Database
Edit file `.env`:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=alan
DB_USERNAME=root
DB_PASSWORD=
```

### 5. Migrasi & Seed Database
```bash
php artisan migrate
php artisan db:seed
```

### 6. Link Storage
```bash
php artisan storage:link
```

### 7. Jalankan Server
```bash
php artisan serve --port=7777
```

Akses aplikasi di: `http://localhost:7777`

## 👤 Akun Default

### Admin:
- **Email**: alanaja123@gmail.com
- **Password**: alanaja123

### User Demo:
Buat akun baru melalui halaman register

## 💳 Metode Pembayaran

### E-Wallet & QRIS:
- QRIS
- GoPay
- OVO
- DANA
- ShopeePay
- LinkAja

### Virtual Account:
- BCA Virtual Account
- Mandiri Virtual Account
- BNI Virtual Account
- BRI Virtual Account
- Permata Virtual Account

### Retail & Lainnya:
- Alfamart
- Indomaret
- Transfer Bank
- COD (Cash on Delivery)

## 🎫 Voucher Tersedia

| Kode | Diskon | Min. Pembelian | Maks. Diskon |
|------|--------|----------------|--------------|
| DISKON10 | 10% | Rp 50.000 | Rp 20.000 |
| HEMAT15 | 15% | Rp 100.000 | Rp 50.000 |
| GRATIS5K | Rp 5.000 | Rp 25.000 | - |
| WELCOME20K | Rp 20.000 | Rp 150.000 | - |
| MEGA25 | 25% | Rp 200.000 | Rp 100.000 |

## 📱 Fitur Unggulan

### 1. Sistem Voucher Real-time
- Validasi AJAX tanpa reload
- Support percentage & fixed discount
- Minimal purchase & maximum discount
- Usage limit & expiry date

### 2. Buy Now Feature
- Checkout langsung tanpa keranjang
- Modal konfirmasi
- Session management

### 3. Autocomplete Search
- Search produk berdasarkan huruf awal
- Dropdown dengan gambar & detail
- Real-time filtering

### 4. Modal Dialog System
- 5 tipe modal (Confirmation, Warning, Info, Error, Success)
- Gradient backgrounds
- Smooth animations

### 5. Modern UI/UX
- Gradient purple theme
- Glass card effects
- Responsive design
- Smooth animations

## 📂 Struktur Database

### Tables:
- `users` - Data pengguna
- `products` - Data produk
- `orders` - Data pesanan
- `order_items` - Detail item pesanan
- `vouchers` - Data voucher
- `reviews` - Review produk
- `favorites` - Wishlist produk
- `cache` - Cache system
- `jobs` - Queue jobs

## 🔐 Keamanan

- ✅ CSRF Protection
- ✅ SQL Injection Prevention (Eloquent ORM)
- ✅ XSS Protection (Blade Templating)
- ✅ Password Hashing (bcrypt)
- ✅ Authentication & Authorization
- ✅ File Upload Validation
- ✅ Input Validation

## 📊 Performance

- ✅ Eager Loading (No N+1 Query)
- ✅ Query Optimization
- ✅ Cache System
- ✅ Session Management

## 📞 Kontak

- **Telepon**: +62 831-2091-0978
- **Lokasi**: Medan, Sumatera Utara

## 📄 Dokumentasi Tambahan

- `MODAL_USAGE_GUIDE.md` - Panduan modal dialog
- `VOUCHER_GUIDE.md` - Panduan sistem voucher
- `PROJECT_FEATURES.md` - Daftar fitur lengkap
- `SYSTEM_CHECK_REPORT.md` - Laporan pengecekan sistem

## 📝 License

Project ini dibuat untuk keperluan tugas/assignment.

---

**Dibuat dengan ❤️ oleh Tim Pengembang**  
**Tahun**: 2026
