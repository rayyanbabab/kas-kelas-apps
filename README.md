# 💰 Class Fund (Kas Kelas) — Aplikasi Manajemen Keuangan Kas Digital

Aplikasi pembayaran dan pengelolaan uang kas digital yang transparan untuk kebutuhan kelas maupun organisasi. Dirancang dengan kontrol peran (*role-based access*) antara **Admin**, **Bendahara**, dan **Anggota**.

---

## 🚀 Fitur Utama

- **Dashboard Multi-Peran**: Tampilan khusus untuk **Admin** (`AdminDashboard`), **Bendahara** (`TreasurerDashboard`), dan **Anggota** (`MemberDashboard`).
- **Pembayaran & Verifikasi Kas**: Pengajuan pembayaran iuran mingguan/bulanan lengkap dengan unggah bukti bayar, ID transaksi, dan modal verifikasi bendahara.
- **Kartu QR Anggota (`MemberQrModal`)**: Identitas QR unik untuk tiap anggota kelas/organisasi.
- **Manajemen Pengeluaran (`ExpensesManager`)**: Pencatatan pemasukan dan pengeluaran kas beserta kategori, deskripsi, dan bukti struk.
- **Laporan Keuangan & Grafik (`FinancialReportView`)**: Rekapitulasi arus kas visual dengan **Recharts** serta riwayat pembayaran terperinci.
- **Manajemen Pengguna & Notifikasi**: Pengaturan izin peran, edit profil, serta notifikasi status pembayaran real-time.

---

## 🛠️ Tech Stack

- **Frontend**: React, TypeScript, Vite, Tailwind CSS, Lucide React, Recharts
- **Backend**: Express.js (`server/`)
- **Database**: Neon Serverless PostgreSQL (`@neondatabase/serverless`)

---

## ⚙️ Instalasi & Menjalankan Secara Lokal

1. **Clone repository**
   ```bash
   git clone https://github.com/rayyanbabab/kas-kelas-apps.git
   cd kas-kelas-apps
   ```

2. **Install dependensi**
   ```bash
   npm install
   ```

3. **Konfigurasi environment**
   ```bash
   cp .env.example .env
   ```
   Isi `DATABASE_URL` dengan connection string Neon PostgreSQL Anda.

4. **Inisialisasi database**
   ```bash
   npm run db:init
   ```

5. **Jalankan aplikasi**
   ```bash
   npm run dev
   # Pada terminal terpisah untuk server API (jika diperlukan):
   npm run server
   ```
