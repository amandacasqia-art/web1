A. Jawaban 7 Pertanyaan Konsep

1. Mengapa deretan card perlu h-100, dan apa fungsi mt-auto pada tombol card?
h-100 berfungsi membuat semua card dalam satu baris memiliki tinggi yang sama. Sementara mt-auto mendorong tombol ke bagian bawah card agar posisi tombol sejajar.

2. Sebutkan empat cara modal Bootstrap dapat ditutup dan opsi yang mencegah dua di antaranya.
Modal dapat ditutup dengan:
1. Menekan tombol X.
2. Menekan tombol Batal atau tombol dengan data-bs-dismiss="modal".
3. Mengeklik area luar modal (backdrop).
4. Menekan tombol Escape (Esc).
Opsi data-bs-backdrop="static" mencegah modal tertutup saat area luar diklik, sedangkan data-bs-keyboard="false" mencegah modal tertutup dengan tombol Esc.

3. Jelaskan manfaat event.relatedTarget pada event show.bs.modal.
event.relatedTarget digunakan untuk mengetahui tombol yang membuka modal. Dengan begitu, satu modal dapat menampilkan informasi berbeda sesuai tombol yang diklik, seperti NIM dan nama mahasiswa.

4. Apa perbedaan perilaku offcanvas dan offcanvas-lg di layar 375 px dan 1280 px?
- offcanvas: tetap menjadi panel geser pada kedua ukuran layar.
- offcanvas-lg: menjadi panel geser pada layar 375 px, sedangkan pada 1280 px tampil sebagai bagian sidebar biasa.

5. Mengapa sidebar dashboard sebaiknya hanya berisi navigasi?
Agar fungsi sidebar tetap jelas sebagai tempat berpindah halaman. Filter, statistik, dan tombol aksi sebaiknya ditempatkan di content area supaya tampilan dashboard lebih terstruktur.

6. Apa perbedaan event input dan change pada kotak pencarian?
- input: berjalan setiap kali pengguna mengetik, menghapus, atau menempelkan teks.
- change: berjalan setelah nilai berubah dan pengguna menyelesaikan perubahan, biasanya ketika kotak kehilangan fokus.

7. Kapan memakai toast, alert, dan modal? Beri contoh SIAKAD untuk masing-masing.
- Toast: untuk pemberitahuan singkat, contohnya informasi bahwa data mahasiswa berhasil disimpan.
- Alert: untuk informasi penting atau kesalahan, contohnya peringatan NIM sudah digunakan.
- Modal: untuk formulir atau konfirmasi tindakan, contohnya formulir tambah mahasiswa dan konfirmasi penghapusan data.