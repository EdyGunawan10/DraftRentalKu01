# 🚗 RentalKu System
### *Full-Stack Enterprise Vehicle Rental Platform*

<img src="https://img.shields.io/badge/React-18+-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React">
<img src="https://img.shields.io/badge/Vite-5+-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
<img src="https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js">
<img src="https://img.shields.io/badge/Express.js-Backend-black?style=for-the-badge&logo=express" alt="Express">
<img src="https://img.shields.io/badge/Prisma-ORM-2D3748?style=for-the-badge&logo=prisma" alt="Prisma">
<img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql" alt="PostgreSQL">
<img src="https://img.shields.io/badge/Docker-Container-2496ED?style=for-the-badge&logo=docker" alt="Docker">

---

Aplikasi manajemen penyewaan kendaraan berbasis web dengan arsitektur modern yang mengintegrasikan teknologi Frontend, Backend API, ORM, dan Database Relasional secara modular, aman, dan scalable.

</div>

---

## 📌 Tentang Project

**RentalKu System** merupakan platform *Full-Stack Enterprise Vehicle Rental* yang dirancang untuk mendigitalisasi seluruh ekosistem bisnis penyewaan kendaraan. 

Sistem ini menerapkan **Client-Server Architecture**, di mana aplikasi frontend dan backend dipisahkan sepenuhnya guna memberikan fleksibilitas pengembangan, isolasi keamanan yang lebih ketat, serta kemudahan dalam proses pemeliharaan jangka panjang.

### Kebutuhan Bisnis yang Didukung:
*   Pengelolaan armada kendaraan secara dinamis.
*   Manajemen data pelanggan dan hak akses terpusat.
*   Sistem pemesanan (*booking*) kendaraan yang instan dan transparan.
*   Pencatatan riwayat transaksi finansial secara kronologis.
*   Dashboard analytics komprehensif untuk administrator.

---

## 🏗️ Arsitektur Sistem

RentalKu mengadopsi pola arsitektur berlapis untuk memastikan kelancaran arus data (*data flow*) yang aman:

```text
       [ USER ]
          │
          ▼
   ┌──────────────┐
   │ React + Vite │  --> Presentation Layer (Client Side)
   └──────┬───────┘
          │ (Axios HTTP Requests)
          ▼
   ┌──────────────┐
   │  Express.js  │  --> Application Layer (REST API Server)
   └──────┬───────┘
          │ (Type-safe Queries)
          ▼
   ┌──────────────┐
   │  Prisma ORM  │  --> Data Access Layer
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐
   │  PostgreSQL  │  --> Persistence Layer (Database Server)
   └──────────────┘

```

---

## 🛠️ Teknologi yang Digunakan

### 🖥️ Frontend (Client-Side)

* **React JS:** Pustaka UI berbasis komponen untuk membangun antarmuka deklaratif, efisien, dan mendukung arsitektur *Single Page Application* (SPA).
* **Vite:** *Build tool* modern generasi baru dengan fitur *Hot Module Replacement* (HMR) untuk kecepatan pengembangan yang maksimal.
* **React Router:** Penanganan rute halaman sisi klien (*client-side routing*) untuk transisi antarmuka tanpa *reload* penuh.
* **Axios:** Klien HTTP berbasis *promise* yang digunakan untuk menjembatani komunikasi data dari React ke REST API Backend.

### ⚙️ Backend (Server-Side)

* **Node.js & Express.js:** Lingkungan runtime dan framework minimalis untuk menangani logika bisnis REST API, routing, serta arsitektur I/O asinkron.
* **Prisma ORM:** Lapisan abstraksi database dengan sistem *type-safety* penuh untuk penyusunan kueri yang aman serta manajemen skema yang terstruktur.
* **JWT Authentication:** Pengamanan sesi komunikasi stateless menggunakan *Access Token* yang dipadukan dengan rute yang diproteksi (*Protected Routes*).

### 💾 Database & Infrastruktur

* **PostgreSQL 16:** Sistem manajemen database relasional (RDBMS) enterprise yang terkenal stabil, tangguh dalam menangani transaksi kompleks, dan berintegritas tinggi.
* **Docker Compose:** Solusi kontainerisasi terisolasi untuk mereplikasi lingkungan database secara instan pada lokal mesin pengembangan.

---

## ✨ Fitur Sistem

### 👤 1. Fitur Pelanggan (Customer Features)

* **Autentikasi Aman:** Registrasi akun baru, login berbasis token, logout aman, dan manajemen masa aktif sesi.
* **Katalog Armada:** Eksplorasi daftar kendaraan aktif, detail spesifikasi unit, informasi harga sewa, dan indikator ketersediaan *real-time*.
* **Sistem Booking Mandiri:** Form pemesanan dengan penentuan tanggal sewa, estimasi biaya otomatis, dan konfirmasi transaksi.
* **Riwayat Transaksi:** Dasbor personal untuk memantau status penyewaan (menunggu persetujuan, aktif, selesai) beserta arsip pembayaran.

### 👨‍💼 2. Fitur Administrator (Admin Dashboard)

* **Vehicle Management:** Operasi CRUD penuh untuk armada (tambah unit baru, edit harga/spesifikasi, hapus data, dan pembaruan status pemeliharaan).
* **User Management:** Pemantauan profil pengguna terdaftar, kontrol status aktivasi akun, dan monitoring aktivitas.
* **Booking Management:** Dasbor penanganan transaksi masuk, validasi/konfirmasi booking, dan pembaruan status serah-terima unit.
* **Dashboard Analytics:** Statistik visual ringkasan total aset kendaraan, jumlah pengguna aktif, total volume transaksi, dan metrik pendapatan bisnis.

---

## 📂 Struktur Direktori Proyek

```text
RentalKu-System/
├── client/                     # Aplikasi Frontend (React + Vite)
│   ├── src/
│   │   ├── assets/             # Berkas statis (Gambar, Ikon, Gaya Global)
│   │   ├── components/         # Komponen UI modular yang dapat digunakan kembali
│   │   └── pages/              # Komponen halaman utama aplikasi
│   └── package.json
│
├── server/                     # Aplikasi Backend (Express API)
│   ├── prisma/                 # Skema data, berkas migrasi, dan seed database
│   ├── src/
│   │   ├── controllers/        # Logika bisnis dan penanganan request-response
│   │   ├── middleware/         # Interseptor keamanan (Autentikasi JWT & RBAC)
│   │   └── routes/             # Definisi titik akhir (endpoints) REST API
│   └── package.json
│
├── docker-compose.yml          # Konfigurasi kontainerisasi PostgreSQL
└── README.md                   # Dokumentasi utama proyek

```

---

## 🚀 Panduan Memulai & Menjalankan Proyek

### 1. Persiapan Lingkungan

Pastikan perangkat Anda telah terpasang perangkat lunak berikut:

* **Node.js LTS Version** (v18+) & **npm**
* **Docker Desktop** (Sangat disarankan untuk database instant)

Periksa kesiapan runtime dengan perintah:

```bash
node -v
npm -v

```

### 2. Mengaktifkan Lingkungan Database

Jalankan perintah berikut pada direktori akar (*root*) proyek untuk menyalakan PostgreSQL di latar belakang:

```bash
docker compose up -d

```

> 🗄️ **Kredensial Default PostgreSQL Kontainer:**
> * **Database Name:** `rental_db`
> * **Username:** `postgres`
> * **Password:** `password`
> * **Port:** `5432`
> 
> 

### 3. Konfigurasi & Menjalankan Backend

1. Masuk ke direktori server dan pasang dependensi:
```bash
cd server
npm install

```


2. Buat berkas baru bernama `.env` di dalam folder `server/` lalu isikan variabel berikut:
```env
DATABASE_URL="postgresql://postgres:password@localhost:5432/rental_db"
JWT_SECRET="rentalku_secret_key_enterprise_2026"
PORT=3000

```


3. Lakukan kompilasi skema Prisma dan migrasi database:
```bash
npx prisma generate
npx prisma migrate dev --name init

```


4. Jalankan server backend dalam mode pengembangan:
```bash
npm run dev

```


*API Server kini aktif di:* `http://localhost:3000`

### 4. Menjalankan Aplikasi Frontend

1. Buka jendela terminal baru, masuk ke direktori client, dan pasang dependensi:
```bash
cd client

```


2. Pasang modul dependensi:
```bash
npm install

```


3. Jalankan server lokal frontend:
```bash
npm run dev

```


*Aplikasi web kini berjalan dan dapat diakses melalui browser di:* `http://localhost:5173`

---

## 🔐 Implementasi Keamanan Sistem

* **Stateless Authentication:** Pemanfaatan tanda tangan digital JSON Web Token (JWT) untuk pengamanan sesi.
* **Password Cryptography:** Hashing kata sandi pengguna menggunakan algoritma satu arah yang kuat sebelum disimpan ke database.
* **Role-Based Access Control (RBAC):** Proteksi rute API ketat untuk memastikan data sensitif admin tidak diakses oleh pengguna biasa.
* **Data Integrity:** Validasi input request serta penggunaan mekanisme *Prisma Migration* untuk menjaga konsistensi skema relasional.

---

## 🛠️ Panduan Penyelesaian Masalah (Troubleshooting)

### 🔴 Kendala Klien Prisma (Prisma Error)

* **Masalah:** Muncul pesan error objek Prisma Client tidak sinkron setelah struktur skema diubah.
* **Solusi:** Jalankan kembali perintah `npx prisma generate` untuk memperbarui berkas *type definition* internal pada folder `node_modules`.

### 🔴 Gagal Terhubung ke Database (Connection Refused)

* **Masalah:** Aplikasi backend crash saat pertama kali dinyalakan.
* **Solusi:** Pastikan kontainer Docker berjalan normal. Periksa status melalui perintah `docker ps`. Jika kontainer PostgreSQL mati, hidupkan kembali dengan `docker compose up -d`.

### 🔴 Bentrok Alokasi Port (Port Conflict)

* **Masalah:** Port `3000` atau `5173` telah dipakai oleh aplikasi sistem lain.
* **Solusi:** Untuk backend, buka `.env` dan ganti nilai `PORT=3001`. Jangan lupa sesuaikan *base URL* Axios pada konfigurasi frontend agar merujuk ke port baru tersebut.

---

## 🌐 Rekomendasi Deployment Production

* **Frontend Deployment:** Dapat di-host pada platform *edge hosting* seperti **Vercel** atau **Netlify** demi efisiensi waktu muat global.
* **Backend Hosting:** Disarankan menggunakan layanan berbasis awan dengan bantuan manajemen proses seperti **PM2** di balik reverse proxy **Nginx** di VPS.
* **Cloud Database:** Pindahkan database lokal ke penyedia *managed service* seperti **Supabase PostgreSQL** atau **AWS RDS** demi jaminan pencadangan data otomatis.

---

## 🔮 Rencana Pengembangan Selanjutnya (Roadmap)

* [ ] Integrasi *Payment Gateway* otomatis (seperti Midtrans/Stripe) untuk pembayaran instan.
* [ ] Sistem Notifikasi *Real-Time* (WhatsApp / Email Gateway) saat booking dikonfirmasi.
* [ ] Pelacakan lokasi kendaraan secara langsung berbasis integrasi modul GPS.
* [ ] Modul *Advanced Analytics Dashboard* yang dilengkapi dengan ekspor grafik laporan laba-rugi periodik.

---

**━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━**

### WATERMARK

# **RentalKu System**

### **Developed by Edy Gunawan**

### **Full-Stack Enterprise Project**

### **© 2026 All Rights Reserved**

**━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━**# DraftRentalKu01
