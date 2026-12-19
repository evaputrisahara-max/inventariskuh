# InventarisKu - SMA Cendekia Nusantara

Sistem informasi pengelolaan data inventaris barang sekolah. Aplikasi berupa satu halaman web (`index.html`) yang berisi HTML, CSS, dan JavaScript. Tidak perlu server atau instalasi.

## Fitur
- Tiga pintu masuk: Warga Sekolah (Admin, Kepala Sekolah, Staf TU, Guru), Dosen Penguji, dan Pengguna Umum
- Hak akses berbeda untuk tiap peran
- Dashboard dengan grafik kondisi barang (Baik, Rusak Ringan, Rusak Berat)
- Data barang: tambah, ubah, hapus, cari, dan filter (64 jenis barang awal)
- Kategori, kondisi, lokasi, data sekolah, dan daftar ruangan
- Laporan PDF dengan kop sekolah dan tanda tangan, serta cetak
- Manajemen pengguna, riwayat aktivitas, lupa kata sandi (kode pemulihan)

## Cara menjalankan
Buka alamat GitHub Pages (lihat langkah di bawah), atau buka `index.html` langsung di peramban.

## Langkah mengunggah ke GitHub
1. Buka github.com, lalu masuk atau daftar akun.
2. Ketuk tanda **+** di kanan atas, lalu **New repository**.
3. Isi **Repository name** dengan `inventarisku`, pilih **Public**, lalu **Create repository**.
4. Di halaman repositori, pilih **uploading an existing file**.
5. Pilih file `index.html` dan `README.md`, lalu tunggu sampai selesai diunggah.
6. Ketuk **Commit changes**.
7. Buka **Settings**, lalu **Pages**.
8. Di bagian **Branch**, pilih `main` dan folder `/ (root)`, lalu **Save**.
9. Tunggu 1 sampai 2 menit, muat ulang halaman Pages. Link aplikasi muncul dalam bentuk `https://NAMA-GITHUB-KAMU.github.io/inventarisku/`.

## Catatan keamanan
Akun dan data tersimpan di peramben masing-masing perangkat (localStorage), tanpa server. Cocok untuk demo atau tugas. Kata sandi akun contoh tertulis di kode sumber, jadi jangan dipakai untuk data sungguhan. Untuk data sungguhan di banyak perangkat, gunakan server dan basis data.
