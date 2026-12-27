Panduan Pemasangan Form Donasi Ramadan 1448
Dikerjakan sekali saja, dari komputer.
1. Siapkan Sheet
Buat Google Sheet baru, misalnya "Database Donasi Ramadhan 1448".
Buka Ekstensi > Apps Script.
Hapus isi Code.gs, lalu tempel seluruh isi file Code.gs.
Simpan. Pilih fungsi setup, lalu klik Jalankan dan beri izin.
2. Isi pengaturan
Tab Pengaturan: nama masjid, harga per porsi untuk tiap jenis, rekening, dan WhatsApp panitia.
Tab Kuota: ubah hanya kolom kuning (Target Snack, Target Nasi Buka, Target Nasi Sahur). Isi awalnya 100 porsi: snack setiap hari, nasi buka dan nasi sahur hanya 21-30 Ramadan. Angka 0 berarti jenis itu tidak dibuka dan tidak tampil di form.
Jika Ramadan hanya 29 hari, isi 0 pada ketiga target tanggal 30.
3. Terbitkan Apps Script
Klik Deploy > Deployment baru, lalu pilih jenis Aplikasi web.
Jalankan sebagai: Saya. Yang memiliki akses: Siapa saja.
Salin URL yang berakhiran /exec.
4. Terbitkan halaman di GitHub Pages
Buka index.html, cari var API_URL = '';, lalu tempel URL tadi di antara tanda kutip.
Buat repository baru di GitHub (Public), misalnya donasi-ramadan, lalu unggah index.html. Nama filenya harus huruf kecil semua.
Buka Settings > Pages. Pada Source pilih Deploy from a branch, lalu branch main dan folder / (root). Simpan.
Tunggu beberapa menit. Alamatnya https://NAMA-AKUN.github.io/donasi-ramadan/.
Pastikan tulisan "Pratinjau dengan data contoh" sudah hilang, coba satu donasi, lalu bagikan.

Code.gs tidak perlu diunggah ke GitHub.
Kalau ada perubahan
Tampilan: ubah index.html di GitHub.
Code.gs: Deploy > Kelola deployment > Edit > Versi baru. Jangan membuat deployment baru, karena URL-nya akan berubah.
Kuota, harga, rekening: cukup ubah di Sheet.
Pekerjaan panitia
Donasi masuk ke tab Donasi, satu baris per tanggal dan jenis, dengan status Menunggu.
Setelah transfer dicek, ubah statusnya menjadi Diterima.
Begitu berstatus Diterima, donasi muncul di daftar donatur pada halaman form.
Kolom Nama selalu berisi nama lengkap untuk panitia. Kolom Nama di Daftar menentukan yang dilihat umum: Tampilkan, Samarkan (T*** J***), atau Hamba Allah. Jika kosong, yang tampil Hamba Allah.
Tab Donasi berisi nama dan nomor asli, jadi bagikan Sheet hanya ke panitia.
Ubah menjadi Batal untuk mengembalikan kuotanya.
Donasi tunai bisa ditambahkan langsung sebagai baris baru. Isi Tanggal (angka saja), Jenis, Porsi, Status, dan Nama di Daftar.
Bukti transfer tersimpan di folder Drive "Bukti Transfer Donasi Ramadan". Bagikan folder itu ke panitia yang perlu melihatnya.
