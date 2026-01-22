# ✅ Quick Deploy Checklist

Checklist cepat untuk publish project.

---

## 🎯 UNTUK TUGAS (RECOMMENDED)

### Option A: GitHub (5 Menit) ⭐ TERMUDAH

```bash
# 1. Buat repo di GitHub.com
# 2. Jalankan command ini:

git init
git add .
git commit -m "Initial commit - Toko Sembako Online"
git remote add origin https://github.com/USERNAME/toko-sembako-online.git
git branch -M main
git push -u origin main
```

**✅ SELESAI!** Share link GitHub ke dosen.

---

### Option B: ZIP File (3 Menit)

```bash
# 1. Hapus folder besar:
# - node_modules
# - vendor
# - storage/logs/*.log

# 2. Zip seluruh folder project

# 3. Upload ke Google Drive / OneDrive

# 4. Share link download
```

**✅ SELESAI!** Share link download ke dosen.

---

### Option C: Video Demo (10 Menit)

```bash
# 1. Jalankan server
php artisan serve --port=7777

# 2. Record screen (Win + G)
# - Login admin
# - Browse produk
# - Add to cart
# - Checkout dengan voucher
# - Admin panel

# 3. Upload ke YouTube (Unlisted)

# 4. Share link video
```

**✅ SELESAI!** Share link video ke dosen.

---

## 📋 Pre-Deploy Checklist

### ✅ Wajib Dicek:
- [ ] README.md sudah lengkap
- [ ] Tidak ada console.log di code
- [ ] Tidak ada dd() atau dump()
- [ ] Database migrations berjalan
- [ ] Seeders berjalan (vouchers, admin)
- [ ] Test login admin: alanaja123@gmail.com / alanaja123
- [ ] Test fitur utama (cart, checkout, voucher)

### ✅ File yang Harus Ada:
- [ ] README.md
- [ ] .env.example
- [ ] .gitignore
- [ ] DEPLOYMENT_GUIDE.md
- [ ] PROJECT_FEATURES.md
- [ ] SYSTEM_CHECK_REPORT.md

---

## 🚀 Command Cepat

### Bersihkan Cache:
```bash
php artisan optimize:clear
```

### Test Server:
```bash
php artisan serve --port=7777
```

### Generate Key Baru:
```bash
php artisan key:generate
```

### Reset Database:
```bash
php artisan migrate:fresh --seed
```

---

## 📞 Akun Default

### Admin:
- Email: `alanaja123@gmail.com`
- Password: `alanaja123`

### Voucher Test:
- `DISKON10` - 10% (min Rp 50K)
- `GRATIS5K` - Rp 5.000 (min Rp 25K)

---

## 🎯 Rekomendasi

**Untuk Tugas Kuliah:**
1. **GitHub** ⭐⭐⭐⭐⭐ (Gratis, Mudah, Professional)
2. **Video Demo** ⭐⭐⭐⭐ (Gratis, Impressive)
3. **ZIP File** ⭐⭐⭐ (Gratis, Simple)

**Pilih salah satu, atau kombinasi (GitHub + Video)!**

---

**Butuh bantuan? Tanya saja!** 😊
