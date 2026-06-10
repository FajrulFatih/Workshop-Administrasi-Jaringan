LAPORAN WORKSHOP ADMINISTRASI JARINGAN
# DATABASE POSTGRESQL
![](asset/logo.png)
Disusun Oleh:
Kelompok	: B4
Modul	: 4 (empat)

**Dosen Pengampu:**
Dr. Ferry Astika Saputra, S.T., M.Sc.
**PROGRAM STUDI D4 TEKNIK INFORMATIKA**
**DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER**
**POLITEKNIK ELEKTRONIKA NEGERI SURABAYA**
**2026**

# Jawaban Pre-Lab
- Apa fungsi file/folder /docker-entrypoint-initdb.d/ di image PostgreSQL?
Folder tersebut digunakan untuk menjalankan script SQL atau shell otomatis saat PostgreSQL pertama kali dibuat.
- Mengapa POSTGRES_PASSWORD wajib diset? Apa risikonya jika tidak ada password?
Password wajib diset untuk keamanan akses database. Tanpa password, database rentan diakses pihak tidak berwenang.
- Jelaskan perbedaan antara pg_dump format custom (-Fc) dan format SQL plain text.
Format custom bersifat binary, mendukung kompresi dan restore selektif. SQL plain text menghasilkan file SQL biasa yang dapat dibaca manusia.
- Apa itu shared_buffers dan mengapa perlu disesuaikan untuk container?
shared_buffers adalah memory cache PostgreSQL untuk menyimpan data yang sering diakses. Nilainya perlu disesuaikan agar penggunaan RAM container tidak berlebihan.
- Mengapa data PostgreSQL harus disimpan di Docker Volume, bukan di container layer?
Karena container bersifat ephemeral. Jika container dihapus, data di layer container akan hilang, sedangkan volume bersifat persisten.

# Screenshot Wajib
## docker compose ps — db dan pgadmin running + healthy
![](asset/modul-4/1.png)
## psql connect + \dt app.* — list tabel
![](asset/modul-4/2-1.png)
![](asset/modul-4/2-2.png)
## SELECT * FROM app.mahasiswa — data sample
![](asset/modul-4/3.png)
## Query JOIN nilai — output tabel gabungan
![](asset/modul-4/4-1.png)
![](asset/modul-4/4-2.png)
## pgAdmin4 login + server connection
![](asset/modul-4/5.png)
## pgAdmin4 — tabel view/edit data
![](asset/modul-4/6.png)
## pg_dump output — backup file terbuat
![](asset/modul-4/7.png)
## pg_restore + SELECT — data berhasil di-restore
![](asset/modul-4/8.png)
## pg_stat_activity — koneksi aktif
![](asset/modul-4/9.png)
## PostgreSQL log — isi log file
![](asset/modul-4/10-1.png)
![](asset/modul-4/10-2.png)

# Pertanyaan Post-Lab
- Jalankan docker compose down lalu docker compose up -d. Apakah data mahasiswa masih ada? Buktikan.
**Data mahasiswa masih ada**
Perintah docker compose down secara default hanya menghapus container dan network, tetapi tidak menghapus Docker Volume yang didefinisikan di docker-compose.yml. Volume pg-data yang menyimpan data PostgreSQL (/var/lib/postgresql/data) tetap tersimpan di host.
Langkah pembuktian:
- Jalankan docker compose down
- Jalankan docker compose up -d
- Koneksi ke database dengan docker exec -it postgres-db psql -U labuser -d labdb
- Jalankan query: SELECT * FROM app.mahasiswa;
- Hasil: data mahasiswa (Ahmad Fauzi, Budi Santoso, Citra Dewi, dll.) masih ditampilkan lengkap
Hal ini terjadi karena volume pg-data bertipe named volume yang managed oleh Docker dan persist di /var/lib/docker/volumes/pg-data/_data di host filesystem.
- Jalankan docker compose down -v lalu docker compose up -d. Apa yang terjadi? Apakah init script dijalankan ulang?
**Data akan hilang dan init script dijalankan ulang.**
Perintah docker compose down -v menghapus container, network, dan semua named volume yang didefinisikan di docker-compose.yml (termasuk pg-data, pg-logs, dan pgadmin-data).
Ketika docker compose up -d dijalankan kembali:
- Volume pg-data dibuat baru (kosong)
- Container PostgreSQL mendeteksi bahwa data directory masih kosong
- Entrypoint script menjalankan initdb untuk inisialisasi database baru
- Semua file .sql dan .sh di /docker-entrypoint-initdb.d/ dieksekusi ulang
- Schema app, tabel mahasiswa, matakuliah, nilai, activity_log dibuat kembali
- Data sample di-insert kembali ke tabel
Init script dijalankan ulang karena kondisi inisialisasi (PGDATA kosong) terpenuhi. Ini merupakan perilaku yang diharapkan dan sangat berguna untuk environment development dan testing.
- Bandingkan ukuran file backup format custom vs SQL. Mana yang lebih kecil dan mengapa?
**Format custom (-Fc) lebih kecil daripada format SQL plain text.**
- Kompresi bawaan: Format custom menggunakan algoritma kompresi internal PostgreSQL yang mengkompresi data sebelum disimpan ke disk. Format SQL plain text tidak memiliki kompresi bawaan.
- Format binary: Format custom menyimpan data dalam representasi binary yang lebih efisien daripada teks. Misalnya, integer disimpan sebagai 4 byte binary, bukan sebagai string karakter.
- Tanpa statement SQL: Format SQL plain text berisi perintah SQL lengkap (CREATE TABLE, INSERT INTO, dll.) yang memerlukan banyak karakter teks. Format custom hanya menyimpan data mentah tanpa sintaks SQL.
- Metadata terpisah: Format custom memisahkan metadata (schema definition) dari data, sehingga tidak ada redundansi. Format SQL mengulang informasi tipe data di setiap baris INSERT.
- Buat query yang menampilkan mahasiswa yang belum memiliki nilai di semester apapun.
SELECT m.id, m.nrp, m.nama, m.kelas, m.kelompok
FROM app.mahasiswa m
LEFT JOIN app.nilai n ON m.id = n.mahasiswa_id
WHERE n.mahasiswa_id IS NULL;
- Jelaskan peran user app_reader yang dibuat di init script. Apa bedanya dengan labuser?

| Aspek | labuser | app_reader |
| --- | --- | --- |
| Tipe user | Superuser / Owner database | Regular user dengan hak terbatas |
| Dibuat oleh | Environment variable POSTGRES_USER | Init script (CREATE USER) |
| Hak akses schema | Full access ke semua schema | Hanya USAGE pada schema app |
| Hak akses tabel | Full CRUD (CREATE, READ, UPDATE, DELETE) | Hanya SELECT (read-only) |
| Tujuan | Administrasi database, development, deployment | Aplikasi production yang hanya membaca data |
| Keamanan | Berisiko tinggi jika credential bocor | Berisiko rendah — tidak bisa menghapus atau mengubah data |