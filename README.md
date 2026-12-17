# Sistem Informasi Penilaian Siswa
### Aplikasi Pengelolaan Data dan Penilaian Siswa Berbasis Web

![PHP](https://img.shields.io/badge/PHP-Backend-777BB4?logo=php&logoColor=white)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-3.1.11-EF4223?logo=codeigniter&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)

## 1. Deskripsi Proyek

Sistem Informasi Penilaian Siswa merupakan aplikasi berbasis web yang dikembangkan untuk membantu proses pengelolaan data akademik dan penilaian siswa di SMK Negeri 1 Godean.

Aplikasi ini menyediakan fasilitas pengelolaan data siswa, pegawai, kelas, mata pelajaran, serta nilai siswa. Sistem juga dilengkapi dengan autentikasi pengguna dan fitur laporan nilai untuk mendukung proses administrasi akademik sekolah.

Aplikasi dibangun menggunakan PHP dengan framework CodeIgniter 3 dan MySQL sebagai sistem manajemen basis data.

## 2. Latar Belakang

Pengelolaan data akademik merupakan salah satu bagian penting dalam kegiatan administrasi sekolah. Data siswa, kelas, mata pelajaran, guru, dan hasil penilaian perlu dikelola secara terstruktur agar informasi dapat diakses dan diperbarui dengan lebih mudah.

Oleh karena itu, dikembangkan sebuah aplikasi berbasis web yang mengintegrasikan pengelolaan data akademik dan penilaian siswa dalam satu sistem.

Aplikasi ini merupakan bagian dari kegiatan Kerja Praktik (KP) di SMK Negeri 1 Godean.

## 3. Tujuan Pengembangan

Tujuan pengembangan aplikasi ini meliputi:

- Membantu pengelolaan data siswa dan pegawai sekolah.
- Mempermudah pengelolaan data kelas dan mata pelajaran.
- Menyediakan fasilitas pencatatan dan pengelolaan nilai siswa.
- Memudahkan guru dalam mengakses dan mengelola informasi penilaian.
- Menyediakan informasi hasil penilaian siswa.
- Mendukung penyusunan laporan nilai secara lebih terstruktur.

## 4. Gambaran Umum Sistem

Aplikasi memiliki beberapa modul utama yang saling terhubung melalui basis data.

Secara umum, sistem mencakup:

- Modul autentikasi untuk proses login dan logout.
- Modul administrasi untuk pengelolaan data master.
- Modul pengelolaan nilai berdasarkan mata pelajaran dan siswa.
- Modul laporan untuk menampilkan dan menghasilkan laporan penilaian.
- Modul pengguna untuk pengelolaan akun dan hak akses.

Sistem menggunakan pendekatan Model-View-Controller (MVC) untuk memisahkan pengelolaan data, logika aplikasi, dan tampilan antarmuka.

## 5. Fitur dan Fungsionalitas

Berdasarkan struktur source code aplikasi, berikut fitur yang tersedia:

| Modul | Fungsionalitas |
|---|---|
| Autentikasi | Login, logout, dan perubahan password |
| Data Siswa | Menambah, melihat, mengubah, dan menghapus data siswa |
| Data Pegawai | Mengelola informasi pegawai atau guru |
| Data Kelas | Mengelola data kelas |
| Mata Pelajaran | Mengelola data mata pelajaran dan pengajar |
| Data Nilai | Mengelola nilai tugas, UTS, UAS, dan nilai akhir |
| Laporan Nilai | Menyediakan laporan nilai berdasarkan kelas maupun siswa |
| Manajemen Pengguna | Mengelola akun pengguna dan data terkait |

### Pengelolaan Penilaian

Modul penilaian menyimpan beberapa komponen penilaian, yaitu:

- Nilai tugas.
- Nilai Ujian Tengah Semester (UTS).
- Nilai Ujian Akhir Semester (UAS).
- Nilai akhir.

Tersedia pula fungsi laporan penilaian berdasarkan kelas dan siswa.

## 6. Teknologi yang Digunakan

Teknologi yang digunakan dalam pengembangan aplikasi:

| Teknologi | Kegunaan |
|---|---|
| PHP | Bahasa pemrograman backend |
| CodeIgniter 3.1.11 | Framework aplikasi berbasis MVC |
| MySQL | Sistem manajemen basis data |
| MySQLi | Driver koneksi database |
| HTML | Struktur halaman web |
| CSS | Pengaturan tampilan antarmuka |
| JavaScript | Pendukung interaksi halaman web |

## 7. Arsitektur Aplikasi

Aplikasi menggunakan pola arsitektur Model-View-Controller (MVC) yang disediakan oleh CodeIgniter.

Pembagian komponennya adalah sebagai berikut:

**Model**
- Bertanggung jawab terhadap pengelolaan data dan interaksi dengan database.
- Contoh: `Siswa_model`, `Nilai_model`, dan `Kelas_model`.

**View**
- Bertanggung jawab menampilkan antarmuka aplikasi kepada pengguna.
- Berisi halaman login, dashboard, formulir, tabel data, dan laporan.

**Controller**
- Mengatur alur aplikasi dan menghubungkan Model dengan View.
- Contoh: `Siswa`, `Nilai`, `Kelas`, `Pegawai`, dan `Login`.

Pendekatan MVC membantu menjaga struktur kode agar lebih terorganisasi dan memudahkan pemeliharaan aplikasi.

## 8. Struktur Database

Aplikasi menggunakan database bernama `data_siswa` yang terdiri dari enam tabel utama.

| Nama Tabel | Keterangan |
|---|---|
| `kelas` | Menyimpan informasi kelas |
| `mata_pelajaran` | Menyimpan data mata pelajaran dan NIP pengajar |
| `nilai` | Menyimpan komponen dan hasil penilaian siswa |
| `pegawai` | Menyimpan informasi pegawai atau guru |
| `siswa` | Menyimpan informasi siswa dan kelas |
| `user` | Menyimpan akun pengguna dan tingkat akses |

### Gambaran Relasi Data

Relasi logis antartabel dibentuk melalui beberapa kolom identitas:

- `kelas` dengan `siswa` melalui `id_kelas`.
- `pegawai` dengan `mata_pelajaran` melalui `nip`.
- `mata_pelajaran` dengan `nilai` melalui `id_pelajaran`.
- `siswa` dengan `nilai` melalui `nis`.

Catatan: relasi tersebut diidentifikasi berdasarkan kolom pada struktur database. Penerapan foreign key secara fisik belum diverifikasi.

## 9. Struktur Direktori

Berikut gambaran struktur direktori utama aplikasi:

```text
data_siswa/
│
├── application/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── views/
│   ├── libraries/
│   └── helpers/
│
├── asset/
├── db/
├── gambar/
├── system/
├── user_guide/
├── vendor/
│
├── index.php
├── composer.json
├── composer.lock
├── .htaccess
├── .gitignore
└── readme.rst
```

Keterangan:

- `application/` berisi kode utama aplikasi.
- `controllers/` berisi pengendali alur aplikasi.
- `models/` berisi pengelolaan data dan database.
- `views/` berisi tampilan antarmuka aplikasi.
- `asset/` menyimpan aset pendukung tampilan.
- `db/` menyimpan file terkait database.
- `gambar/` menyimpan file gambar aplikasi.
- `system/` berisi core framework CodeIgniter.
- `vendor/` berisi dependensi aplikasi.

## 10. Dokumentasi Tampilan Aplikasi

Berikut beberapa tampilan antarmuka dari Sistem Informasi Penilaian Siswa.

### Halaman Login

Halaman autentikasi yang digunakan pengguna untuk masuk ke dalam aplikasi.

![Halaman Login](https://github.com/imammularif/data_siswa/blob/main/SS/LOGIN.png)

### Halaman Dashboard

Halaman utama aplikasi yang ditampilkan setelah pengguna berhasil login.

![Halaman Dashboard](https://github.com/imammularif/data_siswa/blob/main/SS/Dahboard.png)

### Halaman Data Nilai (Guru)

Halaman untuk mengakses dan mengelola informasi penilaian siswa melalui akun guru.

![Halaman Data Nilai Guru](https://github.com/imammularif/data_siswa/blob/main/SS/GURU.png)

### Halaman Data Nilai (Siswa)

Halaman untuk melihat informasi hasil penilaian siswa.

![Halaman Data Nilai Siswa](https://github.com/imammularif/data_siswa/blob/main/SS/NILAI.png)

## 11. Panduan Instalasi dan Menjalankan Aplikasi

### Persyaratan

- Web server lokal seperti XAMPP atau WAMP.
- PHP yang kompatibel dengan CodeIgniter 3.1.11.
- MySQL atau MariaDB.
- Browser web.

### Langkah Instalasi

**1. Clone Repository**

```bash
git clone https://github.com/imammularif/data_siswa.git
```

**2. Tempatkan Project**

Pindahkan folder project ke direktori web server lokal, misalnya:

```text
C:\xampp\htdocs\data_siswa
```

**3. Buat Database**

Buka phpMyAdmin, kemudian buat database dengan nama:

```text
data_siswa
```

**4. Import Database**

Import file `data_siswa.sql` ke database yang telah dibuat.

**5. Konfigurasi Database**

Sesuaikan pengaturan koneksi database pada file:

```text
application/config/database.php
```

Sesuaikan hostname, username, password, dan nama database dengan konfigurasi MySQL lokal.

**6. Jalankan Aplikasi**

Pastikan Apache dan MySQL sudah aktif, kemudian buka browser dan akses:

```text
http://localhost/data_siswa
```

## 12. Informasi Pengembangan

| Informasi | Keterangan |
|---|---|
| Nama Proyek | Sistem Informasi Penilaian Siswa |
| Jenis Kegiatan | Kerja Praktik (KP) |
| Instansi | SMK Negeri 1 Godean |
| Program Studi | Informatika |
| Institusi Pendidikan | Universitas Teknologi Yogyakarta |
| Framework | CodeIgniter 3.1.11 |
| Database | MySQL |

### Kontribusi Pengembangan

Bagian ini akan menjelaskan kontribusi pribadi dalam proses pengembangan aplikasi, termasuk modul atau fitur yang dikerjakan, penyesuaian kode, pengelolaan database, maupun dokumentasi.

*Rincian kontribusi perlu disesuaikan dengan pekerjaan yang benar-benar dilakukan selama kegiatan Kerja Praktik.*

## 13. Catatan

Repository ini merupakan dokumentasi proyek akademik Kerja Praktik. Beberapa konfigurasi mungkin perlu disesuaikan dengan lingkungan pengembangan lokal sebelum aplikasi dapat dijalankan.

Sebelum menggunakan atau mendistribusikan source code, pastikan file kredensial, akun pengguna, serta data pribadi siswa dan pegawai tidak ikut dipublikasikan.

---

**Proyek Kerja Praktik — Sistem Informasi Penilaian Siswa**

Universitas Teknologi Yogyakarta  
SMK Negeri 1 Godean
