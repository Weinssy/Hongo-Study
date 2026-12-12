# Hongo Study

Portal pembelajaran bahasa Jepang interaktif berbasis web yang memadukan kurikulum dasar–menengah (JLPT N5–N4), latihan refleks aksara Kana, ensiklopedia kosakata tematik, dan panduan tata bahasa terstruktur dalam antarmuka tipografi modern.

Demo langsung:
- **Vercel (Utama)**: [https://hongo-study.vercel.app/](https://hongo-study.vercel.app/)
- **GitHub Pages (Mirror masa peralihan)**: [https://weinssy.github.io/Hongo-Study/](https://weinssy.github.io/Hongo-Study/)
- **Pendamping Latihan Terjadwal (SRS & Akun)**: [Hongo Study SRS](https://hongo-study-v2.vercel.app/) (`Weinssy/hongo-study-v2`)

---

## Ikhtisar

Hongo Study dirancang untuk memberikan pengalaman belajar mandiri yang sistematis, bersih, dan bebas distraksi. Platform ini mengintegrasikan pemrosesan teks bahasa Jepang berbasis standar input romaji, sistem tata bahasa berformula, serta modul visual interaktif.

### Karakteristik Utama

- **Tipografi Terkalibrasi**: Penggunaan font kanji *Shippori Mincho* dan *Zen Kaku Gothic New* yang menjamin proporsi dan akhiran goresan aksara sesuai standar ortografi Jepang.
- **Sistem Furigana Global**: Pembacaan cara baca aksara Kanji menggunakan elemen semantik `<ruby>` dan `<rt>` yang dapat diaktifkan atau dinonaktifkan secara instan.
- **Evaluasi Berulang**: Kuis memprioritaskan jawaban yang sebelumnya salah. Setiap jawaban disimpan langsung di browser, dengan fallback memori jika penyimpanan tidak tersedia. Belum ada penjadwalan ulasan berbasis waktu.
- **Desain Asimetris**: Tata letak Bento Grid yang menonjolkan modul latihan utama tanpa beban visual berlebih.

---

## Modul Pembelajaran

### 1. Ruang Latihan
- **Tebak Huruf (Speed Drill)**: Latihan membaca karakter acak Hiragana dan Katakana dengan konversi otomatis romaji menggunakan Wanakana.
- **Roleplay Percakapan**: Simulasi skenario dialog situasional di lingkungan sekolah dan sosial sehari-hari.
- **Kuis Tematik**: Uji pemahaman materi pilihan ganda dengan 6 kategori spesifik (Waktu, Sekolah, Mata Pelajaran, Profesi, Orang, dan Mode Campuran).

### 2. Referensi & Materi
- **Kamus & Pola Tata Bahasa**: Katalog pola kalimat dasar (~wa ~desu, ~tai desu, partikel は, が, を, に, で), konjugasi kata kerja (~masu, ~mashita), dan pembagian kata sifat dengan formula visual.
- **Pusat Kosakata Tematik**: Katalog dan bank kuis memakai 194 entri dari sumber yang sama, mencakup waktu, sekolah, mata pelajaran, profesi, orang, serta keluarga. Materi penjelasan manual dapat berisi kosakata tambahan.
- **Visual 3D Lab**: Eksplorasi interaktif model anatomi tubuh manusia dan arsitektur menara tradisional Jepang berbasis WebGL/Three.js.

---

## Tumpukan Teknologi

| Komponen | Teknologi | Keterangan |
| :--- | :--- | :--- |
| Core Engine | Vite 8 | Build tool dan server pengembangan lokal |
| Styling | Tailwind CSS 3.4 & PostCSS | Utilitas layout, variabel warna semantik, dan tipografi |
| Templating | Handlebars | Modularisasi komponen header, footer, dan konteks path |
| Teks Jepang | Wanakana 5.3 | Deteksi dan konversi Hiragana, Katakana, dan Romaji |
| Grafis 3D | Three.js & WebGL | Rendering model interaktif anatomi dan lanskap arsitektur |
| Deployment | Vercel & GitHub Pages | Vercel Git Integration (utama) & GitHub Actions/Pages (mirror masa peralihan) |

---

## Memulai Proyek

### Prasyarat
- Node.js 20.19+ pada seri 20, atau 22.12+ (CI memakai seri 22)
- npm versi 9 atau lebih baru

### Instalasi

1. Kloning repositori:
   ```bash
   git clone https://github.com/Weinssy/Hongo-Study.git
   cd Hongo-Study
   ```

2. Pasang dependensi:
   ```bash
   npm install
   ```

3. Jalankan server pengembangan lokal:
   ```bash
   npm run dev
   ```
   Akses antarmuka melalui alamat lokal yang ditampilkan di terminal (default: `http://localhost:5173`).

### Build untuk Produksi

Kompilasi seluruh modul statis ke dalam direktori `dist/`:
```bash
npm run build
```

Untuk menguji hasil kompilasi produksi secara lokal:
```bash
npm run preview
```

---

## Pemeriksaan sebelum mengirim perubahan

Jalankan `npm run check` untuk menguji logika latihan dan data bacaan, membuat build produksi, lalu memeriksa tautan lokal dan anggaran aset hasil build. CI menjalankan pemeriksaan yang sama sebelum deployment. Dependensi dan hasil build tidak dilacak Git; gunakan `npm ci` untuk memasang versi sesuai lockfile.

Detail pemeriksaan bahasa ada di [docs/content-review.md](docs/content-review.md). Pengujian transliterasi tidak menggantikan peninjauan materi oleh pengajar.

Progres kuis dan skor terbaik drill disimpan lokal serta dapat diunduh sebagai JSON dari beranda. Data tidak dikirim ke server. Model menara dimuat setelah pengguna membuka viewer, menyediakan kontrol jeda, mengikuti reduced motion, dan dapat ditutup untuk melepas resource.

`npm run check:budget` memeriksa ukuran aset lokal beranda, viewer menara, dan seluruh chunk anatomi terkompresi. Batasnya merupakan anggaran pengiriman berkas, bukan klaim kecepatan jaringan atau Core Web Vitals. Kedua varian model `.bin` dan `.gz` tetap tersedia untuk fallback browser; keduanya tidak dimuat bersamaan oleh loader.

## Struktur Direktori

```text
Hongo-Study/
├── .github/workflows/     Alur kerja otomatisasi deployment GitHub Actions
├── android/               Proyek native Android (Capacitor 8)
├── docs/                  Dokumentasi teknis, review konten, dan PRD
├── grammar/               Halaman materi pola kalimat dan tata bahasa
├── kosakata/              Halaman materi kosakata tematik
├── public/                Aset statis, audio offline, tekstur 3D, dan favicon
├── resources/             Source icon dan splash screen Android
├── scripts/               Skrip build, cek tautan/anggaran, dan generator aset
├── src/
│   ├── css/               File sumber Tailwind dan stylesheet kustom
│   ├── js/
│   │   ├── android/       Bridge Capacitor, font offline, navigasi, updater
│   │   ├── core/          Logika global, lifecycle, soft-nav, storage, speech, SRS
│   │   ├── data/          Data kosakata, kanji N5, dan manifes audio
│   │   └── pages/         Skrip fitur per halaman belajar
│   └── partials/          Komponen modular Handlebars (header, footer, nav)
├── tests/                 Pengujian unit logika belajar dan helper Android
├── DESIGN.md              Spesifikasi sistem desain dan panduan tipografi
├── index.html             Halaman beranda utama
├── package.json           Manifes proyek dan dependensi
├── tailwind.config.cjs    Konfigurasi tema, warna, dan ekstensi font
├── vercel.json            Konfigurasi deployment dan cache headers Vercel
└── vite.config.js         Konfigurasi bundler Vite dan plugin Handlebars
```

---

## Lisensi

Proyek ini dirilis di bawah lisensi [ISC](LICENSE).
