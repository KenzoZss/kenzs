# 🚀 Provider Balance Tracker

Sistem full-stack tracking saldo & profit provider digital (Digiflazz, API Games, VIP Reseller, dll).

---

## 📦 Fitur Utama

| Fitur | Keterangan |
|-------|-----------|
| 🔐 Login Admin | Halaman login aman dengan JWT |
| 💰 Dashboard | Overview total saldo, profit hari ini, grafik 7 hari |
| 🏢 Management Provider | CRUD provider + setting fee deposit/withdraw |
| ↕️ Transaksi | Input isi saldo & tarik saldo dengan kalkulasi fee otomatis |
| 📊 Rekap Harian | Ringkasan per hari: deposit, withdraw, profit bersih |
| 🔍 Audit Saldo | Verifikasi saldo harian per provider, deteksi selisih |
| 📈 Profit & Modal | Tracking modal, profit akumulasi, distribusi pie chart |

---

## 🗃️ Struktur Rumus Profit

```
Profit per Transaksi = (Jumlah × Fee%) + Fee Flat

Saldo Setelah Deposit = Saldo Sebelum + Jumlah - Fee
Saldo Setelah Withdraw = Saldo Sebelum - Jumlah - Fee

Profit Bersih = Σ Fee Semua Deposit + Σ Fee Semua Withdraw

Status:
  > 0  → UNTUNG
  < 0  → RUGI
  = 0  → STAGNAN
```

---

## ⚙️ Instalasi

### 1. Persiapan Database MySQL / phpMyAdmin

1. Buka **phpMyAdmin** → `http://localhost/phpmyadmin`
2. Buat database baru: `provider_tracker`
3. Pilih database → klik tab **SQL**
4. Copy-paste isi file `backend/schema.sql` → klik **Go**

> ✅ Database, tabel, view, stored procedure & data awal otomatis terbuat.
> 
> **Default login:** username `admin` / password `Admin@123`

---

### 2. Setup Backend (Node.js + Express)

```bash
cd backend

# Copy file environment
cp .env.example .env

# Edit sesuai konfigurasi MySQL Anda
nano .env
```

Isi file `.env`:
```env
PORT=5000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=password_mysql_anda
DB_NAME=provider_tracker
JWT_SECRET=ganti_dengan_string_random_panjang
JWT_EXPIRES_IN=24h
FRONTEND_URL=http://localhost:3000
```

```bash
# Install dependencies
npm install

# Jalankan server
npm run dev
```

> Backend berjalan di: `http://localhost:5000`

---

### 3. Setup Frontend (Next.js 15)

```bash
cd frontend

# Copy file environment
cp .env.local.example .env.local

# Edit jika backend bukan di localhost:5000
nano .env.local
```

```bash
# Install dependencies
npm install

# Jalankan development server
npm run dev
```

> Frontend berjalan di: `http://localhost:3000`

---

## 🌐 Akses Aplikasi

| URL | Keterangan |
|-----|-----------|
| `http://localhost:3000` | Halaman Login Admin |
| `http://localhost:3000/dashboard` | Dashboard Utama |
| `http://localhost:3000/dashboard/providers` | Management Provider |
| `http://localhost:3000/dashboard/transactions` | Data Transaksi |
| `http://localhost:3000/dashboard/reports` | Rekap Harian |
| `http://localhost:3000/dashboard/audit` | Audit Saldo |
| `http://localhost:3000/dashboard/profit` | Profit & Modal |
| `http://localhost:5000/api/health` | Health Check API |

---

## 🔗 API Endpoints

### Auth
```
POST   /api/auth/login          → Login admin
GET    /api/auth/me             → Data admin aktif
PUT    /api/auth/change-password → Ganti password
```

### Providers
```
GET    /api/providers           → List semua provider + summary
GET    /api/providers/:id       → Detail provider
POST   /api/providers           → Tambah provider
PUT    /api/providers/:id       → Edit provider
DELETE /api/providers/:id       → Hapus provider
GET    /api/providers/:id/transactions → Transaksi per provider
```

### Transactions
```
GET    /api/transactions        → List transaksi (filter: type, provider_id, date_from, date_to)
POST   /api/transactions        → Tambah transaksi (otomatis update saldo)
PUT    /api/transactions/:id/status → Update status
DELETE /api/transactions/:id    → Hapus (hanya FAILED/CANCELLED)
GET    /api/transactions/stats/summary → Statistik ringkasan
```

### Reports
```
GET    /api/reports/daily       → Rekap harian
GET    /api/reports/audit       → Audit saldo per provider per hari
GET    /api/reports/profit-summary → Profit summary per provider
GET    /api/reports/modal       → Tracking modal provider
```

### Dashboard
```
GET    /api/dashboard/overview  → Semua data dashboard (stats + chart + ranking)
```

---

## 🗄️ Struktur Database

```
admins              → Data admin login
providers           → Provider (Digiflazz, API Games, VIP, dll)
transactions        → Semua transaksi deposit & withdraw
balance_snapshots   → Snapshot saldo harian (untuk audit)
modal_tracking      → Tracking modal per provider
daily_reports       → Cache rekap harian
sessions            → Session management
```

**Views otomatis:**
- `v_provider_profit_summary` → Profit summary per provider
- `v_daily_summary` → Rekap harian otomatis

---

## 🏢 Konfigurasi Provider Default

| Provider | Tipe | Fee Deposit | Fee Withdraw |
|----------|------|-------------|--------------|
| Digiflazz | PPOB | 0% + 0 | 0% + 0 |
| API Games | GAMES | 0% + 0 | 0.5% + 0 |
| VIP Reseller | VOUCHER | 0% + 0 | 0% + Rp 2.500 |

> Fee dapat diubah di halaman Management Provider.

---

## 📱 Responsive Design

Aplikasi responsif di semua ukuran layar:
- 📱 Mobile (< 768px)
- 📟 Tablet (768px - 1024px)  
- 🖥️ Desktop (> 1024px)

---

## 🛠️ Tech Stack

**Backend:**
- Node.js + Express.js
- MySQL 8.x / MariaDB
- JWT Authentication
- bcryptjs (password hashing)

**Frontend:**
- Next.js 15 (App Router)
- TypeScript
- Tailwind CSS
- TanStack Query (data fetching)
- Recharts (grafik)
- React Hot Toast (notifikasi)
- Google Fonts: Syne + DM Sans + JetBrains Mono

---

## 🔒 Keamanan

- Password di-hash dengan bcryptjs (12 rounds)
- JWT token expire 24 jam
- Semua endpoint dilindungi middleware auth
- Auto redirect ke login jika token expired
- CORS dikonfigurasi hanya untuk frontend URL

---

## 📝 Cara Penggunaan

### Tambah Provider Baru
1. Buka **Provider** di sidebar
2. Klik **Tambah Provider**
3. Isi nama, tipe (PPOB/GAMES/VOUCHER/dll)
4. Set fee deposit & withdraw (% dan/atau flat)
5. Simpan

### Input Transaksi
1. Buka **Transaksi** → klik **Tambah Transaksi**
2. Pilih provider
3. Pilih tipe: **↑ Isi Saldo** atau **↓ Tarik Saldo**
4. Masukkan jumlah — fee otomatis terisi dari setting provider
5. **Kalkulasi otomatis** tampil sebelum simpan
6. Saldo provider otomatis terupdate

### Cek Profit
1. Buka **Profit & Modal** untuk melihat:
   - Profit per provider
   - Distribusi profit (pie chart)
   - Tracking modal & akumulasi
   - Rumus lengkap kalkulasi

### Audit Saldo
1. Buka **Audit Saldo**
2. Pilih periode & provider
3. Cek selisih saldo harian — merah = ada pengurangan tidak wajar
