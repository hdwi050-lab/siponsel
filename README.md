# 📱 SIPonsel - Sistem Informasi Penjualan & Perbaikan Ponsel

Sistem informasi berbasis **PHP Native** untuk mengelola penjualan dan perbaikan/service ponsel. Dilengkapi dengan dashboard admin, manajemen stok, transaksi penjualan, perbaikan, pengeluaran, dan laporan.

---

## ✨ Fitur Utama

| Modul | Keterangan |
|-------|-----------|
| 📦 **Master Barang** | Kelola data barang/sparepart |
| 👥 **Master Kasir** | Kelola user/pengguna sistem |
| 🔧 **Jenis Kerusakan** | Kategori kerusakan perbaikan |
| 🛒 **Penjualan** | Transaksi penjualan barang |
| 🔩 **Perbaikan** | Transaksi service/perbaikan ponsel |
| 💸 **Pengeluaran** | Catat pengeluaran operasional |
| 📊 **Laporan** | Penjualan, Perbaikan, Stok, Keuntungan |
| 🖨️ **Cetak** | Print laporan & invoice |

---

## 🛠️ Tech Stack

- **Backend**: PHP Native (Procedural)
- **Database**: MySQL / MariaDB
- **Frontend**: SB Admin 2 (Bootstrap 4 + jQuery)
- **UI Components**: DataTables, Select2, SweetAlert2, FontAwesome

---

## 🚀 Instalasi

### 1. Database
- Buat database baru di MySQL
- Import file **`db_siponsel.sql`** ke database tersebut

### 2. Konfigurasi
- Edit file **`config/conn.php`**:
```php
$host = "localhost";
$user = "username_db";
$pass = "password_db";
$db   = "nama_database";
```

### 3. Hosting
- Upload semua file ke hosting yang support PHP + MySQL
- Akses melalui browser

---

## 📁 Struktur Folder

```
├── assets/          # CSS, JS, Images, Vendor (SB Admin 2)
├── bukti/           # Upload bukti transfer/gambar
├── config/          # Konfigurasi database & komponen page
├── process/         # Logic & proses (CRUD, cetak, auth)
├── views/           # Halaman tampilan (home, master, transaksi, laporan)
├── index.php        # Halaman utama/dashboard
├── login.php        # Halaman login
├── db_siponsel.sql  # Database schema
└── .htaccess        # Apache config
```

---

## 👤 Developed by

**Dwi Handoko**  
*Manager IT SUMBAGUT*  
J&T Express Indonesia

---

*Generated & uploaded by HERBIE AI Assistant*
