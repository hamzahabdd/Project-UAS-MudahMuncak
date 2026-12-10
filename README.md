# <div align="center">MudahMuncak</div>

<p align="center">
  Platform informasi pendakian gunung untuk membantu pendaki menemukan destinasi,
  mempelajari rute, dan mempersiapkan perjalanan dengan lebih mudah.
</p>

---

## Tentang MudahMuncak

**MudahMuncak** adalah website informatif yang dirancang sebagai panduan bagi
pemula maupun pendaki berpengalaman. Platform ini menyajikan informasi gunung,
lokasi, ketinggian, panjang rute, tingkat kesulitan, serta deskripsi dan tips
pendakian dalam satu tampilan yang terpusat.

Proyek ini dikembangkan sebagai tugas UAS dengan pendekatan antarmuka yang
sederhana, responsif, dan mudah digunakan.

---

## Fitur Utama

- **Beranda informatif** dengan fitur unggulan dan daftar gunung populer.
- **Katalog gunung** yang menampilkan nama, lokasi, ketinggian, dan estimasi jarak rute.
- **Filter katalog** berdasarkan:
  - Semua kategori
  - Wilayah
  - Tingkat kesulitan
- **Halaman detail gunung** untuk melihat deskripsi, galeri foto, rute, pos pendakian,
  larangan, serta panduan dan tips.
- **Profil pengguna** dengan informasi pendaki, level pemula, dan riwayat pendakian.
- **Halaman login** untuk pengguna dan admin menggunakan akun demonstrasi.
- **Panel admin** untuk melihat daftar permintaan, detail pengunggah, status
  verifikasi, persetujuan, dan penolakan.
- **Riwayat aktivitas admin** beserta aturan dan batasan akses.
- **Halaman kontak** untuk pertanyaan dan pelaporan perubahan status gunung.

---

## Struktur Folder

```text
Project-UAS-MudahMuncak/
├── Asset/
│   ├── foto dan ikon pendukung
├── css/
│   ├── beranda.css
│   ├── kategorisemua.css
│   ├── kategoriwilayah.css
│   ├── kategorikesulitan.css
│   ├── GunungTerpilihDesk.css
│   ├── GunungTerpilihRute.css
│   ├── GunungTerpilihPos.css
│   ├── login.css
│   ├── profile.css
│   ├── kontak.css
│   └── admin.css
├── beranda.html
├── kategorisemua.html
├── kategoriwilayah.html
├── kategorikesulitan.html
├── jawa.html
├── sumatera.html
├── kalimantan.html
├── sulawesi.html
├── papua.html
├── mudah.html
├── sedang.html
├── sulit.html
├── GunungTerpilihDesk.html
├── GunungTerpilihRute.html
├── GunungTerpilihPos.html
├── login.html
├── profile.html
├── kontak.html
├── admin.html
├── riwayat.html
├── aturan.html
└── README.md
```

---

## Cara Menjalankan Proyek

### 1. Clone repositori

```bash
git clone https://github.com/username/repository-mudahmuncak.git
cd repository-mudahmuncak/Project-UAS-MudahMuncak
```

Ganti URL di atas dengan URL GitHub repositori Anda.

### 2. Jalankan melalui VS Code

1. Buka folder `Project-UAS-MudahMuncak`.
2. Buka file `beranda.html`.
3. Jalankan menggunakan ekstensi **Live Server**, atau klik kanan pada
   `beranda.html` lalu pilih **Open with Live Server**.

Alternatifnya, buka `beranda.html` langsung melalui browser.

---

## Status Pengembangan

Proyek ini merupakan website prototipe berbasis HTML, CSS, dan JavaScript.
Beberapa halaman menggunakan data dan tampilan statis, sehingga belum
menyediakan penyimpanan database, API, autentikasi server, atau unggah file
secara dinamis.

---

## Lisensi

Proyek ini dibuat untuk keperluan akademik, yaitu Tugas Akhir Mata Kuliah UAS.
Hak cipta aset dan konten yang digunakan dapat disesuaikan kembali sebelum
digunakan untuk produksi.
