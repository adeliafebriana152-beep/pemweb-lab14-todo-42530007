# TaskFlow - Full-Stack Todo List Application

Aplikasi manajemen tugas berbasis web yang dikembangkan untuk memenuhi Laporan Praktikum Pemrograman Web Pertemuan 14. TaskFlow menerapkan arsitektur **Full-Stack Web Application** menggunakan Express.js, MySQL, RESTful JSON API, dan Fetch API untuk menjalankan operasi CRUD secara dinamis tanpa perlu memuat ulang halaman.

## Identitas Mahasiswa 
**Made Adelia Febriana**
- NIM: 42530007
- Program Studi: Teknologi Informasi
- Fakultas: Teknik dan Informatika
- Universitas Pendidikan Nasional
- Mata Kuliah: Pemrograman Web
- Semester: 3

## Deskripsi Proyek

TaskFlow merupakan aplikasi Todo List yang dirancang untuk membantu pengguna mengelola tugas, menentukan prioritas, memantau tenggat waktu, serta melihat statistik penyelesaian tugas.

Aplikasi ini mengintegrasikan frontend dan backend melalui RESTful API dengan format pertukaran data JSON. Seluruh operasi pengelolaan tugas dilakukan secara asynchronous menggunakan Fetch API.

## Fitur Utama

- **CRUD Tasks** — Menambahkan, melihat, mengedit, dan menghapus tugas.
- **Dynamic UI** — Memperbarui tampilan tanpa reload halaman.
- **Task Statistics** — Menampilkan total tugas, tugas aktif, tugas selesai, dan persentase progres.
- **Search & Filter** — Mencari tugas berdasarkan kata kunci serta memfilter status tugas.
- **Task Priority** — Mengatur prioritas tugas menjadi Tinggi, Sedang, dan Rendah.
- **Deadline Management** — Menentukan tenggat waktu dan memberikan penanda otomatis untuk tugas yang terlambat.
- **Task Sorting** — Mengurutkan tugas berdasarkan waktu pembuatan, prioritas, dan tenggat terdekat.
- **Custom Confirmation Modal** — Menampilkan dialog konfirmasi sebelum menghapus tugas.
- **Loading & Error Handling** — Menampilkan skeleton loading, notifikasi, serta tombol coba lagi ketika terjadi kegagalan koneksi API.
- **Security Testing** — Melakukan pengujian terhadap potensi serangan XSS dan SQL Injection.

## Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| HTML | Struktur halaman aplikasi |
| CSS | Styling dan desain antarmuka |
| JavaScript | Logika frontend dan interaksi pengguna |
| Node.js | Runtime backend |
| Express.js | Framework backend dan RESTful API |
| MySQL | Database penyimpanan tugas |
| Fetch API | Komunikasi frontend dengan backend |
| JSON | Format pertukaran data |
| Chrome DevTools | Pengujian request API dan debugging |

## Struktur Aplikasi

Secara umum, aplikasi terdiri dari tiga bagian utama:

- **Frontend:** Menampilkan formulir, daftar tugas, statistik, filter, dan interaksi pengguna.
- **Backend:** Menangani request HTTP, validasi data, serta operasi CRUD melalui Express.js.
- **Database:** Menyimpan data tugas secara permanen menggunakan MySQL.

## RESTful API Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/api/tasks` | Mengambil daftar tugas |
| POST | `/api/tasks` | Menambahkan tugas baru |
| PUT | `/api/tasks/:id` | Memperbarui data tugas |
| DELETE | `/api/tasks/:id` | Menghapus tugas |

### Query Parameters

Endpoint GET mendukung parameter untuk pencarian, filter, dan pengurutan.

| Parameter | Fungsi |
|---|---|
| `q` | Mencari tugas berdasarkan kata kunci |
| `status` | Memfilter tugas berdasarkan status |
| `sort=newest` | Mengurutkan tugas terbaru |
| `sort=priority` | Mengurutkan berdasarkan prioritas |
| `sort=due` | Mengurutkan berdasarkan tenggat terdekat |

Contoh request:

```http
GET /api/tasks?q=praktikum&sort=priority
```

## Cara Menjalankan Aplikasi

### 1. Clone Repository

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
```

Masuk ke direktori proyek:

```bash
cd REPOSITORY
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Konfigurasi Database

Pastikan MySQL sudah berjalan dan database yang digunakan oleh aplikasi telah dibuat.

Sesuaikan konfigurasi koneksi database pada backend dengan pengaturan MySQL lokal.

### 4. Jalankan Aplikasi

```bash
npm start
```

Jika tersedia konfigurasi development menggunakan Nodemon, aplikasi juga dapat dijalankan dengan:

```bash
npm run dev
```

### 5. Buka Aplikasi

Akses aplikasi melalui browser menggunakan alamat localhost dan port yang telah dikonfigurasi pada server.

## Pengujian Aplikasi

Pengujian dilakukan untuk memastikan fitur dan komunikasi frontend-backend berjalan dengan baik.

| Pengujian | Hasil |
|---|---|
| Create Task | Data tugas berhasil ditambahkan |
| Read Task | Daftar tugas dan statistik berhasil ditampilkan |
| Update Task | Data tugas dapat diperbarui |
| Delete Task | Data tugas berhasil dihapus |
| Search & Filter | Daftar tugas menyesuaikan kata kunci dan filter |
| Empty State | Pesan ditampilkan ketika tugas tidak ditemukan |
| Offline Handling | Error ditampilkan saat server tidak tersedia |
| XSS Testing | Input berisi script ditampilkan sebagai teks biasa |
| SQL Injection Testing | Input pencarian berbahaya tidak menyebabkan kebocoran data |
| Hard Refresh | Data tetap tersedia setelah halaman dimuat ulang |

## Materi Praktikum

Praktikum ini mencakup beberapa konsep penting dalam pengembangan aplikasi web modern:

- Implementasi RESTful JSON API menggunakan Express.js.
- Integrasi frontend dan backend menggunakan Fetch API.
- Operasi CRUD berbasis HTTP Request.
- Pengelolaan asynchronous JavaScript menggunakan `async/await`.
- Penanganan HTTP response dan error menggunakan `try...catch`.
- Pengolahan data JSON menggunakan `res.json()`.
- Manipulasi DOM secara dinamis.
- Event Delegation untuk elemen dinamis.
- Validasi dan keamanan input pengguna.
- Penggunaan MySQL sebagai database persisten.
- Pengelolaan loading state dan feedback pengguna.


## Kesimpulan

Melalui praktikum ini, aplikasi TaskFlow berhasil dikembangkan dengan mengintegrasikan Express.js, MySQL, RESTful API, dan Fetch API untuk mendukung pengelolaan tugas secara dinamis tanpa reload halaman.

Praktikum ini memberikan pemahaman mengenai komunikasi frontend-backend, pengelolaan data menggunakan CRUD, penanganan status HTTP, validasi input, keamanan aplikasi, serta pentingnya feedback yang jelas bagi pengguna.

---

**TaskFlow — Manage Your Tasks Efficiently.**
