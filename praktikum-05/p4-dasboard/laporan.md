# Laporan Praktikum Pertemuan 5 — Pemrograman Web 1 
Nama  : Amanda Casqia
NIM   : 2510010398
Kelas : 3B TI REG PAGI BJB

## Percobaan 1 — Box Model 
### Tabel Pengamatan 3.3

| No | Kondisi      | Lebar Kotak A (px) | Lebar Kotak B (px) |
|----|--------------|--------------------|--------------------|
| 1  | padding 20px |350                 |300                 |
| 2  | padding 40px |390                 |300                 |

| No | Kondisi                 | Jarak judul-paragraf (px) |
|----|-------------------------|---------------------------|
| 3  | Block biasa             |30                         |
| 4  | Di dalam flex column    |50                         |

| No | Kondisi .menu a     | Latar menimpa teks lain? (ya/tidak)|
|----|---------------------|------------------------------------|
| 5  | inline (bawaan)     |ya                                  |
| 6  | inline-block        |tidak                               |
## Percobaan 2 — Flexbox Lab 
### Tabel Pengamatan 4.3

| No | Properti dan nilai                               | Pengamatan (tulis dengan kalimat Anda sendiri)                                                                |
|----|--------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| 1  | display: flex                                    | Item berubah posisi dari atas ke samping.                                                                     |
| 2  | justify-content: space-between                   | Semua item berada di tengah dengan jarak yang sama.                                                           |
| 2  | justify-content: space-evenly                    | Jarak antara item dan tepi kiri-kanan terlihat seimbang.                                                      |
| 3  | align-items: stretch vs center                   | Item berada di tengah secara vertikal.                                                                        |
| 4  | flex-direction: column + justify-content: center | Item tersusun rapi dan posisinya tetap sejajar.                                                               |
| 5  | 8 item x 200 px, nowrap vs wrap                  | Saat ukuran item diperkecil, item tetap berada di posisi semula.                                              |
| 6  | .b { flex-grow: 1 }                              | Item B melebar hingga memenuhi ruang yang kosong.                                                             |
| 7  | Lebar A / B / C (px)                             | Lebar item A = 200px, B = 300px, dan C = 400px.                                                               |
| 8  | .c { order: -1 }                                 | Item C berpindah ke posisi paling kiri.                                                                       |
| 9  | .c { margin-left: auto }                         | Item C menempel di sisi kanan wadah.                                                                          |
| 10 | gap: 24px                                        | Terbentuk jarak pemisah sebesar 24px secara konsisten di antara item.                                         |
## Percobaan 3 — Positioning 
### Tabel Pengamatan 5.3

| No  | Eksperimen                                 | Pengamatan                                                                                                                                                                                           |
|-----|--------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1   | Header sticky saat digulir                 | Header tetap berada di bagian atas layar saat halaman digulir karena menggunakan position: sticky dan top: 0.                                                                                        |
| 2a  | Header fixed tanpa padding-top body        | Header akan tertutup atau tertimpa jika ada elemen lain dengan posisi lapisan lebih tinggi.                                                                                                          |
| 2b  | Header fixed dengan padding-top 64px       | Konten halaman bergeser ke bawah sejauh 64px agar tidak tertutup oleh header.                                                                                                                        |
| 3   | .notif tanpa position: relative            | Badge "3" menempel pada tombol lonceng karena menggunakan position: relative dan position: absolute.                                                                                                 |
| 4   | .lapis-1 z-index 3, lalu lapis-2 z-index 5 | Urutan lapisan diatur menggunakan z-index, sehingga elemen dengan nilai lebih tinggi akan tampil di depan.                                                                                           |
| 5   | Header z-index 1                           | Tombol dengan posisi fixed tetap berada di pojok kanan bawah layar meskipun halaman digulir.                                                                                                         |
| 6   | Tombol Bantuan di layar 375 px             | Tombol bantuan dengan posisi `fixed` akan tetap konsisten menempel melayang di pojok kanan bawah jendela browser meskipun layar dipersempit atau digulir.                                            |
## Percobaan 4 — Dashboard 
![Desktop 1366 px](p4-dashboard/desktop.png) 
![Mobile 375 px](p4-dashboard/mobile.png) 
 
## Jawaban Pertanyaan Analisis 
1. Karena aturan ini membuat ukuran elemen lebih mudah diatur. Padding dan border sudah termasuk dalam ukuran lebar dan tinggi, sehingga elemen tidak menjadi lebih besar dari ukuran yang ditentukan.

2. Karena flex-direction: column mengubah arah utama (main axis) menjadi vertikal. Dengan justify-content: center, semua item berkumpul di bagian tengah secara vertikal.

3. Lebar container adalah 1000 px dan lebar A adalah 200 px. Sisa ruang 800 px dibagi dengan perbandingan 1:2, sehingga B mendapat sekitar 266,67 px dan C sekitar 533,33 px. Jika B menggunakan flex: 1 1 auto, pembagian ruang juga mempertimbangkan ukuran awal konten B.

4. Karena badge menggunakan position: absolute dan header menggunakan position: relative. Jadi, posisi badge mengikuti header sebagai tempat acuannya, bukan mengikuti halaman.

5. Sticky membuat navbar menempel di atas ketika halaman digulir, tetapi tetap mengikuti posisi awalnya. Sedangkan fixed membuat navbar selalu berada di posisi yang sama pada layar. Saya memilih sticky karena lebih cocok untuk navbar dashboard dan tidak mengganggu alur halaman.

6. flex: 1 membuat wrapper mengisi ruang kosong yang tersedia sehingga footer terdorong ke bagian bawah halaman. Jika dihapus, wrapper tidak lagi mengisi sisa ruang dan footer bisa naik ke tengah halaman.
 
## Kesimpulan 
Dari praktikum ini, saya belajar tentang Box Model, Flexbox, dan Positioning untuk mengatur tampilan halaman web agar lebih rapi dan responsif. Saya juga belajar membuat dashboard menggunakan HTML dan CSS, mulai dari navbar, sidebar, kartu statistik, hingga tabel jadwal kuliah.
Kendala yang saya hadapi adalah saat mengatur posisi beberapa elemen, terutama menu Pengaturan agar berada di bagian bawah sidebar, serta saat memasukkan foto profil agar tampil dengan benar. Namun, setelah mencoba memperbaiki kode dan mengecek kembali hasilnya di browser, kendala tersebut akhirnya bisa diatasi.
Secara keseluruhan, praktikum ini membantu saya lebih memahami cara mengatur tata letak dan membuat tampilan website yang lebih baik.