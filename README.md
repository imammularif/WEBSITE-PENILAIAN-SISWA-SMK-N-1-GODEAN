# Sistem Informasi Penilaian Siswa

<p align="center">
  <img src="img/cover-sistem-penilaian.png" width="100%" alt="Sistem Informasi Penilaian Siswa">
</p>

### Aplikasi Pengelolaan Data dan Penilaian Siswa Berbasis Web

![PHP](https://img.shields.io/badge/PHP-7.4%2B-blue)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-3.1.11-orange)
![MySQL](https://img.shields.io/badge/Database-MySQL-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 1. Deskripsi Proyek

Sistem Informasi Penilaian Siswa merupakan aplikasi berbasis web yang dikembangkan untuk membantu proses pengelolaan data akademik dan penilaian siswa di **SMK Negeri 1 Godean**.

Aplikasi ini dirancang untuk mempermudah administrator dalam mengelola akun pengguna, guru dalam melakukan pengelolaan nilai siswa, serta siswa dalam melihat dan memantau hasil penilaian akademik masing-masing.

Sistem memiliki pembagian hak akses berdasarkan peran pengguna, yaitu Super Admin, Guru, dan Siswa. Selain pengelolaan nilai melalui aplikasi, sistem juga menyediakan fitur pembuatan laporan hasil penilaian dalam format PDF sehingga informasi akademik dapat disimpan dan dicetak sebagai dokumen.

## 2. Latar Belakang

Pengelolaan data dan penilaian siswa merupakan salah satu bagian penting dalam kegiatan administrasi akademik di lingkungan sekolah.

Proses pengelolaan nilai yang dilakukan secara manual berpotensi menimbulkan kendala, seperti kesulitan dalam pencarian data, pengolahan nilai, penyimpanan informasi, serta penyusunan laporan hasil belajar siswa.

Oleh karena itu, dikembangkan sebuah aplikasi berbasis web yang dapat membantu mengelola data siswa, data guru, kelas, mata pelajaran, dan nilai secara lebih terstruktur serta mempermudah akses informasi sesuai dengan hak akses masing-masing pengguna.

## 3. Tujuan Pengembangan

Tujuan pengembangan aplikasi ini adalah:

- Mempermudah pengelolaan data siswa dan guru.
- Membantu pengelolaan data kelas dan mata pelajaran.
- Mempermudah guru dalam melakukan input, perubahan, dan penghapusan nilai siswa.
- Memberikan akses kepada siswa untuk melihat dan memantau hasil penilaian akademik masing-masing.
- Menerapkan pembagian hak akses pengguna berdasarkan peran.
- Mempermudah pembuatan laporan hasil penilaian dalam format PDF.
- Mendukung proses administrasi penilaian akademik secara terkomputerisasi.

## 4. Gambaran Umum Sistem

Aplikasi Sistem Informasi Penilaian Siswa memiliki tiga jenis pengguna dengan hak akses yang berbeda:

1. **Super Admin**: Mengelola akun pengguna, membuat akun guru dan siswa, serta mengatur tingkat akses pengguna.
2. **Guru**: Mengelola data penilaian siswa, termasuk melakukan input, edit, dan hapus nilai.
3. **Siswa**: Mengakses akun masing-masing untuk melihat dan memantau hasil penilaian akademik pribadi.

Secara umum, sistem mengelola data pengguna, data guru, data siswa, data kelas, data mata pelajaran, dan data nilai. Hasil penilaian juga dapat dibuat menjadi laporan PDF berdasarkan kelas maupun siswa secara individual.

## 5. Fitur dan Fungsionalitas

### 5.1 Hak Akses dan Peran Pengguna

Sistem menerapkan pembagian hak akses berdasarkan peran pengguna agar setiap pengguna dapat mengakses fitur sesuai dengan kewenangannya.

**1. Super Admin (Administrator)**

Super Admin memiliki kewenangan untuk mengelola pengguna dan data administrasi sistem.

Fitur yang tersedia:
- Login sebagai administrator.
- Membuat akun pengguna Guru dan Siswa.
- Mengelola data akun Guru dan Siswa.
- Mengubah informasi akun pengguna.
- Mengatur tingkat akses atau peran pengguna.
- Mengelola data administrasi yang diperlukan oleh sistem.

**2. Guru**

Guru memiliki akses untuk mengelola data penilaian siswa.

Fitur yang tersedia:
- Login menggunakan akun Guru.
- Melihat data siswa dan informasi kelas.
- Mengakses data mata pelajaran.
- Menginput nilai siswa.
- Mengubah data nilai siswa.
- Menghapus data nilai siswa.
- Mengelola komponen penilaian, seperti nilai tugas, UTS, dan UAS.
- Melihat hasil penilaian siswa.
- Membuat laporan hasil penilaian.

**3. Siswa**

Siswa memiliki akses untuk melihat informasi akademik pribadi.

Fitur yang tersedia:
- Login menggunakan akun Siswa yang telah dibuat oleh administrator.
- Melihat informasi nilai akademik pribadi.
- Memantau nilai tugas, UTS, dan UAS.
- Melihat hasil penilaian akhir.

Akses siswa bersifat informatif, sehingga perubahan dan pengelolaan data nilai dilakukan oleh pengguna yang memiliki kewenangan, yaitu Guru.

### 5.2 Pengelolaan Data Akademik

Sistem menyediakan beberapa fitur pengelolaan data akademik, meliputi:

- **Data Siswa**: Mengelola informasi siswa, seperti NIS, nama, kelas, jenis kelamin, tempat dan tanggal lahir, nomor telepon, alamat, serta foto.
- **Data Guru**: Mengelola informasi guru, seperti NIP, nama, status, jenis kelamin, tempat dan tanggal lahir, nomor telepon, alamat, serta foto.
- **Data Kelas**: Mengelola informasi kelas yang digunakan dalam pengelompokan siswa.
- **Data Mata Pelajaran**: Mengelola informasi mata pelajaran dan keterkaitannya dengan guru.
- **Data Pengguna**: Mengelola akun dan tingkat akses pengguna aplikasi.

### 5.3 Pengelolaan Penilaian Siswa

Fitur penilaian digunakan untuk membantu guru dalam mengelola hasil belajar siswa.

Komponen penilaian meliputi:
- Nilai Tugas.
- Nilai Ujian Tengah Semester (UTS).
- Nilai Ujian Akhir Semester (UAS).
- Nilai Akhir.

Guru dapat melakukan penambahan, perubahan, dan penghapusan data nilai sesuai kebutuhan pengelolaan penilaian akademik.

Sementara itu, siswa dapat melihat dan memantau hasil penilaian melalui akun masing-masing.

### 5.4 Laporan dan Ekspor Nilai PDF

Sistem menyediakan fitur pembuatan laporan hasil penilaian dalam format PDF untuk mempermudah dokumentasi dan penyimpanan informasi akademik.

Fitur laporan meliputi:
- Membuat laporan nilai berdasarkan kelas.
- Membuat laporan nilai siswa secara individual.
- Menghasilkan dokumen laporan dalam format PDF.
- Memudahkan pencetakan laporan hasil penilaian.
- Memungkinkan penyimpanan atau pengunduhan laporan dalam bentuk file PDF.

Dengan adanya fitur ini, hasil penilaian tidak hanya dapat diakses melalui aplikasi, tetapi juga dapat didokumentasikan dalam bentuk dokumen digital.

## 6. Teknologi yang Digunakan

Teknologi dan perangkat pengembangan yang digunakan dalam aplikasi ini meliputi:

| Teknologi | Keterangan |
|---|---|
| PHP | Bahasa pemrograman sisi server |
| CodeIgniter 3.1.11 | Framework PHP dengan arsitektur MVC |
| MySQL | Sistem manajemen basis data |
| HTML | Struktur halaman aplikasi |
| CSS | Pengaturan tampilan aplikasi |
| JavaScript | Mendukung interaksi pada halaman aplikasi |
| Bootstrap | Membantu pengembangan antarmuka |
| XAMPP | Lingkungan server lokal untuk menjalankan aplikasi |

## 7. Arsitektur Aplikasi

Aplikasi dikembangkan menggunakan framework CodeIgniter 3 dengan pendekatan arsitektur **Model-View-Controller (MVC)**.

Pemisahan komponen MVC bertujuan untuk membuat struktur aplikasi lebih terorganisasi.

- **Model**: Mengelola interaksi dan proses pengolahan data pada database.
- **View**: Menampilkan antarmuka aplikasi kepada pengguna.
- **Controller**: Mengatur alur proses aplikasi serta menghubungkan Model dan View.

Struktur ini membantu memisahkan proses pengolahan data, tampilan, dan logika aplikasi.

## 8. Struktur Database

Aplikasi menggunakan database MySQL dengan nama database `data_siswa`.

Database terdiri dari enam tabel utama:

| No. | Nama Tabel | Keterangan |
|---|---|---|
| 1 | `kelas` | Menyimpan data kelas |
| 2 | `mata_pelajaran` | Menyimpan data mata pelajaran dan guru pengampu |
| 3 | `nilai` | Menyimpan data penilaian siswa |
| 4 | `pegawai` | Menyimpan data guru atau pegawai |
| 5 | `siswa` | Menyimpan data siswa |
| 6 | `user` | Menyimpan informasi akun dan tingkat akses pengguna |

### Relasi Data

Hubungan data utama dalam sistem meliputi:

- Tabel `kelas` berhubungan dengan tabel `siswa` melalui `id_kelas`.
- Tabel `pegawai` berhubungan dengan tabel `mata_pelajaran` melalui `nip`.
- Tabel `mata_pelajaran` berhubungan dengan tabel `nilai` melalui `id_pelajaran`.
- Tabel `siswa` berhubungan dengan tabel `nilai` melalui `nis`.

Relasi tersebut digunakan untuk menghubungkan informasi akademik dan penilaian siswa.

## 9. Struktur Direktori

Struktur direktori utama aplikasi adalah sebagai berikut:

```text
data_siswa/
│
├── application/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── views/
│   └── ...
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

- `application/`: Berisi konfigurasi, controller, model, dan view aplikasi.
- `asset/`: Menyimpan file pendukung tampilan aplikasi.
- `db/`: Menyimpan file database pendukung.
- `gambar/`: Menyimpan file gambar yang digunakan aplikasi.
- `system/`: Berisi file inti framework CodeIgniter.
- `user_guide/`: Berisi dokumentasi panduan framework.
- `vendor/`: Berisi library atau dependensi aplikasi.
- `index.php`: File utama untuk menjalankan aplikasi.

## 10. Dokumentasi Tampilan Aplikasi

Berikut beberapa dokumentasi tampilan dari aplikasi Sistem Informasi Penilaian Siswa.

### 10.1 Halaman Login

Halaman login digunakan oleh pengguna untuk masuk ke dalam aplikasi sesuai dengan akun dan hak akses masing-masing.

![Halaman Login](SS/LOGIN.png)

### 10.2 Halaman Dashboard

Halaman dashboard merupakan tampilan utama setelah pengguna berhasil melakukan login.

![Halaman Dashboard](SS/Dahboard.png)

### 10.3 Halaman Guru

Halaman Guru menampilkan informasi dan fitur yang berkaitan dengan pengelolaan data guru.

![Halaman Guru](SS/GURU.png)

### 10.4 Halaman Penilaian

Halaman penilaian digunakan untuk menampilkan dan mengelola data nilai siswa.

![Halaman Penilaian](SS/NILAI.png)

## 11. Panduan Instalasi dan Menjalankan Aplikasi

Untuk menjalankan aplikasi secara lokal, ikuti langkah-langkah berikut.

### 11.1 Persiapan

Pastikan perangkat telah memiliki:
- XAMPP.
- PHP yang kompatibel dengan CodeIgniter 3.
- MySQL atau MariaDB.
- Web browser.

### 11.2 Clone Repository

Buka terminal atau Command Prompt, kemudian jalankan perintah berikut:

```bash
git clone https://github.com/imammularif/data_siswa.git
```

Masuk ke direktori proyek:

```bash
cd data_siswa
```

### 11.3 Menempatkan Folder Aplikasi

Pindahkan folder proyek ke direktori `htdocs` pada instalasi XAMPP.

Contoh lokasi:

```text
C:\xampp\htdocs\data_siswa
```

### 11.4 Membuat Database

1. Jalankan Apache dan MySQL melalui XAMPP Control Panel.
2. Buka phpMyAdmin melalui browser:

   ```text
   http://localhost/phpmyadmin
   ```

3. Buat database dengan nama:

   ```text
   data_siswa
   ```

4. Pilih database tersebut.
5. Import file `data_siswa.sql` yang tersedia pada repository proyek.

### 11.5 Konfigurasi Database

Buka file konfigurasi database:

```text
application/config/database.php
```

Sesuaikan konfigurasi koneksi database dengan lingkungan lokal.

Contoh konfigurasi:

```php
$db['default'] = array(
    'dsn'      => '',
    'hostname' => 'localhost',
    'username' => 'root',
    'password' => '',
    'database' => 'data_siswa',
    'dbdriver' => 'mysqli',
    'dbprefix' => '',
    'pconnect' => FALSE,
    'db_debug' => (ENVIRONMENT !== 'production'),
    'cache_on' => FALSE,
    'cachedir' => '',
    'char_set' => 'utf8',
    'dbcollat' => 'utf8_general_ci',
    'swap_pre' => '',
    'encrypt'  => FALSE,
    'compress' => FALSE,
    'stricton' => FALSE,
    'failover' => array(),
    'save_queries' => TRUE
);
```

Sesuaikan `username`, `password`, dan konfigurasi lainnya dengan pengaturan MySQL pada perangkat masing-masing.

### 11.6 Menjalankan Aplikasi

Setelah konfigurasi selesai, buka browser dan akses:

```text
http://localhost/data_siswa
```

Aplikasi dapat digunakan setelah koneksi database berhasil dan konfigurasi lingkungan lokal telah sesuai.

## 12. Informasi Pengembangan

| Informasi | Keterangan |
|---|---|
| Nama Proyek | Sistem Informasi Penilaian Siswa |
| Jenis Aplikasi | Aplikasi Berbasis Web |
| Institusi | SMK Negeri 1 Godean |
| Framework | CodeIgniter 3.1.11 |
| Bahasa Pemrograman | PHP |
| Database | MySQL |
| Arsitektur | Model-View-Controller (MVC) |
| Kegiatan | Kerja Praktik (KP) |

## 13. Catatan

- Proyek ini merupakan hasil pengembangan aplikasi dalam kegiatan Kerja Praktik (KP).
- Aplikasi dikembangkan untuk mendukung pengelolaan data akademik dan penilaian siswa.
- Untuk menjalankan aplikasi, diperlukan konfigurasi database yang sesuai dengan lingkungan lokal.
- File yang berisi informasi sensitif, seperti username, password, dan kredensial akun, tidak disertakan dalam repository publik.
- Data pribadi siswa dan guru perlu dijaga kerahasiaannya.

---

**Developed as part of the Kerja Praktik (KP) project.**
