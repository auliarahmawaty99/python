---
date: 2026-12-27T16:00:00+07:00
title: "Python - MySQL Limit"
group: ""
sorts: 1
terms: "programing"
owner: Aulia Rahmawaty
description: "Dokumentasi penggunaan LIMIT dan OFFSET pada Python MySQL untuk membatasi jumlah record yang ditampilkan dari tabel."
---

## General
MySQL menyediakan perintah LIMIT untuk membatasi juumlah record atau baris data yang ditampilkan dari hasil query. Perintah ini berguna ketika pengguna hanya ingin mengambil beberapa data tanpa harus menampilkan seluruh isi tabel. Selain LIMIT, MySQL juga menyediakan keyword OFFSET untuk menentukan posisi awal pengambilan data. Dengan menggunakan LIMIT dan OFFSET secara bersamaan, pengguna dapat menentukan jumlah data sekaligus dari posisi mana data tersebut mulai ditampilkan. Contohnya, LIMIT 5 digunakan untuk mengambil maksimal 5 record pertama, sedangkan LIMIT 5 OFFSET 2 digunakan untuk mengambil 5 record setelah melewati 2 record pertama.

## Attribute
Beberapa perintah dan metode yang digunakan dalam pembatasan data pada MySQL:                        
- SELECT : Digunakan untuk mengambil data dari tabel.                              
- LIMIT : Digunakan untuk membatasi jumlah record yang ditampilkan.     
- OFFSET : Digunakan untuk menentukan jumlah record yang dilewati sebelum pengambilan data dimulai.                          
- execute() : Digunakan untuk menjalankan perintah SQL melalui Python.                   
- fetchall() : Digunakan untuk mengambil seluruh record dari hasil query.                     
- for : Digunakan untuk melakukan perulangan pada setiap record hasil pencarian.        
- print() : Digunakan untuk menampilkan hasil data ke layar.

## Example
Berikut adalah lima contoh penggunaan LIMIT dan OFFSET pada Python MySQL.

### Code Snippet 1 - Menampilkan 5 data pertama
Contoh ini digunakan untuk mengambil 5 record pertama dari tabel customers.

python
import mysql.connector

mydb = mysql.connector.connect(
    host="localhost",
    user="yourusername",
    password="yourpassword",
    database="mydatabase"
)

mycursor = mydb.cursor()

mycursor.execute("SELECT * FROM customers LIMIT 5")

myresult = mycursor.fetchall()

for x in myresult:
    print(x)


**Penjelasan kode:**          
- mysql.connector.connect() digunakan untuk menghubungkan Python dengan database MySQL.  
- mydb.cursor() digunakan untuk membuat cursor.                 
-  SELECT * FROM customers` digunakan untuk mengambil seluruh kolom dari tabel customers.                          
- LIMIT 5 membatasi hasil menjadi maksimal 5 record.                                     
- fetchall() mengambil seluruh hasil query.                                      
- print(x) menampilkan setiap record ke layar.

### Code Snippet 2 - Menampilkan 3 data pertama
Contoh ini digunakan untuk mengambil maksimal 3 record pertama dari tabel customers.

python
mycursor.execute("SELECT * FROM customers LIMIT 3")

myresult = mycursor.fetchall()

for x in myresult:
    print(x)


**Penjelasan kode:**          
- SELECT * digunakan untuk mengambil seluruh kolom dalam tabel.              
- LIMIT 3 membatasi hasil menjadi maksimal 3 record.                                    
- fetchall() mengambil hasil query.       
- for digunakan untuk menampilkan setiap record.

### Code Snippet 3 - Menampilkan 5 data mulai dari posisi ketiga
Contoh ini menggunakan OFFSET untuk melewati 2 record pertama, kemudian mengambil 5 record berikutnya.

python
mycursor.execute("SELECT * FROM customers LIMIT 5 OFFSET 2")

myresult = mycursor.fetchall()

for x in myresult:
    print(x)


**Penjelasan kode:**          
- LIMIT 5 menentukan jumlah maksimal record yang akan ditampilkan.                
- OFFSET 2 digunakan untuk melewati 2 record pertama.                                 
- Pengambilan data dimulai dari record ketiga.  
- fetchall() mengambil hasil query.       
- print(x) menampilkan setiap record.

### Code Snippet 4 - Menampilkan 4 data mulai dari posisi keenam
Contoh ini digunakan untuk melewati 5 record pertama dan mengambil maksimal 4 record berikutnya.

python
mycursor.execute("SELECT * FROM customers LIMIT 4 OFFSET 5")

myresult = mycursor.fetchall()

for x in myresult:
    print(x)


**Penjelasan kode:**          
- LIMIT 4 membatasi hasil menjadi maksimal 4 record.                                    
- OFFSET 5 digunakan untuk melewati 5 record pertama.                                
- Pengambilan data dimulai dari record keenam.                                  
- fetchall() mengambil seluruh hasil query yang sesuai.

### Code Snippet 5 - Menampilkan 2 data mulai dari posisi keempat
Contoh ini digunakan untuk melewati 3 record pertama dan mengambil maksimal 2 record berikutnya.

python
mycursor.execute("SELECT * FROM customers LIMIT 2 OFFSET 3")

myresult = mycursor.fetchall()

for x in myresult:
    print(x)


**Penjelasan kode:**
- LIMIT 2 menentukan jumlah maksimal data yang ditampilkan, yaitu 2 record.                                    
- OFFSET 3 digunakan untuk melewati 3 record pertama.                                
- Pengambilan data dimulai dari record keempat.                               
- fetchall() mengambil hasil query.       
- print(x) menampilkan setiap record ke layar.

## Security and Privacy
Penggunaan LIMIT dan OFFSET membantu membatasi jumlah data yang diambil dari database sehingga pengguna tidak perlu menampilkan seluruh record sekaligus. Namun, pembatasan jumlah data bukan merupakan pengaturan keamanan database. Informasi sensitif tetap harus dilindungi menggunakan pengaturan hak akses dan autentikasi database. Jika nilai LIMIT atau OFFSET berasal dari input pengguna, pastikan nilainya divalidasi sebagai bilangan bulat yang sesuai agar tidak terjadi kesalahan dalam query.

## Technical Summary
Perintah LIMIT dan OFFSET merupakan bagian dari operasi pengambilan data menggunakan SQL.
Beberapa hal teknis yang perlu diketahui:                   
-  Bahasa pemrograman: Python.                                   
- Database: MySQL.             
- Library: mysql.connector.         
- Perintah SQL: SELECT.                              
- LIMIT: Menentukan jumlah maksimal record yang diambil.                        
- OFFSET: Menentukan jumlah record yang dilewati.                                 -
- execute(): Menjalankan query SQL.     
- fetchall(): Mengambil seluruh hasil query.

Contoh struktur dasar:
python
mycursor.execute("SELECT * FROM customers LIMIT 5 OFFSET 2")

myresult = mycursor.fetchall()


Kode tersebut mengambil maksimal 5 record setelah melewati 2 record pertama.

## Specifications
Spesifikasi penggunaan LIMIT dan OFFSET:       
- Bahasa pemrograman: Python.                                  
- Sistem database: MySQL.                                    
-  Library: MySQL Connector/Python.             
- Jenis operasi: Data Query.                                     
- Fungsi utama: Membatasi jumlah record yang dikembalikan.             
- Parameter LIMIT: Jumlah maksimal record.  
- Parameter OFFSET: Jumlah record yang dilewati.                                 
- Metode pengambilan hasil: fetchall().

## Compatibility
| Teknologi | Keterangan |
|---|---|
| Python | Digunakan sebagai bahasa pemrograman. |
| MySQL | Digunakan sebagai sistem database. |
| MySQL Connector/Python | Library untuk menghubungkan Python dengan MySQL. |
| SQL | Bahasa untuk mengambil dan mengelola data database. |
| SELECT | Digunakan untuk mengambil data dari tabel. |
| LIMIT | Digunakan untuk membatasi jumlah record. |
| OFFSET | Digunakan untuk melewati sejumlah record sebelum mengambil data. |

## Reference
W3Schools. (n.d.). Python MySQL Limit. Retrieved December 27, 2026, from https://www.w3schools.com/python/python_mysql_limit.asp
