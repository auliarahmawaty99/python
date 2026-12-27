---
date: 2026-12-27T16:00:00+07:00
title: "Python – MongoDB"
group: ""
sorts: 1
terms: "programing"
owner: Aulia Rahmawaty
description: "Dokumentasi pengenalan MongoDB pada Python, penggunaan database NoSQL, instalasi driver PyMongo, dan pengujian instalasi."
---

## General
Python dapat digunakan untuk membuat aplikasi yang berhubungan dengan database. Salah satu database yang dapat digunakan adalah MongoDB, yaitu database NoSQL yang menyimpan data dalam bentuk dokumen menyerupai JSON. MongoDB memiliki struktur penyimpanan yang fleksibel sehingga data dapat disimpan tanpa harus menggunakan struktur tabel seperti pada database relasional, misalnya MySQL.

Untuk menghubungkan Python dengan MongoDB, diperlukan sebuah driver atau library bernama PyMongo. PyMongo berfungsi sebagai penghubung agar Python dapat mengakses, mengambil, menambahkan, memperbarui, dan menghapus data pada MongoDB. Sebelum menggunakan PyMongo, pengguna perlu menginstalnya melalui PIP. Setelah instalasi selesai, library dapat diuji dengan mengimpor `pymongo` ke dalam program Python. MongoDB dapat digunakan melalui dua pilihan, yaitu database yang diinstal secara lokal atau layanan cloud seperti MongoDB Atlas.

## Attribute
Beberapa komponen dan istilah yang digunakan dalam penggunaan MongoDB pada Python:
- **MongoDB:** Database NoSQL yang menyimpan data dalam bentuk dokumen.
- **NoSQL:** Jenis database yang tidak menggunakan struktur tabel relasional sebagai penyimpanan utama.
- **PyMongo:** Library atau driver Python untuk menghubungkan aplikasi dengan MongoDB.
- **PIP:** Package installer yang digunakan untuk mengunduh dan memasang library Python.
- **import pymongo:** Perintah untuk mengimpor library PyMongo ke dalam program.
- **MongoClient():** Digunakan untuk membuat koneksi antara Python dan server MongoDB.
- **mongodb://localhost:27017/:** Alamat koneksi MongoDB lokal dengan port default 27017.
- **MongoDB Atlas:** Layanan MongoDB berbasis cloud.
- **server_info():** Digunakan untuk meminta informasi server MongoDB sekaligus menguji koneksi.
- **ping:** Perintah untuk memeriksa apakah server MongoDB dapat merespons permintaan.

## Example
Berikut adalah lima contoh penggunaan MongoDB dan PyMongo pada Python.

### Code Snippet 1 - Mengimpor library PyMongo
Contoh ini digunakan untuk memanggil library PyMongo agar dapat digunakan dalam program Python.

```python
import pymongo
```

**Penjelasan kode:**
- `import` merupakan perintah untuk memanggil library.
- `pymongo` merupakan library yang digunakan untuk menghubungkan Python dengan MongoDB.
- Setelah diimpor, fitur-fitur PyMongo dapat digunakan dalam program.

### Code Snippet 2 - Menginstal PyMongo menggunakan PIP
Contoh ini digunakan untuk menginstal library PyMongo melalui terminal atau command prompt.

```bash
python -m pip install pymongo
```

**Penjelasan kode:**
- `python` digunakan untuk menjalankan perintah melalui Python.
- `-m pip` digunakan untuk menjalankan PIP sebagai modul Python.
- `install` merupakan perintah untuk memasang library.
- `pymongo` merupakan nama library yang akan diinstal.

### Code Snippet 3 - Menguji instalasi PyMongo
Contoh ini digunakan untuk memastikan bahwa library PyMongo sudah terpasang dan dapat dipanggil tanpa kesalahan.

```python
import pymongo

print("PyMongo berhasil diinstal!")
```

**Penjelasan kode:**
- `import pymongo` digunakan untuk memanggil library PyMongo.
- `print()` digunakan untuk menampilkan pesan pada layar.
- Jika program berjalan tanpa error, berarti library berhasil diimpor.

### Code Snippet 4 - Membuat koneksi ke MongoDB lokal
Contoh ini digunakan untuk membuat koneksi antara Python dengan database MongoDB yang berjalan secara lokal.

```python
import pymongo

myclient = pymongo.MongoClient("mongodb://localhost:27017/")

print("Objek koneksi MongoDB berhasil dibuat!")
```

**Penjelasan kode:**
- `import pymongo` digunakan untuk memanggil library PyMongo.
- `MongoClient()` digunakan untuk membuat objek koneksi ke server MongoDB.
- `localhost` menunjukkan bahwa MongoDB berjalan pada komputer sendiri.
- `27017` merupakan port default MongoDB.
- `myclient` digunakan untuk menyimpan objek koneksi MongoDB.
- `print()` menampilkan pesan bahwa objek koneksi berhasil dibuat.

**Catatan:** Pembuatan objek `MongoClient()` tidak selalu langsung menguji apakah server MongoDB aktif karena PyMongo menggunakan koneksi secara otomatis saat diperlukan (*lazy connection*). Oleh karena itu, koneksi perlu diuji menggunakan perintah seperti `ping`.

### Code Snippet 5 - Menguji koneksi MongoDB
Contoh ini digunakan untuk memastikan bahwa Python dapat berkomunikasi dengan server MongoDB menggunakan perintah `ping`.

```python
import pymongo

myclient = pymongo.MongoClient("mongodb://localhost:27017/")

myclient.admin.command("ping")

print("Koneksi MongoDB berhasil!")
```

**Penjelasan kode:**
- `import pymongo` digunakan untuk memanggil library PyMongo.
- `MongoClient()` digunakan untuk membuat objek koneksi ke MongoDB lokal.
- `myclient` digunakan untuk menyimpan koneksi MongoDB.
- `admin.command("ping")` digunakan untuk mengirim perintah ping ke server MongoDB guna memastikan server dapat merespons permintaan.
- Jika server berhasil merespons, program akan melanjutkan ke perintah berikutnya.
- `print()` menampilkan pesan bahwa koneksi MongoDB berhasil.
- Jika server tidak aktif atau tidak dapat diakses, program akan menghasilkan error ketika menjalankan perintah `ping`.

## Security and Privacy
Penggunaan MongoDB perlu memperhatikan keamanan dan perlindungan data yang tersimpan di dalam database. Beberapa hal yang perlu diperhatikan:
- Gunakan username dan password untuk melindungi akses database.
- Hindari membagikan informasi koneksi database kepada orang lain.
- Gunakan pengaturan hak akses agar pengguna hanya dapat mengakses data sesuai kebutuhannya.
- Pada MongoDB Atlas, atur akses jaringan dan autentikasi untuk melindungi database berbasis cloud.
- Hindari menyimpan password database secara langsung di dalam kode program yang dibagikan secara publik.

## Technical Summary
MongoDB merupakan database NoSQL yang dapat diakses menggunakan Python melalui library PyMongo. Beberapa hal teknis yang perlu diketahui:
- Bahasa pemrograman: Python.
- Database: MongoDB.
- Jenis database: NoSQL.
- Driver: PyMongo.
- Package installer: PIP.
- Perintah instalasi: `python -m pip install pymongo`.
- Perintah import: `import pymongo`.
- Objek koneksi: `MongoClient()`.
- Pengujian koneksi: `myclient.admin.command("ping")`.
- Port default MongoDB lokal: 27017.

Contoh dasar koneksi:

```python
import pymongo

myclient = pymongo.MongoClient("mongodb://localhost:27017/")

myclient.admin.command("ping")

print("Koneksi MongoDB berhasil!")
```

Kode tersebut digunakan untuk menghubungkan Python dengan MongoDB sekaligus menguji apakah server dapat merespons permintaan.

## Specifications
Spesifikasi penggunaan MongoDB pada Python:
- Bahasa pemrograman: Python.
- Sistem database: MongoDB.
- Jenis database: NoSQL.
- Library penghubung: PyMongo.
- Pengelola paket: PIP.
- Format penyimpanan: BSON (Binary JSON), dengan representasi dokumen yang menyerupai JSON.
- Alamat koneksi lokal: `mongodb://localhost:27017/`.
- Port default: 27017.
- Layanan cloud: MongoDB Atlas.

## Compatibility
| Teknologi | Keterangan |
|---|---|
| Python | Bahasa pemrograman untuk membuat aplikasi database. |
| MongoDB | Database NoSQL untuk menyimpan data berbentuk dokumen. |
| PyMongo | Driver untuk menghubungkan Python dengan MongoDB. |
| PIP | Digunakan untuk menginstal PyMongo. |
| MongoDB Atlas | Layanan MongoDB berbasis cloud. |
| Command Prompt / Terminal | Digunakan untuk menjalankan perintah instalasi PyMongo. |

## Reference
W3Schools. (n.d.). *Python MongoDB*. Retrieved December 27, 2026, from https://www.w3schools.com/python/python_mongodb_get_started.asp

MongoDB, Inc. (n.d.). *MongoDB Documentation*. https://www.mongodb.com/docs/
