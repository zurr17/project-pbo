# SarprasKost — Kost Lodaya 9

Aplikasi web (mendukung PWA) untuk pelaporan kerusakan, pemantauan kondisi, dan pengelolaan sarana prasarana kamar maupun area bersama di **Kost Lodaya 9**. Dibangun menggunakan **Java 21 + Spring Boot** dengan database **PostgreSQL** untuk proyek mata kuliah Pemrograman Berorientasi Objek (PBO).

---

## Fitur Utama

### Penghuni (Tenant)
- **Autentikasi & Profil**: Login dan registrasi akun penghuni yang terhubung ke kamar masing-masing.
- **Daftar Fasilitas**: Melihat inventaris fasilitas kamar pribadi dan fasilitas umum.
- **Buat Laporan Kerusakan**: Mengirim tiket laporan kerusakan lengkap dengan foto bukti, tingkat urgensi (`Rendah`, `Sedang`, `Tinggi`, `Darurat`), dan opsi izin masuk kamar.
- **Lapor Terdampak (Fasilitas Umum)**: Ikut menandai laporan fasilitas umum yang sedang aktif agar prioritas penanganan tercatat.
- **Pelacakan & Riwayat**: Memantau status tiket (`Menunggu`, `Diproses`, `Selesai`, `Ditolak`), jadwal pengerjaan, catatan penanganan, dan notifikasi pembaruan status.

### Pengelola (Owner)
- **Dashboard Ringkasan**: Melihat rekap jumlah laporan dan status penanganan secara keseluruhan.
- **Tindak Lanjut Laporan**: Memproses laporan dengan jadwal pengerjaan, menolak laporan dengan catatan alasan, atau menyelesaikan laporan disertai foto hasil perbaikan dan rincian biaya.
- **Manajemen Kamar & Fasilitas**: Mengelola data kamar (65 kamar pada Gedung 1 & Gedung 2 serta area `UMUM`), kategori fasilitas, dan kondisi aset fasilitas.

### Keamanan & Validasi
- Hashing kata sandi (`PasswordHasher`) dan pembatasan percobaan login (`LoginAttemptService`).
- Filter validasi anti SQL Injection (`SqlInjectionFilter`) pada query parameter dan payload JSON di seluruh endpoint `/api/**`.
- Dukungan unggah foto bukti laporan hingga 5 MB per file (maksimal 10 MB per request).

---

## Tech Stack

- **Backend**: Java 21, Spring Boot 4.2.0 (`spring-boot-starter-webmvc`, `spring-boot-starter-data-jpa`)
- **Database**: PostgreSQL
- **Frontend**: HTML5, CSS3, Vanilla JavaScript, Progressive Web App (`manifest.json`, `sw.js`)
- **Build Tool**: Maven Wrapper (`mvnw` / `mvnw.cmd`)

---

## Struktur Proyek

```text
project-pbo/
├── pom.xml
├── mvnw / mvnw.cmd
└── src/
    ├── main/
    │   ├── java/com/sarpraskost/app/
    │   │   ├── config/        # DataSeeder, WebConfig, SqlInjectionFilter
    │   │   ├── controller/    # REST API Controllers
    │   │   ├── dto/           # Request & Response DTO
    │   │   ├── entity/        # JPA Entities, Enums, & Converters
    │   │   ├── repository/    # Spring Data JPA Repositories
    │   │   ├── service/       # Business Logic Services
    │   │   └── util/          # PasswordHasher, SqlInjectionValidator
    │   └── resources/
    │       ├── application.properties
    │       ├── db/            # Skrip SQL skema & data awal PostgreSQL
    │       └── static/        # Halaman HTML, CSS, JS, ikon, & PWA manifest
    └── test/                  # Unit & API tests
```

---
## How to download this project

1. Clone this repository
   ```
   git clone https://github.com/zurr17/project-pbo.git
   ```
2. Open the project
   ```
   cd project-pbo
   code .
   ```
3. happy coding nyaa :3


## How to run this project on local

### 1. requirement
- **Java Development Kit (JDK) 21** (you can change this depend on java you're using by change java version in file pom.xml)
- **PostgreSQL** berjalan di `localhost:5432`

### 2. Setup Database
1. Buat database baru di PostgreSQL dengan nama `sarpraskost`:
   ```sql
   CREATE DATABASE sarpraskost;
   ```
2. Jalankan skrip inisialisasi tabel dan data master kamar dari `src/main/resources/db/db_sarpraskost_full.sql` ke database `sarpraskost`.
   > **Catatan:** Konfigurasi `spring.jpa.hibernate.ddl-auto=validate` mewajibkan struktur tabel sudah tersedia sebelum aplikasi dijalankan.

### 3. Konfigurasi Environment Variable
Aplikasi membaca password PostgreSQL dari environment variable `DB_PASSWORD` (username default: `postgres`, lihat `src/main/resources/application.properties`).

**Windows (PowerShell):**
```powershell
$env:DB_PASSWORD="password_postgres_anda"
```

**Linux / macOS:**
```bash
export DB_PASSWORD="password_postgres_anda"
```

### 4. Jalankan Aplikasi
**Windows:**
```powershell
.\mvnw.cmd spring-boot:run
```

**Linux / macOS:**
```bash
./mvnw spring-boot:run
```

Setelah berjalan, buka browser dan akses:
```text
http://localhost:8080
```

---

## Akun Demo (Data Seeder)

Jika tabel masih kosong saat pertama kali dijalankan, `DataSeeder` akan mengisi data contoh dengan akun berikut:

| Role | Nama | Email | Password |
| :--- | :--- | :--- | :--- |
| **Pengelola (Owner)** | Pak Soleh | `soleh.pengelola@kost.id` | `123` |
| **Penghuni (Kamar 101)** | Raka Pratama | `raka@kost.id` | `123` |
| **Penghuni (Kamar 102)** | Nadia Putri | `nadia@kost.id` | `123` |
| **Penghuni (Kamar 201)** | Dimas Anggara | `dimas@kost.id` | `123` |

---

## Ringkasan Endpoint API

| Modul | Base Path | Keterangan |
| :--- | :--- | :--- |
| Autentikasi | `/api/login` | Login pengguna |
| Pengguna | `/api/users` | Registrasi & manajemen pengguna |
| Kamar | `/api/kamar` | CRUD data kamar |
| Kategori Fasilitas | `/api/kategori` | CRUD kategori fasilitas |
| Fasilitas | `/api/fasilitas` | CRUD fasilitas kamar & fasilitas umum |
| Laporan Kerusakan | `/api/laporan` | Buat, lihat, ubah, hapus laporan & lapor terdampak |
| Owner | `/api/owner` | Dashboard pengelola, proses, tolak, & selesaikan laporan |
| Notifikasi | `/api/notifikasi` | Daftar notifikasi, jumlah belum dibaca, & tandai dibaca |

---

## Menjalankan Pengujian

**Windows:**
```powershell
.\mvnw.cmd test
```

**Linux / macOS:**
```bash
./mvnw test
```

IPB UNIVERSITY
