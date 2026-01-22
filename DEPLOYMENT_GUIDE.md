# 🚀 Panduan Deploy Toko Sembako Online

Panduan lengkap step-by-step untuk publish/deploy project ini.

---

## 📋 Pilihan Platform Deploy

### 1. **GitHub (Gratis)** - Untuk Portfolio/Tugas ⭐ RECOMMENDED
### 2. **Shared Hosting** - Untuk Website Live (Niagahoster, Hostinger)
### 3. **VPS/Cloud** - Untuk Production (DigitalOcean, AWS)
### 4. **Localhost Demo** - Untuk Presentasi Tugas

---

# 🎯 OPTION 1: Deploy ke GitHub (GRATIS)

## ✅ Paling Cocok untuk: Tugas, Portfolio, Source Code Sharing

### Step 1: Persiapan Project

```bash
# 1. Buka terminal di folder project
cd D:\Laravel 4TIC\TokoSembaako

# 2. Pastikan .gitignore sudah ada
# File .gitignore sudah otomatis ada di Laravel
```

### Step 2: Buat Repository di GitHub

1. Buka https://github.com
2. Login ke akun GitHub Anda
3. Klik tombol **"New"** atau **"+"** → **"New repository"**
4. Isi form:
   - **Repository name**: `toko-sembako-online`
   - **Description**: `E-commerce Toko Sembako dengan Laravel & Filament`
   - **Public** atau **Private** (pilih sesuai kebutuhan)
   - **JANGAN** centang "Initialize with README" (sudah ada)
5. Klik **"Create repository"**

### Step 3: Upload ke GitHub

```bash
# 1. Initialize Git (jika belum)
git init

# 2. Add semua file
git add .

# 3. Commit pertama
git commit -m "Initial commit - Toko Sembako Online"

# 4. Tambahkan remote GitHub (ganti dengan URL repo Anda)
git remote add origin https://github.com/username/toko-sembako-online.git

# 5. Push ke GitHub
git branch -M main
git push -u origin main
```

### Step 4: Buat File .env.example

```bash
# Copy .env ke .env.example (untuk dokumentasi)
copy .env .env.example

# Edit .env.example, hapus data sensitif:
# - APP_KEY=
# - DB_PASSWORD=
# - Ganti DB_DATABASE=your_database_name

# Add dan commit
git add .env.example
git commit -m "Add .env.example"
git push
```

### Step 5: Tambahkan Screenshots (Optional)

```bash
# 1. Buat folder screenshots
mkdir screenshots

# 2. Ambil screenshot:
# - Homepage
# - Product listing
# - Cart
# - Checkout
# - Admin panel

# 3. Simpan di folder screenshots/

# 4. Add dan commit
git add screenshots/
git commit -m "Add screenshots"
git push
```

### ✅ Selesai! Repository Anda sudah online di GitHub

**Link untuk dibagikan**: `https://github.com/username/toko-sembako-online`

---

# 🌐 OPTION 2: Deploy ke Shared Hosting

## ✅ Paling Cocok untuk: Website Live, Demo Online

### Platform Recommended:
- **Niagahoster** (Rp 20.000/bulan)
- **Hostinger** (Rp 25.000/bulan)
- **Rumahweb** (Rp 30.000/bulan)

### Step 1: Persiapan File

```bash
# 1. Optimize project
php artisan config:cache
php artisan route:cache
php artisan view:cache

# 2. Zip project (tanpa node_modules & vendor)
# Hapus folder:
# - node_modules
# - vendor
# - storage/logs/*.log

# 3. Zip seluruh folder project
```

### Step 2: Setup Hosting

1. **Beli Hosting & Domain**
   - Pilih paket hosting PHP (minimal PHP 8.1)
   - Pilih domain (contoh: tokosembako.com)

2. **Login ke cPanel**
   - Buka cPanel dari email hosting
   - Login dengan username & password

### Step 3: Upload File

1. **Buka File Manager** di cPanel
2. **Masuk ke folder** `public_html`
3. **Upload** file ZIP project
4. **Extract** file ZIP
5. **Pindahkan** semua file dari folder `TokoSembaako` ke `public_html`

### Step 4: Setup Database

1. **Buka MySQL Databases** di cPanel
2. **Buat Database Baru**:
   - Database name: `tokosembako_db`
   - Klik "Create Database"
3. **Buat User Database**:
   - Username: `tokosembako_user`
   - Password: (buat password kuat)
   - Klik "Create User"
4. **Add User to Database**:
   - Pilih user dan database
   - Centang "ALL PRIVILEGES"
   - Klik "Make Changes"

### Step 5: Konfigurasi .env

1. **Edit file .env** via File Manager atau FTP:

```env
APP_NAME="Toko Sembako"
APP_ENV=production
APP_KEY=base64:... (generate baru)
APP_DEBUG=false
APP_URL=https://tokosembako.com

DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=tokosembako_db
DB_USERNAME=tokosembako_user
DB_PASSWORD=your_password_here
```

### Step 6: Install Dependencies

**Via SSH (jika tersedia):**
```bash
# 1. Login SSH
ssh username@tokosembako.com

# 2. Masuk ke folder
cd public_html

# 3. Install Composer dependencies
composer install --optimize-autoloader --no-dev

# 4. Generate key
php artisan key:generate

# 5. Migrate database
php artisan migrate --force

# 6. Seed data
php artisan db:seed --force

# 7. Link storage
php artisan storage:link

# 8. Set permissions
chmod -R 755 storage bootstrap/cache
```

**Tanpa SSH (via cPanel Terminal):**
- Gunakan Terminal di cPanel
- Jalankan command yang sama

### Step 7: Setup .htaccess

Buat file `.htaccess` di `public_html`:

```apache
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteRule ^(.*)$ public/$1 [L]
</IfModule>
```

### Step 8: Test Website

1. Buka `https://tokosembako.com`
2. Test login admin: `alanaja123@gmail.com` / `alanaja123`
3. Test fitur-fitur utama

### ✅ Selesai! Website Anda sudah online

---

# ☁️ OPTION 3: Deploy ke VPS/Cloud

## ✅ Paling Cocok untuk: Production, Scalable

### Platform Recommended:
- **DigitalOcean** ($6/month)
- **Vultr** ($5/month)
- **AWS Lightsail** ($5/month)

### Step 1: Setup Server

```bash
# 1. Buat Droplet/Instance
# - OS: Ubuntu 22.04 LTS
# - RAM: Minimal 1GB
# - Storage: 25GB

# 2. Login SSH
ssh root@your_server_ip

# 3. Update system
apt update && apt upgrade -y
```

### Step 2: Install LEMP Stack

```bash
# 1. Install Nginx
apt install nginx -y

# 2. Install MySQL
apt install mysql-server -y
mysql_secure_installation

# 3. Install PHP 8.4
apt install software-properties-common -y
add-apt-repository ppa:ondrej/php -y
apt update
apt install php8.4-fpm php8.4-mysql php8.4-mbstring php8.4-xml php8.4-bcmath php8.4-curl php8.4-zip php8.4-gd -y

# 4. Install Composer
curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer

# 5. Install Node.js
curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
apt install nodejs -y
```

### Step 3: Setup Database

```bash
# 1. Login MySQL
mysql -u root -p

# 2. Buat database dan user
CREATE DATABASE tokosembako;
CREATE USER 'tokosembako'@'localhost' IDENTIFIED BY 'strong_password';
GRANT ALL PRIVILEGES ON tokosembako.* TO 'tokosembako'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### Step 4: Deploy Project

```bash
# 1. Clone dari GitHub
cd /var/www
git clone https://github.com/username/toko-sembako-online.git
cd toko-sembako-online

# 2. Install dependencies
composer install --optimize-autoloader --no-dev
npm install
npm run build

# 3. Setup .env
cp .env.example .env
nano .env
# Edit sesuai konfigurasi server

# 4. Generate key
php artisan key:generate

# 5. Migrate & seed
php artisan migrate --force
php artisan db:seed --force

# 6. Link storage
php artisan storage:link

# 7. Set permissions
chown -R www-data:www-data /var/www/toko-sembako-online
chmod -R 755 /var/www/toko-sembako-online/storage
chmod -R 755 /var/www/toko-sembako-online/bootstrap/cache
```

### Step 5: Configure Nginx

```bash
# 1. Buat config file
nano /etc/nginx/sites-available/tokosembako

# 2. Paste config ini:
```

```nginx
server {
    listen 80;
    server_name tokosembako.com www.tokosembako.com;
    root /var/www/toko-sembako-online/public;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.4-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

```bash
# 3. Enable site
ln -s /etc/nginx/sites-available/tokosembako /etc/nginx/sites-enabled/

# 4. Test config
nginx -t

# 5. Restart Nginx
systemctl restart nginx
```

### Step 6: Setup SSL (HTTPS)

```bash
# 1. Install Certbot
apt install certbot python3-certbot-nginx -y

# 2. Generate SSL
certbot --nginx -d tokosembako.com -d www.tokosembako.com

# 3. Auto-renewal
certbot renew --dry-run
```

### ✅ Selesai! Website Anda sudah online dengan HTTPS

---

# 💻 OPTION 4: Demo Localhost (Untuk Presentasi)

## ✅ Paling Cocok untuk: Presentasi Tugas, Demo Dosen

### Step 1: Persiapan

```bash
# 1. Pastikan server running
php artisan serve --port=7777

# 2. Buka browser
http://localhost:7777
```

### Step 2: Buat Video Demo (Optional)

**Tools Recording:**
- **OBS Studio** (Gratis)
- **Bandicam**
- **Windows Game Bar** (Win + G)

**Yang Perlu Direkam:**
1. Homepage & product listing (30 detik)
2. Search & filter produk (20 detik)
3. Add to cart & checkout (1 menit)
4. Apply voucher (30 detik)
5. Order confirmation (20 detik)
6. Admin panel (1 menit)
7. Manage products & orders (1 menit)

**Total durasi**: 4-5 menit

### Step 3: Buat Presentasi PowerPoint

**Slide yang Perlu Ada:**
1. **Cover** - Judul project & tim
2. **Latar Belakang** - Kenapa buat project ini
3. **Fitur Utama** - List 10-15 fitur
4. **Teknologi** - Laravel, Filament, MySQL, dll
5. **Demo** - Screenshot atau embed video
6. **Database Design** - ERD diagram
7. **Security** - CSRF, validation, dll
8. **Kesimpulan** - Hasil & pembelajaran

### ✅ Siap untuk presentasi!

---

# 📦 Checklist Sebelum Deploy

## ✅ File & Konfigurasi
- [ ] README.md lengkap
- [ ] .env.example tersedia
- [ ] .gitignore proper
- [ ] Dokumentasi lengkap
- [ ] Screenshots tersedia

## ✅ Code Quality
- [ ] Tidak ada console.log
- [ ] Tidak ada dd() atau dump()
- [ ] Tidak ada TODO/FIXME
- [ ] Code sudah di-format rapi

## ✅ Security
- [ ] APP_DEBUG=false (production)
- [ ] APP_KEY sudah generate
- [ ] Password database kuat
- [ ] CSRF protection aktif

## ✅ Database
- [ ] Migrations sudah test
- [ ] Seeders berjalan
- [ ] Backup database tersedia

## ✅ Testing
- [ ] Test login admin
- [ ] Test register user
- [ ] Test add to cart
- [ ] Test checkout
- [ ] Test voucher
- [ ] Test admin panel

---

# 🎯 Rekomendasi untuk Tugas

### Pilihan Terbaik:

1. **GitHub** (100% Gratis) ⭐⭐⭐⭐⭐
   - Mudah
   - Gratis
   - Bisa share link
   - Cocok untuk tugas

2. **Localhost + Video Demo** ⭐⭐⭐⭐
   - Tidak perlu hosting
   - Bisa presentasi langsung
   - Gratis

3. **Shared Hosting** ⭐⭐⭐
   - Website live
   - Bisa diakses online
   - Perlu biaya (Rp 20-30rb/bulan)

---

# 📞 Troubleshooting

## Error: "500 Internal Server Error"
```bash
# Check logs
tail -f storage/logs/laravel.log

# Fix permissions
chmod -R 755 storage bootstrap/cache
```

## Error: "Database connection failed"
```bash
# Check .env
DB_HOST=localhost
DB_DATABASE=your_database
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

## Error: "Route not found"
```bash
# Clear cache
php artisan route:clear
php artisan cache:clear
php artisan config:clear
```

## Error: "Storage link not found"
```bash
# Create storage link
php artisan storage:link
```

---

# 🎉 Selesai!

Pilih salah satu option di atas sesuai kebutuhan Anda.

**Untuk tugas, saya recommend:**
- **GitHub** (gratis, mudah, bisa share link)
- **Localhost + Video Demo** (tidak perlu hosting)

**Butuh bantuan?** Tanyakan saja! 😊

---

**Dibuat oleh**: Kiro AI Assistant  
**Tanggal**: 22 Januari 2026
