# Laporan Praktikum Pertemuan 10 — Pemrograman Web 1 
 
Nama  : Amanda Casqia
NIM   : 2510010398
Kelas : 3B TI REG BJB

## Percobaan 1 — Navbar Lab 

| No | Eksperimen                                                   | Pengamatan                                                                                                                                                                        |
|----|--------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1  | Class `#menuLab` dan nilai `aria-expanded` saat menu terbuka | Ketika menu dibuka, class berubah menjadi `show` dan nilai `aria-expanded` menjadi `true`, yang menandakan menu sedang terbuka.                                                   |
| 2  | Hamburger di 1000 px dengan `navbar-expand-lg`               | Pada lebar layar 1000 px, navbar masih berbentuk hamburger karena belum mencapai breakpoint `lg`.                                                                                 |
| 3  | Perilaku di 800 px (`-md`), tanpa sufiks, tanpa class expand | Navbar menyesuaikan pengaturan breakpoint. Pada lebar 800 px, menu masih dapat ditampilkan dalam bentuk hamburger dan dibuka melalui tombol toggle.                               |
| 4  | `data-bs-target` salah ketik                                 | Menu tidak dapat terbuka karena atribut target tidak sesuai dengan ID elemen navbar yang dituju.                                                                                  |
| 5  | Tanpa JS bundle                                              | Tombol hamburger tidak berfungsi karena JavaScript Bootstrap tidak dimuat, sehingga fitur buka dan tutup menu tidak berjalan.                                                     | 
| 6  | `bg-dark` tanpa dan dengan `data-bs-theme="dark"`            | `bg-dark` mengubah warna latar belakang menjadi gelap, sedangkan `data-bs-theme="dark"` mengatur tema gelap pada komponen, termasuk warna teks.                                   |
| 7  | `sticky-top` vs `fixed-top`                                  | `sticky-top` membuat elemen menempel di bagian atas ketika halaman digulir, sedangkan `fixed-top` membuat elemen selalu berada di bagian atas layar tanpa mengikuti alur halaman. |

## Percobaan 2 — Buttons & Badges 

| No | Eksperimen                                                | Pengamatan                                                                                                                                                                                       |
|----|-----------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1  | Kelompok Bata – Simpan di 375 px dan 1000 px              | Pada lebar 375 px, tombol tersusun bertumpuk dan memenuhi lebar layar. Pada 1000 px, tombol tersusun sejajar dan berada di sisi kanan.                                                           |
| 2  | Elemen nonaktif yang masih bisa difokus dengan Tab        | Elemen link yang diberi class `disabled` masih dapat terfokus menggunakan tombol Tab karena hanya tampil dalam keadaan nonaktif secara visual.                                                   |  
| 3  | Kontras `text-bg-warning` vs `bg-warning`                 | `text-bg-warning` memberikan warna teks yang menyesuaikan dengan warna latar, sedangkan `bg-warning` hanya mengubah warna latar tanpa mengatur warna teks.                                       |
| 4  | Nama tombol Notifikasi dengan dan tanpa `visually-hidden` | Dengan `visually-hidden`, teks notifikasi tidak terlihat secara langsung tetapi tetap terbaca oleh pembaca layar. Tanpa `visually-hidden`, teks notifikasi terlihat secara langsung pada tombol. |


## Percobaan 3 — Tipografi

| Class lama                     | Utilitas pengganti (isi)                                      | Tampilan sama? (ya/tidak)               |
|--------------------------------|---------------------------------------------------------------|-----------------------------------------| 
| `.judul-besar`                 | `display-5 text-center`                                       | Ya                                      |
| `.pembuka`                     | `lead text-body-secondary text-center`                        | Ya                                      |
| `.label`                       | `text-uppercase fw-bold`                                      | Ya                                      |
| `.catatan`                     | `small fst-italic`                                            | Ya                                      |
| `.nim`                         | `font-monospace`                                              | Ya                                      |
| Temuan Lighthouse untuk `<h4>` | Struktur heading diperbaiki dengan urutan heading yang sesuai | Ya, setelah struktur heading diperbaiki |

## Jawaban Pertanyaan Analisis 
1. Berdasarkan Percobaan 1 langkah 1, jelaskan apa yang dilakukan JavaScript Bootstrap terhadap DOM saat hamburger diklik. Kaitkan dengan materi manipulasi DOM pertemuan 6.
Saat tombol hamburger diklik, JavaScript Bootstrap memanipulasi DOM dengan mengubah kondisi navbar, seperti menambahkan atau menghapus class show sehingga menu dapat terbuka dan tertutup. Hal ini berkaitan dengan materi manipulasi DOM pertemuan 6, yaitu mengubah elemen HTML melalui JavaScript tanpa harus mengubah struktur HTML secara langsung.
2. Mengapa pada Percobaan 1 langkah 5 tampilan navbar tetap ada tetapi interaksinya hilang?
Karena HTML dan CSS tetap dimuat oleh browser sehingga navbar masih terlihat. Namun, JavaScript Bootstrap tidak dimuat, sehingga fungsi interaktif seperti membuka dan menutup menu hamburger tidak dapat berjalan.
3. Dari Percobaan 2, mengapa tautan dengan class disabled yang masih memiliki href dianggap tidak aman?
Karena atribut href masih membuat tautan dapat diklik dan diakses, meskipun sudah diberi class disabled. Class tersebut hanya mengubah tampilan dan tidak benar-benar menonaktifkan fungsi tautan, sehingga pengguna masih bisa mengakses tujuan link.
4. Sebutkan dua alasan <h2 class="h5"> lebih baik daripada <h5> untuk judul panel dashboard.
Pertama, <h2 class="h5"> tetap memiliki struktur heading tingkat dua yang sesuai dengan hierarki dokumen sehingga lebih baik untuk aksesibilitas. Kedua, class h5 membuat ukuran teks terlihat lebih kecil seperti heading tingkat lima tanpa mengubah struktur heading yang sebenarnya.
5. Berapa skor Lighthouse Accessibility dashboard Anda? Temuan apa yang Anda perbaiki?
Skor Lighthouse Accessibility dapat diketahui melalui hasil pengujian pada browser masing-masing. Temuan yang diperbaiki adalah struktur heading agar urutannya lebih sesuai, sehingga halaman lebih mudah dipahami oleh pengguna dan teknologi pembaca layar.

## Kesimpulan 
Pada praktikum pertemuan 10, saya mempelajari penggunaan Bootstrap dalam mengatur navbar, tombol dan badge, serta tipografi pada halaman web. Navbar digunakan untuk membuat menu navigasi yang responsif dan memiliki fungsi interaktif, tombol dan badge digunakan untuk memberikan aksi serta informasi status, sedangkan tipografi membantu mengatur ukuran, warna, dan struktur teks agar lebih rapi. Penggunaan class Bootstrap dapat mempermudah proses pengembangan website tanpa harus menulis banyak CSS secara manual. Selain itu, penerapan struktur HTML dan atribut yang tepat juga penting untuk menjaga aksesibilitas dan kenyamanan pengguna. Dengan praktikum ini, saya menjadi lebih memahami cara membuat tampilan website yang rapi, responsif, fungsional, dan mudah digunakan.