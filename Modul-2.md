LAPORAN WORKSHOP ADMINISTRASI JARINGAN
# DOCKER SERVICE MOUNT
![](asset/logo.png)
Disusun Oleh:
Kelompok	: 4
Modul	: 2 (dua)

**Dosen Pengampu:**
Dr. Ferry Astika Saputra, S.T., M.Sc.
**PROGRAM STUDI D4 TEKNIK INFORMATIKA**
**DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER**
**POLITEKNIK ELEKTRONIKA NEGERI SURABAYA**
**2026**

# Jawaban Pre-Lab
- Apa perbedaan default bridge dan user-defined bridge network?
Default bridge dibuat otomatis oleh Docker tetapi tidak mendukung DNS antar container. User-defined bridge dibuat manual dan mendukung komunikasi antar container menggunakan nama container.
- Kapan menggunakan Volume vs Bind Mount vs tmpfs?
Volume digunakan untuk data persisten production. Bind mount digunakan saat development agar file host langsung sinkron dengan container. tmpfs digunakan untuk data sementara di memory yang tidak perlu disimpan ke disk.
- Apa yang terjadi pada named volume saat docker compose down? Bagaimana jika pakai flag -v?
docker compose down tidak menghapus named volume sehingga data tetap ada. Jika menggunakan flag -v, maka volume ikut dihapus dan data hilang.
- Apa fungsi depends_on dan healthcheck di docker-compose.yml?
depends_on mengatur urutan startup service. healthcheck digunakan untuk memeriksa apakah service benar-benar siap digunakan.
- Mengapa user-defined bridge bisa DNS resolve nama container, sedangkan default bridge tidak?
Karena user-defined bridge memiliki embedded DNS server Docker sehingga container dapat saling mengenali menggunakan nama container.

# Screenshot Wajib
## docker network ls
![](asset/modul-2/1.png)
## ping antar Container by Nama
![](asset/modul-2/2-1.png)
Agar berhasil, buat network, lalu jalankan ulang container di network tersebut
![](asset/modul-2/2-2.png)
## docker volume ls + inspect
![](asset/modul-2/3.png)
## Volume Sharing antar Container
![](asset/modul-2/4.png)
## Bind Mount Live-Reload (Sebelum atau Sesudah Edit)
Sebelum edit
![](asset/modul-2/5-1.png)
Setelah edit
![](asset/modul-2/5-2.png)
## tmpfs inspect
![](asset/modul-2/6.png)
## docker compose ps
![](asset/modul-2/7.png)
## Browser Halaman Web
![](asset/modul-2/8.png)
## curl /api/health Response
![](asset/modul-2/9.png)
## docker compose down
![](asset/modul-2/10.png)

# Pertanyaan Post-Lab
- Jalankan docker network inspect lab-frontend. Sebutkan container dan IP masing-masing.
![](asset/modul-2/post-1.png)
  - Container yang terhubung pada network compose-app_frontend adalah:
    - lab-web = IP: 172.18.0.3/16
    - lab-app = IP: 172.18.0.2/16
  - Container lab-db tidak termasuk karena hanya berada pada network compose-app_backend
- Hapus container lab-app lalu docker compose up -d lagi. Apakah data PostgreSQL masih ada? Mengapa?
![](asset/modul-2/post-2.png)
![](asset/modul-2/post-2-2.png)
  - Data masih ada
  - Karena data database tidak disimpan di dalam container, melainkan pada Docker Volume (pg-data) yang didefinisikan pada docker-compose.yml. Sehingga data tidak ikut terhapus saat container dihapus dan masih bisa digunakan kembali saat container baru dibuat
- Tunjukkan perbedaan output docker inspect untuk mount type volume vs bind.
![](asset/modul-2/post-3-1.png)
![](asset/modul-2/post-3-2.png)
- Jelaskan alur request dari browser → nginx → Flask → PostgreSQL.
  - Browser → Nginx
    - User membuka: http://localhost:8080
    - Request masuk ke container: lab-web (Nginx) dan Port mapping: 8080 → 80
  - Nginx → Flask (Reverse Proxy)
    - Di nginx.conf:
location /api/ { proxy_pass http://app:5000; }
    - Artinya: request /api/... diteruskan ke http://app:5000
    - app = nama container Flask (DNS Docker)
  - Flask → PostgreSQL
    - Di app.py:
conn = psycopg2.connect( host="db", dbname="labdb", user="labuser", password="labpass123" )
    - Flask connect ke: db (container PostgreSQL)
    - Query: SELECT version();
  - Response balik
    - PostgreSQL → Flask → Nginx → Browser
    - Output JSON:
{ "status": "ok", "db_status": "connected" }
![](asset/modul-2/post-4.png)
- Bandingkan ukuran image yang digunakan stack ini. Mana terbesar dan mengapa?
![](asset/modul-2/post-5.png)
  - Terbesar: postgres:16-alpine (395 MB)
    - Database engine lengkap (PostgreSQL)
    - Berisi: query engine, storage engine, indexing dan replication tools
  - Flask app (compose-app-app) (227 MB)
    - Base image: Python (python:3.11-slim)
    - Tambahan: Flask dan psycopg2
    - layer build dari Dockerfile
  - nginx:alpine (93.5 MB)
    - Hanya web server
    - tidak ada runtime besar
    - minimal dependency