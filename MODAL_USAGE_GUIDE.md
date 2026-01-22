# Panduan Penggunaan Modal Dialog

## Setup

Tambahkan script modal-helper.js di head section:

```html
<script src="{{ asset('js/modal-helper.js') }}"></script>
```

## Jenis Modal

### 1. Konfirmasi (Confirmation)
Untuk konfirmasi aksi seperti logout, delete, dll.

```javascript
showConfirmModal(
    'Judul Modal',
    'Pesan konfirmasi',
    'fungsiCallback()'
);
```

**Contoh Logout:**
```javascript
function confirmLogout() {
    showConfirmModal(
        'Konfirmasi Logout',
        'Apakah Anda yakin ingin keluar dari akun Anda?',
        'document.getElementById("logoutForm").submit()'
    );
}
```

**HTML:**
```html
<form id="logoutForm" action="{{ route('logout') }}" method="POST">
    @csrf
    <button type="button" onclick="confirmLogout()">
        Logout
    </button>
</form>
```

### 2. Peringatan (Warning)
Untuk peringatan sebelum aksi penting.

```javascript
showWarningModal(
    'Peringatan',
    'Tindakan ini tidak dapat dibatalkan!',
    'fungsiCallback()'
);
```

**Contoh Delete:**
```javascript
function confirmDelete(id) {
    showWarningModal(
        'Hapus Data',
        'Data yang dihapus tidak dapat dikembalikan. Lanjutkan?',
        `deleteItem(${id})`
    );
}
```

### 3. Informasi (Info)
Untuk menampilkan informasi.

```javascript
showInfoModal(
    'Informasi',
    'Stok produk akan segera diperbarui.'
);
```

### 4. Error
Untuk menampilkan pesan error.

```javascript
showErrorModal(
    'Terjadi Kesalahan',
    'Gagal memproses pesanan. Silakan coba lagi.'
);
```

**Contoh dengan Laravel:**
```blade
@if(session('error'))
<script>
    showErrorModal(
        'Terjadi Kesalahan',
        '{{ session('error') }}'
    );
</script>
@endif
```

### 5. Success
Untuk menampilkan pesan sukses.

```javascript
showSuccessModal(
    'Berhasil!',
    'Pesanan Anda telah diproses.',
    'window.location.href = "/orders"'
);
```

**Contoh dengan Laravel:**
```blade
@if(session('success'))
<script>
    showSuccessModal(
        'Berhasil!',
        '{{ session('success') }}'
    );
</script>
@endif
```

## Contoh Implementasi Lengkap

### Halaman dengan Logout
```html
<!DOCTYPE html>
<html>
<head>
    <script src="{{ asset('js/modal-helper.js') }}"></script>
</head>
<body>
    <!-- Logout Button -->
    <form id="logoutForm" action="{{ route('logout') }}" method="POST">
        @csrf
        <button type="button" onclick="confirmLogout()">
            <i class="fas fa-sign-out-alt"></i> Logout
        </button>
    </form>

    <script>
        function confirmLogout() {
            showWarningModal(
                'Konfirmasi Logout',
                'Apakah Anda yakin ingin keluar dari akun Anda?',
                'document.getElementById("logoutForm").submit()'
            );
        }
    </script>
</body>
</html>
```

### Form dengan Validasi
```html
<form id="checkoutForm" onsubmit="return validateCheckout(event)">
    <!-- Form fields -->
    <button type="submit">Checkout</button>
</form>

<script>
function validateCheckout(e) {
    e.preventDefault();
    
    const name = document.getElementById('name').value;
    const phone = document.getElementById('phone').value;
    
    if (!name || !phone) {
        showErrorModal(
            'Data Tidak Lengkap',
            'Mohon lengkapi semua field yang wajib diisi.'
        );
        return false;
    }
    
    showConfirmModal(
        'Konfirmasi Checkout',
        'Pastikan data Anda sudah benar. Lanjutkan?',
        'document.getElementById("checkoutForm").submit()'
    );
    
    return false;
}
</script>
```

### Delete dengan Konfirmasi
```html
<button onclick="confirmDelete({{ $item->id }})">
    <i class="fas fa-trash"></i> Hapus
</button>

<script>
function confirmDelete(id) {
    showWarningModal(
        'Hapus Item',
        'Item yang dihapus tidak dapat dikembalikan. Yakin ingin menghapus?',
        `deleteItem(${id})`
    );
}

function deleteItem(id) {
    // Create and submit delete form
    const form = document.createElement('form');
    form.method = 'POST';
    form.action = `/items/${id}`;
    
    const csrf = document.createElement('input');
    csrf.type = 'hidden';
    csrf.name = '_token';
    csrf.value = '{{ csrf_token() }}';
    form.appendChild(csrf);
    
    const method = document.createElement('input');
    method.type = 'hidden';
    method.name = '_method';
    method.value = 'DELETE';
    form.appendChild(method);
    
    document.body.appendChild(form);
    form.submit();
}
</script>
```

## Customisasi

Semua modal menggunakan tema warna yang konsisten:
- **Confirm**: Purple gradient
- **Warning**: Yellow/Orange gradient
- **Info**: Blue gradient
- **Error**: Red gradient
- **Success**: Green gradient

Modal akan otomatis:
- Menutup saat klik di luar modal
- Animasi smooth (scale & fade)
- Responsive untuk semua ukuran layar
- Mencegah scroll body saat modal terbuka
