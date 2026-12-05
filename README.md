# 📱 SIPonsel - Sistem Informasi Penjualan & Perbaikan Ponsel

Sistem informasi untuk mengelola penjualan barang dan jasa reparasi ponsel. Tersedia dalam dua versi:

## 🚀 Versi Static (Demo) - Deploy ke Cloudflare Pages ✅

Versi static HTML yang langsung bisa di-deploy ke **Cloudflare Pages** tanpa perlu server backend. Cocok digunakan sebagai demo atau showcase UI preview.

### Fitur Demo:
- 📊 Dashboard dengan statistik
- 👥 Data Master (Kasir, Barang, Jenis Kerusakan)
- 💸 Transaksi (Penjualan, Reparasi, Pengeluaran)
- 📈 Laporan (Penjualan, Reparasi, Pengeluaran, Keuntungan, Stok)
- 🎨 UI SB Admin 2 + Bootstrap 4
- 📱 Responsive design

### Deploy ke Cloudflare Pages:

1. **Buka [Cloudflare Pages](https://dash.cloudflare.com/)**
2. Pilih **Create a project** → **Connect to Git**
3. Pilih repo ini (`hdwi050-lab/siponsel`)
4. Configure build settings:
   - **Framework preset**: `None`
   - **Build command**: (kosongin / leave empty)
   - **Build output directory**: `public`
5. Click **Save and Deploy**

Setelah itu, setiap push ke branch `main` otomatis trigger deploy ulang.

> ⚠️ **JANGAN** isi build command dengan `npx wrangler deploy` — itu untuk Worker, bukan Pages. Pages otomatis handle deployment-nya sendiri.

### Halaman yang Tersedia:

| Path | Halaman |
|------|---------|
| `/` | Dashboard |
| `/login.html` | Login Page |
| `/master/kasir.html` | Master Kasir |
| `/master/barang.html` | Master Barang |
| `/master/jenis-kerusakan.html` | Master Jenis Kerusakan |
| `/transaksi/penjualan.html` | Transaksi Penjualan |
| `/transaksi/perbaikan.html` | Transaksi Reparasi |
| `/transaksi/pengeluaran.html` | Transaksi Pengeluaran |
| `/laporan/penjualan.html` | Laporan Penjualan |
| `/laporan/perbaikan.html` | Laporan Reparasi |
| `/laporan/pengeluaran.html` | Laporan Pengeluaran |
| `/laporan/keuntungan.html` | Laporan Keuntungan |
| `/laporan/stok.html` | Laporan Stok |

---

## 🐘 Versi PHP + MySQL (Full Version)

Versi full dengan backend PHP native dan database MySQL. Source code ada di folder [`php-version/`](./php-version/).

### Fitur Lengkap:
- Login sistem dengan role (Admin & Kasir)
- CRUD data master
- Transaksi dengan auto-generate nomor faktur
- Cetak laporan PDF
- Session timeout 30 menit
- Enkripsi password base64

### Kebutuhan Server:
- PHP 7.4+
- MySQL 5.7+ / MariaDB 10.x
- Apache / Nginx

### Instalasi:
1. Import `php-version/db_siponsel.sql` ke database MySQL
2. Edit `php-version/config/conn.php` sesuai credential database
3. Upload semua file di folder `php-version/` ke hosting
4. Akses via browser, login dengan:
   - **Username**: `admin`
   - **Password**: (sesuai setup awal)

---

## 📁 Struktur Repo

```
siponsel/
├── public/                  # Static site (deploy ke Cloudflare Pages)
│   ├── index.html           # Landing page (Dashboard)
│   ├── login.html           # Login page
│   ├── master/              # Master data pages
│   ├── transaksi/           # Transaction pages
│   ├── laporan/             # Report pages
│   ├── assets/              # Images & assets
│   ├── _headers             # Cloudflare Pages headers
│   └── _redirects           # Cloudflare Pages redirects
├── php-version/             # Original PHP source code
│   ├── config/
│   ├── process/
│   ├── views/
│   ├── db_siponsel.sql
│   └── ...
└── README.md
```

---

**Catatan**: Versi static menggunakan data demo. Untuk production, gunakan versi PHP + database.

Dibuat dengan ❤️ untuk Terapi Ponsel
