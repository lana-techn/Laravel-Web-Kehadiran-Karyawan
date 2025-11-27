# Maulana Employee Attendance App

Aplikasi manajemen kehadiran karyawan berbasis Laravel yang dirancang untuk mempermudah pencatatan dan pelaporan absensi karyawan.

## Fitur Utama

- 📊 **Dashboard Interaktif** - Visualisasi data kehadiran real-time
- 👥 **Manajemen Karyawan** - Kelola data karyawan dan jabatan
- 📋 **Pencatatan Absensi** - Sistem absensi yang mudah dan cepat
- 📅 **Pengaturan Hari Libur** - Kelola hari libur dan cuti karyawan
- 📈 **Laporan Komprehensif** - Export laporan kehadiran dalam berbagai format
- 🔐 **Kontrol Akses** - Sistem role-based access control (Director, General Manager, Admin)

## Teknologi Stack

- **Backend**: Laravel 11
- **Database**: MySQL
- **Frontend**: Bootstrap & Blade Templates
- **Tools**: PHP Artisan, Composer

## Screenshots

### Dashboard
![Dashboard](assets/Screenshot%202025-11-27%20at%2019.34.44.png)

### Halaman Manajemen Karyawan
![Manajemen Karyawan](assets/Screenshot%202025-11-27%20at%2019.37.53.png)

### Pencatatan Absensi
![Pencatatan Absensi](assets/Screenshot%202025-11-27%20at%2019.38.04.png)

### Data Kehadiran
![Data Kehadiran](assets/Screenshot%202025-11-27%20at%2019.38.10.png)

### Manajemen Izin & Cuti
![Izin dan Cuti](assets/Screenshot%202025-11-27%20at%2019.38.18.png)

### Laporan Absensi
![Laporan Absensi](assets/Screenshot%202025-11-27%20at%2019.38.25.png)

### Pengaturan Hari Libur
![Hari Libur](assets/Screenshot%202025-11-27%20at%2019.38.38.png)

### Halaman Setting
![Setting](assets/Screenshot%202025-11-27%20at%2019.38.45.png)

## Instalasi

### Prasyarat
- PHP 8.2+
- Composer
- MySQL 5.7+
- Node.js & NPM (opsional, untuk asset compilation)

### Langkah-langkah

1. **Clone Repository**
   ```bash
   git clone https://github.com/lana-techn/Laravel-Web-Kehadiran-Karyawan.git
   cd "Maulana Employee Attendance App"
   ```

2. **Install Dependencies**
   ```bash
   composer install
   npm install
   ```

3. **Setup Environment**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Konfigurasi Database**
   Edit file `.env` dan sesuaikan konfigurasi database:
   ```
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=nama_database
   DB_USERNAME=root
   DB_PASSWORD=
   ```

5. **Jalankan Migrasi & Seeding**
   ```bash
   php artisan migrate:fresh --seed
   ```

6. **Jalankan Development Server**
   ```bash
   php artisan serve
   ```

   Akses aplikasi di `http://localhost:8000`

## Default User Credentials

| Username | Password | Role |
|----------|----------|------|
| 123 | 123456 | Director |
| 1234 | 123456 | General Manager |
| 12345 | 123456 | Admin |

## Struktur Database

- **users** - Data pengguna dan authentikasi
- **karyawan** - Data karyawan
- **jabatan** - Data jabatan
- **absensi** - Data absensi
- **karyawan_absensi** - Relasi kehadiran karyawan
- **karyawan_izin** - Data izin dan cuti karyawan
- **libur** - Data hari libur

## Kontribusi

Kontribusi sangat diterima! Silakan fork repository ini dan kirim pull request dengan improvements Anda.

## License

Open source software yang dilisensikan di bawah [MIT license](https://opensource.org/licenses/MIT).
