# RuangKos — SPK Pemilihan Kos WASPAS

Website statis berbasis HTML, CSS, dan JavaScript tanpa PHP, MySQL, framework, atau layanan backend. Data kos, bobot kriteria, dan riwayat perhitungan disimpan di LocalStorage browser.

## Menjalankan lokal

Buka `index.html` di browser modern. Seluruh tampilan dan perhitungan dapat berjalan tanpa server web. Untuk pengujian GitHub Pages, publikasikan repository lalu buka URL Pages yang diberikan GitHub.

## Deploy ke GitHub Pages

1. Unggah seluruh isi folder ini ke repository GitHub.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**, pilih branch utama dan folder `/ (root)`, lalu simpan.
4. Tunggu proses deployment selesai dan buka URL yang ditampilkan GitHub.

## Struktur

- `index.html` — dokumen utama.
- `assets/style.css` — seluruh gaya dan layout responsif.
- `assets/app.js` — navigasi, pengelolaan data, LocalStorage, perhitungan WASPAS, grafik, dan riwayat.
- `assets/data.js` — data awal 10 kos, nilai matriks, serta kriteria asli.
- `assets/kos-illustration.svg` — ilustrasi halaman utama.

## Fitur

- Beranda, daftar dan detail kos, halaman informasi metode.
- Pemilihan beberapa alternatif (minimal dua), pengaturan bobot dan lambda.
- Normalisasi benefit/cost, WSM, WPM, nilai Q WASPAS, peringkat, grafik, dan matriks normalisasi.
- Login admin, dashboard, tambah/edit/hapus kos beserta nilai kriteria, pengaturan bobot/jenis kriteria, dan riwayat.
- Cetak hasil perhitungan melalui dialog cetak browser.

Bobot default: C1 Harga (cost) 0,35; C2 Parkir (benefit) 0,15; C3 Internet (benefit) 0,20; C4 Fasilitas (benefit) 0,30. Skor awal dan deskripsi tetap mengikuti matriks/data kos sumber. Data Internet `#VALUE!` pada tiga alternatif tetap memakai skor matriks 1.

## Login admin

- Username: `kos terbaik`
- Password: `ygpentingmurah`

**Penting:** GitHub Pages hanya menyajikan file publik. Login admin di aplikasi statis ini hanyalah pengunci tampilan di browser dan bukan kontrol akses yang aman; kredensial dapat dilihat dari kode JavaScript. Jangan menyimpan data rahasia. LocalStorage juga hanya berlaku pada browser/perangkat pengguna dan tidak tersinkron antar pengunjung.

Menghapus data situs dari pengaturan browser dapat menghapus data kos yang telah diubah dan riwayat. Seed awal hanya dimuat saat aplikasi pertama kali dibuka pada browser tersebut.
