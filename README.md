# Safari-Yuk

SafariYuk adalah aplikasi web untuk booking tiket wisata Taman Safari. Pengunjung bisa melihat paket wisata, memesan tiket untuk tanggal kunjungan tertentu, dan mendapatkan **e-ticket dengan QR Code**. Admin bisa mengelola paket tiket yang tersedia.

![Skema Database](schema.drawio.png)

## Fitur

**Pengunjung (customer)**
- Register dan login (password di-hash dengan bcrypt)
- Melihat daftar paket wisata beserta kategorinya
- Mencari paket berdasarkan nama dan mengurutkan A–Z / Z–A
- Booking tiket dengan memilih tanggal kunjungan (tidak boleh tanggal yang sudah lewat)
- Mendapat kode booking unik secara otomatis dan e-ticket ber-QR Code
- Melihat daftar booking milik sendiri beserta statusnya (Aktif / Sudah lewat)
- Membatalkan booking

**Admin**
- Melihat seluruh paket tiket
- Mengedit nama, deskripsi, dan kategori paket
- Menghapus paket tiket

## Teknologi

| Bagian         | Yang dipakai                      |
| -------------- | --------------------------------- |
| Server         | Node.js, Express                  |
| Tampilan       | EJS                               |
| Database       | PostgreSQL                        |
| ORM            | Sequelize, Sequelize CLI          |
| Autentikasi    | express-session, bcryptjs         |
| E-ticket       | qrcode                            |

## Struktur Database

| Tabel              | Keterangan                                              |
| ------------------ | ------------------------------------------------------- |
| `Users`            | Akun login (email, password, role `admin`/`customer`)   |
| `Profiles`         | Data diri user (nama lengkap, no. HP), one-to-one       |
| `Tickets`          | Paket wisata (nama, deskripsi)                          |
| `Categories`       | Kategori paket                                          |
| `TicketCategories` | Tabel penghubung many-to-many Ticket ↔ Category         |
| `Bookings`         | Pesanan tiket (tanggal kunjungan, kode booking unik)    |

## Cara Menjalankan

### 1. Prasyarat
- Node.js
- PostgreSQL yang sedang berjalan

### 2. Install dependency
```bash
npm install
```

### 3. Atur koneksi database
Sesuaikan username, password, dan nama database di [config/config.json](config/config.json) dengan PostgreSQL di komputermu.

### 4. Buat database, jalankan migration, dan isi data awal
```bash
npx sequelize-cli db:create
npx sequelize-cli db:migrate
npx sequelize-cli db:seed:all
```

### 5. Jalankan aplikasi
```bash
npm start      # mode biasa
npm run dev    # mode development (auto-restart dengan nodemon)
```

Buka di browser: http://localhost:3000

## Akun Demo

Akun berikut dibuat oleh seeder (dari [data/users.json](data/users.json)):

| Role     | Email                 | Password     |
| -------- | --------------------- | ------------ |
| Admin    | admin@safariyuk.com   | admin12345   |
| Admin    | mike@mail.com         | mike12345    |
| Customer | budi@mail.com         | budi12345    |

## Daftar Route

| Method | Route                     | Akses    | Keterangan                    |
| ------ | ------------------------- | -------- | ----------------------------- |
| GET    | `/`                       | Publik   | Halaman landing               |
| GET    | `/register`               | Publik   | Form register                 |
| POST   | `/register`               | Publik   | Proses register               |
| GET    | `/login`                  | Publik   | Form login                    |
| POST   | `/login`                  | Publik   | Proses login                  |
| GET    | `/logout`                 | Login    | Logout                        |
| GET    | `/tickets`                | Login    | Daftar paket (search & sort)  |
| GET    | `/tickets/:id/book`       | Login    | Form booking                  |
| POST   | `/tickets/:id/book`       | Login    | Proses booking                |
| GET    | `/bookings`               | Login    | Daftar booking saya           |
| GET    | `/bookings/:id`           | Login    | E-ticket + QR Code            |
| POST   | `/bookings/:id/cancel`    | Login    | Batalkan booking              |
| GET    | `/admin/tickets`          | Admin    | Kelola paket tiket            |
| GET    | `/admin/tickets/:id/edit` | Admin    | Form edit paket               |
| POST   | `/admin/tickets/:id/edit` | Admin    | Simpan perubahan paket        |
| POST   | `/admin/tickets/:id/delete` | Admin  | Hapus paket                   |

## Struktur Folder

```
SafariYuk/
├── app.js            # Entry point aplikasi
├── config/           # Konfigurasi database
├── controllers/      # Logika tiap fitur (User, Ticket, Booking)
├── data/             # Data JSON untuk seeder
├── helpers/          # Fungsi bantu (bcrypt, format tanggal, kode booking)
├── migrations/       # Migration Sequelize
├── models/           # Model Sequelize
├── public/css/       # File CSS
├── routes/           # Definisi route
├── seeders/          # Seeder Sequelize
└── views/            # Template EJS
```
