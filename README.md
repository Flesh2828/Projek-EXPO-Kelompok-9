# KopiKita — Coffee Shop Multi-Outlet POS & Management System

> **Acuan Dokumen:** Product Requirements Document (PRD) KopiKita — PMBOK 8 & PABW
> **Bagian 7.1 Tech Stack:** PHP Native 8.x & MySQL Database (via PDO) pada lingkungan Apache XAMPP
> **Tim:** Kelompok 9 (Three Musketeers) — Informatika FTI UII
> **Anggota Tim:** Hafidz Taufiqurrahman (PM), Hanif Hanan (Dev 1), Dzaky (Dev 2), Rafie (QA), Imad (Analyst)

---

## 🌟 Ringkasan Implementasi Prototipe MVP

Prototipe ini mengimplementasikan seluruh cakupan fungsional **Must Have (F01–F06)** sesuai spesifikasi PRD KopiKita:

1. **F01 — Autentikasi & Role-Based Access Control (RBAC):**
   - Mendukung 6 peran pengguna: *Owner, Manajer Outlet, Kasir, Barista, Staf Gudang, Akuntan/Auditor*.
   - Filter akses berbasis `outlet_id` penugasan dan pembatasan wewenang (misal: Kasir fokus POS, Gudang fokus mutasi inventori, Barista melihat resep/antrean, Auditor *read-only*).
   - Fitur 1-click simulasi pergantian peran secara instan untuk pengujian RBAC pada antarmuka.

2. **F02 — POS Kasir Multi-Outlet:**
   - Katalog menu dengan pencarian & filter kategori terintegrasi data riil MySQL.
   - Keranjang transaksi real-time dengan kalkulasi estimasi margin laba & HPP langsung.
   - Metode pembayaran: **Tunai (Cash)** dengan kalkulator uang kembali & **QRIS Sandbox**.
   - Simulasi cetak struk nota belanja format thermal **ESC/POS** (dengan fitur `window.print()` / cetak langsung).
   - Target performa respon simpan transaksi POS tercapai **11–29 ms** (jauh melampaui SLA PRD ≤ 1,5 detik).

3. **F03 — Resep & Bill of Materials (BOM) & HPP Dinamis:**
   - Pemetaan takaran bahan baku per porsi (gramasi, ml, pcs) pada tabel `recipes_bom`.
   - Perhitungan HPP otomatis secara dinamis ketika harga beli supplier diperbarui saat restok.

4. **F04 — Inventori & Auto-Deduction:**
   - Pemotongan stok bahan baku otomatis secara atomik berdasarkan takaran BOM saat pesanan diselesaikan di POS.
   - Fitur pencatatan barang masuk (Restock) dengan opsi memperbarui harga beli supplier dan pencatatan riwayat di `inventory_mutations`.

5. **F05 — Critical Stock Alert:**
   - Deteksi otomatis ketika stok bahan baku di cabang berada di bawah ambang batas minimum (`current_stock <= min_stock_alert`).
   - Badge notifikasi merah real-time dan tabel alert penanganan restok.

6. **F06 — Dashboard Laba-Rugi & Konsolidasi Multi-Outlet:**
   - Ringkasan Omzet Harian, Total HPP, Laba Kotor (*Gross Profit*), dan Persentase Margin.
   - Tabel performa penjualan antar-cabang (Konsolidasi Owner View).
   - Daftar 10 transaksi terakhir dan menu terlaris.

---

## 🚀 Cara Menjalankan Aplikasi di XAMPP

Aplikasi berjalan pada **PHP Native 8.x** dan **MySQL / MariaDB** menggunakan web server Apache bawaan XAMPP.

### 1. Letakkan Folder Proyek di XAMPP htdocs

Pastikan folder proyek berada pada:

```
C:\xampp\htdocs\Projek-EXPO-Kelompok-9
```

*(atau `D:\XAMPP\htdocs\Projek-EXPO-Kelompok-9` sesuai letak instalasi XAMPP Anda)*

> ⚠️ **Nama folder harus persis `Projek-EXPO-Kelompok-9`.** File `.htaccess` memakai `RewriteBase /Projek-EXPO-Kelompok-9/`, sehingga URL API seperti `/api/products` tidak akan terbaca bila folder diganti namanya.

### 2. Jalankan Apache & MySQL

Buka **XAMPP Control Panel**, lalu klik tombol **Start** pada:

- **Apache**
- **MySQL**

### 3. Impor Basis Data MySQL

Impor skrip `database/schema_mysql.sql` melalui **phpMyAdmin** atau terminal:

- Buka browser ke `http://localhost/phpmyadmin`.
- Klik menu **Import**, pilih file `database/schema_mysql.sql`, lalu klik **Import**.
- Atau jalankan lewat command line:

  ```bash
  mysql -u root -e "source C:/xampp/htdocs/Projek-EXPO-Kelompok-9/database/schema_mysql.sql"
  ```

Skrip ini membuat database `kopikita` beserta 10 tabel (`outlets`, `users`, `categories`, `menus`, `ingredients`, `recipes_bom`, `outlet_stocks`, `inventory_mutations`, `transactions`, `transaction_items`) dan data awal (3 outlet, 6 pengguna, 4 kategori, 8 bahan baku, 6 menu beserta resep BOM, dan contoh transaksi).

> ⚠️ Skrip diawali `DROP TABLE IF EXISTS`. **Mengimpor ulang akan menghapus semua data lama** dan mengembalikannya ke data awal.

### 4. Salin `.env.example` menjadi `.env`

Koneksi database dibaca dari file `.env`. Di folder proyek, salin `.env.example` menjadi `.env`:

```bash
# Windows (Command Prompt)
copy .env.example .env

# Windows (PowerShell), macOS, Linux
cp .env.example .env
```

Isi bawaan sudah cocok dengan XAMPP standar, jadi biasanya tidak perlu diubah:

```ini
DB_HOST=localhost
DB_NAME=kopikita
DB_USER=root
DB_PASS=
```

Ubah nilainya hanya jika MySQL Anda memakai user, password, atau host yang berbeda. File `.env` sudah masuk `.gitignore` sehingga tidak ikut ter-commit. Jika `.env` tidak ada, aplikasi memakai nilai bawaan di atas.

### 5. Membuka Aplikasi di Browser

Buka browser dan akses alamat:

```
http://localhost/Projek-EXPO-Kelompok-9/
```

Halaman modular yang dapat langsung diakses:

| Halaman | URL |
|---|---|
| Portal Login & RBAC Matrix (F01) | `http://localhost/Projek-EXPO-Kelompok-9/index.php` |
| Antarmuka Kasir POS (F02) | `http://localhost/Projek-EXPO-Kelompok-9/pos.php` |
| Dashboard Laba-Rugi Multi-Outlet (F06) | `http://localhost/Projek-EXPO-Kelompok-9/dashboard.php` |
| Resep & HPP Dinamis BOM (F03) | `http://localhost/Projek-EXPO-Kelompok-9/recipes.php` |
| Inventori & Peringatan Stok Kritis (F04/F05) | `http://localhost/Projek-EXPO-Kelompok-9/inventory.php` |
| Portal Login Member | `http://localhost/Projek-EXPO-Kelompok-9/member/login.php` |

> Halaman Member (`member/`) adalah prototipe antarmuka dengan data dummy yang disimpan di `localStorage` browser, tidak terhubung ke MySQL.

### Pemecahan Masalah Singkat

| Gejala | Penyebab & solusi |
|---|---|
| `Koneksi database MySQL gagal` | MySQL belum di-*Start*, `schema_mysql.sql` belum diimpor, atau isi `.env` tidak sesuai. |
| `Unknown database 'kopikita'` | Database belum dibuat. Ulangi langkah 3. |
| `404` pada `/api/...` | Folder tidak bernama `Projek-EXPO-Kelompok-9`, atau `mod_rewrite` Apache belum aktif. |
| Data kacau setelah uji coba | Impor ulang `schema_mysql.sql` untuk mengembalikan data awal. |

---

## 🗄️ Struktur Proyek (PHP Native & MySQL)

```
Projek-EXPO-Kelompok-9/
├── config/
│   └── db.php                 # Koneksi MySQL via PDO; membaca kredensial dari .env
├── database/
│   └── schema_mysql.sql       # Skema DDL MySQL & data awal (outlets, users, menus, BOM, dll.)
├── includes/
│   ├── auth.php               # Logika autentikasi session & helper RBAC (F01)
│   ├── navbar.php             # Komponen navigasi atas & switcher role dinamis
│   └── member_layout.php      # Layout bersama halaman member
├── api/
│   ├── auth.php               # Login, switch role, logout
│   ├── pos.php                # Checkout transaksi, potong stok BOM & hitung SLA
│   ├── products.php           # CRUD menu, resep BOM & kalkulasi HPP dinamis
│   ├── recipes.php            # Komposisi resep BOM per menu
│   ├── inventory.php          # Stok, CRUD bahan baku, restok & alert stok kritis
│   ├── dashboard.php          # Analitik omzet, laba kotor & performa outlet
│   ├── categories.php         # Daftar kategori menu
│   └── outlets.php            # Daftar cabang outlet aktif
├── actions/
│   ├── checkout.php           # Action handler checkout POS
│   └── restock.php            # Action handler restok inventori
├── member/                    # Portal member (login, register, dashboard, history, profile, vouchers)
├── public/
│   ├── index.html             # Antarmuka SPA terintegrasi
│   ├── app.js                 # Handler frontend yang terhubung ke REST API PHP
│   ├── style.css              # Alias yang meng-import css/style.css
│   ├── css/                   # Stylesheet utama & halaman member
│   └── js/                    # Skrip halaman member
├── docs(buat pabw beda sama yg buat expo)/   # Dokumen tugas PABW (lihat catatan di bawah)
├── pustakauii/                # Berkas SQL basis data PustakaUII, terpisah dari KopiKita
├── index.php                  # Halaman utama login RBAC & portal proyek (F01)
├── pos.php                    # Antarmuka kasir POS (F02)
├── dashboard.php              # Dashboard laba-rugi & konsolidasi multi-cabang (F06)
├── recipes.php                # Panduan resep & BOM HPP dinamis (F03)
├── inventory.php              # Manajemen stok & alert kritis (F04, F05)
├── DESIGN.md                  # Spesifikasi desain UI (hasil ekstraksi dari Figma)
├── .env.example               # Contoh konfigurasi database (salin menjadi .env)
├── .htaccess                  # Routing URL API untuk Apache XAMPP
└── README.md                  # Dokumentasi teknis proyek
```

### Catatan: folder `docs(buat pabw beda sama yg buat expo)/` berbeda dengan `database/`

Folder `docs(...)` berisi dokumen untuk tugas mata kuliah **PABW** (ERD, skema relasional 18 tabel berbahasa Indonesia, dan SQL pendukungnya). Skema tersebut **bukan** skema yang dipakai aplikasi EXPO ini.

| | `database/schema_mysql.sql` | `docs(...)/erd/*.sql` |
|---|---|---|
| Untuk | Aplikasi KopiKita (EXPO) | Tugas PABW |
| Jumlah tabel | 10 (nama Inggris, mis. `menus`, `ingredients`) | 18 (nama Indonesia, mis. `produk`, `bahan_baku`) |
| Diimpor untuk menjalankan aplikasi? | **Ya** | **Tidak** |

Untuk menjalankan aplikasi, cukup impor `database/schema_mysql.sql`.

---

## 👥 Simulasi Akun Pengguna (RBAC F01)

Sistem menyediakan 6 akun pengguna bawaan yang dapat langsung diuji:

| Peran | Username | Akses |
|---|---|---|
| Owner (Hafidz) | `owner` | Akses penuh konsolidasi seluruh cabang |
| Manajer (Hanif) | `manager1` | Kelola cabang Kaliurang, stok & BOM |
| Kasir (Dzaky) | `kasir1` | POS transaksi cabang Kaliurang |
| Barista (Rafie) | `barista1` | Antrean & panduan takaran resep |
| Gudang (Imad) | `gudang1` | Mutasi stok & restok supplier |
| Auditor (Siti) | `auditor` | Laporan laba-rugi *read-only* |

*Password default untuk semua akun:* `password123`

---

## 📡 Dokumentasi REST API (JSON)

Seluruh endpoint mengembalikan **JSON** (`Content-Type: application/json; charset=utf-8`). Body `POST` dikirim sebagai JSON (`Content-Type: application/json`); form-encoded juga diterima.

Basis URL: `http://localhost/Projek-EXPO-Kelompok-9`

### Format Error

Kegagalan dikembalikan dengan status HTTP 4xx/5xx dan satu field `error`:

```json
{ "error": "Nama menu wajib diisi." }
```

| Status | Arti |
|---|---|
| `400` | Input tidak valid atau melanggar aturan (data wajib kosong, kode/SKU duplikat, bahan masih dipakai resep) |
| `404` | Data tidak ditemukan |
| `500` | Kesalahan server/database |

Contoh `curl` di bawah memakai sintaks Linux/macOS/Git Bash. Pada Command Prompt Windows, pakai tanda kutip ganda di luar dan escape tanda kutip di dalam JSON, atau gunakan Postman.

### Routing

`.htaccess` menyediakan alamat ringkas yang diteruskan ke file PHP. Alamat langsung ke file `.php` juga berfungsi.

| Alamat ringkas | Diteruskan ke |
|---|---|
| `/api/products` | `api/products.php` |
| `/api/products/{id}/recipe` | `api/recipes.php?id={id}` |
| `/api/inventory` | `api/inventory.php` |
| `/api/inventory/restock` | `api/inventory.php` (POST restok) |
| `/api/inventory/critical-alerts` | `api/inventory.php?action=critical-alerts` |
| `/api/pos/checkout` | `api/pos.php` |
| `/api/dashboard/stats` | `api/dashboard.php` |
| `/api/auth/login` | `api/auth.php?action=login` |
| `/api/outlets` | `api/outlets.php` |

Endpoint `create`, `update`, dan `delete` dipanggil dengan query `?action=...`, misalnya `/api/products?action=create`.

---

### `api/products.php` — Menu, Resep BOM & HPP Dinamis (F02, F03)

| Method | Alamat | Fungsi |
|---|---|---|
| `GET` | `/api/products` | Daftar menu aktif beserta HPP dinamis & margin |
| `GET` | `/api/products?id={id}` | Detail satu menu + komposisi resep BOM |
| `POST` | `/api/products?action=create` | Tambah menu baru beserta resepnya |
| `POST` | `/api/products?action=update` | Ubah menu dan ganti seluruh resepnya |
| `POST` | `/api/products?action=delete` | Hapus menu (diarsipkan bila sudah pernah terjual) |

**HPP** dihitung dari jumlah `dosage × cost_per_unit` seluruh bahan pada resep, sehingga ikut berubah saat harga beli bahan diperbarui.

#### `GET /api/products`

```bash
curl http://localhost/Projek-EXPO-Kelompok-9/api/products
```

Respons `200` (array; contoh satu elemen dari data awal):

```json
[
  {
    "id": 1,
    "category_id": 1,
    "code": "PRD-01",
    "name": "Kopi Susu Gula Aren (Es)",
    "description": "Signature espresso dengan susu segar dan aren murni khas KopiKita",
    "price": "20000.00",
    "image_url": "kopsus-aren.jpg",
    "is_active": 1,
    "created_at": "2026-12-16 12:45:46",
    "category_name": "Coffee Espresso Based",
    "dynamic_hpp": 8410,
    "gross_margin": 11590,
    "margin_pct": 58
  }
]
```

| Field | Keterangan |
|---|---|
| `dynamic_hpp` | HPP per porsi hasil perhitungan BOM saat ini |
| `gross_margin` | `price − dynamic_hpp` |
| `margin_pct` | `gross_margin / price × 100`, dibulatkan 1 desimal |

#### `GET /api/products?id=1`

```bash
curl "http://localhost/Projek-EXPO-Kelompok-9/api/products?id=1"
```

Respons `200`:

```json
{
  "product": {
    "id": 1,
    "category_id": 1,
    "code": "PRD-01",
    "name": "Kopi Susu Gula Aren (Es)",
    "description": "Signature espresso dengan susu segar dan aren murni khas KopiKita",
    "price": "20000.00",
    "image_url": "kopsus-aren.jpg",
    "is_active": 1,
    "created_at": "2026-12-16 12:45:46",
    "category_name": "Coffee Espresso Based"
  },
  "recipes": [
    {
      "id": 1,
      "dosage": "18.0000",
      "ingredient_id": 1,
      "ingredient_sku": "ING-01",
      "ingredient_name": "Biji Kopi House Blend (Arabica-Robusta)",
      "unit": "gram",
      "cost_per_unit": "220.0000",
      "subtotal_cost": "3960.00000000"
    },
    {
      "id": 2,
      "dosage": "120.0000",
      "ingredient_id": 3,
      "ingredient_sku": "ING-03",
      "ingredient_name": "Susu Segar UHT Fresh Milk",
      "unit": "ml",
      "cost_per_unit": "20.0000",
      "subtotal_cost": "2400.00000000"
    }
  ],
  "total_hpp": 8410
}
```

*(Contoh dipersingkat: aslinya `recipes` memuat 4 bahan, yaitu juga sirup gula aren dan cup.)*

Menu tidak ditemukan → `404`:

```json
{ "error": "Produk tidak ditemukan" }
```

#### `POST /api/products?action=create`

| Field | Wajib | Keterangan |
|---|---|---|
| `name` | ✅ | Nama menu |
| `price` | – | Harga jual, tidak boleh negatif (default `0`) |
| `category_id` | – | ID kategori (default `1`) |
| `description` | – | Deskripsi menu |
| `code` | – | Kode menu, harus unik. Jika kosong dibuat otomatis (`PRD-07`, dst.) |
| `recipes` | – | Array `{ "ingredient_id": int, "dosage": number }`. Item dengan nilai ≤ 0 diabaikan |

```bash
curl -X POST "http://localhost/Projek-EXPO-Kelompok-9/api/products?action=create" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Es Teh Tarik",
    "category_id": 3,
    "price": 15000,
    "description": "Teh susu dingin",
    "recipes": [
      { "ingredient_id": 3, "dosage": 100 },
      { "ingredient_id": 7, "dosage": 1 }
    ]
  }'
```

Respons `200`:

```json
{
  "message": "Menu baru dan resep BOM berhasil ditambahkan!",
  "menu_id": 7,
  "code": "PRD-07",
  "name": "Es Teh Tarik",
  "hpp": 2850
}
```

Nama kosong → `400`:

```json
{ "error": "Nama menu wajib diisi." }
```

#### `POST /api/products?action=update`

Field sama seperti `create`, ditambah `id` (wajib). **Resep lama dihapus dan diganti** dengan isi `recipes` yang dikirim, jadi kirim daftar resep selengkapnya.

```json
{
  "id": 7,
  "name": "Es Teh Tarik Jumbo",
  "price": 18000,
  "recipes": [{ "ingredient_id": 3, "dosage": 150 }]
}
```

Respons `200`:

```json
{ "message": "Menu dan resep BOM berhasil diperbarui!", "menu_id": 7, "hpp": 3000 }
```

#### `POST /api/products?action=delete`

```json
{ "id": 7 }
```

- Menu **belum pernah terjual**: dihapus permanen beserta resepnya.
- Menu **sudah punya riwayat transaksi**: hanya dinonaktifkan (`is_active = 0`) agar data historis aman.

```json
{ "message": "Menu dan resep BOM berhasil dihapus permanen." }
```

---

### `api/inventory.php` — Stok, Restok & Alert Kritis (F04, F05)

| Method | Alamat | Fungsi |
|---|---|---|
| `GET` | `/api/inventory` | Stok semua bahan di setiap outlet aktif |
| `GET` | `/api/inventory?outlet_id={id}` | Stok untuk satu outlet |
| `GET` | `/api/inventory/critical-alerts` | Hanya bahan dengan stok kritis (F05) |
| `POST` | `/api/inventory/restock` | Catat barang masuk (restok) |
| `POST` | `/api/inventory?action=create` | Tambah bahan baku baru |
| `POST` | `/api/inventory?action=update` | Ubah data bahan / koreksi stok opname |
| `POST` | `/api/inventory?action=delete` | Hapus bahan baku |

Parameter opsional `outlet_id` berlaku untuk kedua `GET`.

#### `GET /api/inventory?outlet_id=1`

```bash
curl "http://localhost/Projek-EXPO-Kelompok-9/api/inventory?outlet_id=1"
```

Respons `200` (array; contoh dua elemen pertama, diurutkan dari yang kritis lebih dulu):

```json
[
  {
    "ingredient_id": 1,
    "sku": "ING-01",
    "ingredient_name": "Biji Kopi House Blend (Arabica-Robusta)",
    "unit": "gram",
    "cost_per_unit": "220.0000",
    "min_stock_alert": "500.00",
    "outlet_id": 1,
    "outlet_name": "KopiKita Kaliurang (Pusat)",
    "current_stock": "3000.00",
    "is_critical": 0
  },
  {
    "ingredient_id": 2,
    "sku": "ING-02",
    "ingredient_name": "Biji Kopi Single Origin Gayo",
    "unit": "gram",
    "cost_per_unit": "350.0000",
    "min_stock_alert": "300.00",
    "outlet_id": 1,
    "outlet_name": "KopiKita Kaliurang (Pusat)",
    "current_stock": "1500.00",
    "is_critical": 0
  }
]
```

`is_critical` bernilai `1` bila `current_stock <= min_stock_alert`.

#### `GET /api/inventory/critical-alerts`

Mengembalikan array kosong `[]` bila tidak ada stok kritis. Contoh saat stok croissant di outlet 1 turun ke 5 (batas minimum 10):

```json
[
  {
    "ingredient_id": 8,
    "sku": "ING-08",
    "ingredient_name": "Croissant Butter Mentega",
    "unit": "pcs",
    "cost_per_unit": "9000.0000",
    "min_stock_alert": "10.00",
    "outlet_id": 1,
    "outlet_name": "KopiKita Kaliurang (Pusat)",
    "current_stock": "5.00"
  }
]
```

#### `POST /api/inventory/restock`

| Field | Wajib | Keterangan |
|---|---|---|
| `outlet_id` | ✅ | Outlet yang menerima barang |
| `ingredient_id` | ✅ | ID bahan baku |
| `quantity` | ✅ | Jumlah masuk, harus > 0 |
| `new_cost_per_unit` | – | Harga beli baru. Jika diisi, HPP menu yang memakai bahan ini ikut berubah |
| `notes` | – | Catatan (default `Restok barang masuk`) |
| `user_id` | – | ID pencatat (default `1`) |

```bash
curl -X POST http://localhost/Projek-EXPO-Kelompok-9/api/inventory/restock \
  -H "Content-Type: application/json" \
  -d '{
    "outlet_id": 1,
    "ingredient_id": 1,
    "quantity": 500,
    "new_cost_per_unit": 230,
    "notes": "Restok dari supplier",
    "user_id": 5
  }'
```

Respons `200`:

```json
{
  "message": "Stok bahan baku berhasil ditambahkan dan HPP otomatis terkalkulasi ulang!",
  "reference_id": "RESTOCK-20261216-1797425159"
}
```

Stok bertambah 500 gram di outlet 1, dan HPP menu *Kopi Susu Gula Aren (Es)* naik dari 8.410 menjadi 8.590 karena harga biji kopi berubah dari 220 ke 230 per gram. Riwayat tercatat di `inventory_mutations` dengan tipe `IN`.

`quantity` ≤ 0 atau data tidak lengkap → `400`:

```json
{ "error": "Data restok belum lengkap atau kuantitas tidak valid." }
```

#### `POST /api/inventory?action=create`

| Field | Wajib | Keterangan |
|---|---|---|
| `name` | ✅ | Nama bahan baku |
| `unit` | ✅ | Satuan (`gram`, `ml`, `pcs`, dst.) |
| `sku` | – | Harus unik |
| `cost_per_unit` | – | Harga beli per satuan |
| `min_stock_alert` | – | Ambang stok kritis (default `100`) |
| `initial_stock` | – | Stok awal |
| `outlet_id` | – | Outlet tujuan stok awal |
| `user_id` | – | ID pencatat |

```json
{
  "name": "Teh Hitam Celup",
  "sku": "ING-09",
  "unit": "pcs",
  "cost_per_unit": 500,
  "min_stock_alert": 20,
  "initial_stock": 100,
  "outlet_id": 1,
  "user_id": 5
}
```

Respons `200`:

```json
{
  "message": "Bahan baku baru berhasil ditambahkan ke inventori seluruh cabang!",
  "ingredient_id": 9,
  "sku": "ING-09",
  "name": "Teh Hitam Celup"
}
```

#### `POST /api/inventory?action=update`

Dipakai untuk mengubah data bahan sekaligus mengoreksi stok (stok opname). `id` dan `name` wajib. **Sertakan juga `unit` yang sudah ada**, karena bila dikosongkan satuan bahan ikut terhapus.

```json
{
  "id": 8,
  "name": "Croissant Butter Mentega",
  "unit": "pcs",
  "outlet_id": 1,
  "current_stock": 5,
  "adjustment_notes": "Stok opname",
  "user_id": 5
}
```

Respons `200`:

```json
{ "message": "Data bahan baku & stok berhasil diperbarui!" }
```

#### `POST /api/inventory?action=delete`

```json
{ "id": 9 }
```

Bahan yang masih dipakai pada resep menu **tidak dapat dihapus** dan mengembalikan `400`:

```json
{
  "error": "Bahan baku tidak dapat dihapus karena masih digunakan dalam resep menu: Kopi Susu Gula Aren (Es), Caffe Latte (Hot), Caramel Macchiato (Es) dan lainnya. Hapus/edit resep menu terkait terlebih dahulu."
}
```

---

### Endpoint Lain (ringkas)

| Endpoint | Fungsi |
|---|---|
| `POST /api/auth/login` | Login dengan `{ "username": "...", "password": "..." }`. Mengembalikan `{ "message", "user" }`; salah kredensial → `401` |
| `GET /api/auth.php?action=switch&role={role}` | Simulasi pergantian peran (F01) |
| `GET /api/categories.php` | Daftar kategori menu |
| `GET /api/outlets` | Daftar cabang outlet aktif |
| `POST /api/pos/checkout` | Checkout transaksi POS & potong stok BOM (F02, F04) |
| `GET /api/dashboard/stats` | Statistik omzet, HPP, laba kotor & performa outlet (F06) |
| `GET /api/products/{id}/recipe` | Komposisi resep BOM satu menu |
