# PRD Hongo Study V2

Status: acuan pengembangan MVP, belum merupakan implementasi aplikasi.  
Pemilik produk: Wein.  
Tanggal: 14 November 2026.  
Anggaran wajib: Rp0 untuk software, layanan operasional, dan bahan yang dibutuhkan produk.

## 1. Ringkasan produk

Hongo Study V2 mengembangkan situs belajar yang ada menjadi platform dengan akun dan pengulangan terjadwal atau spaced repetition system (SRS). Pengguna dapat belajar kana dan kosakata dasar, menyimpan progres, lalu mengetahui materi yang perlu diulang pada kunjungan berikutnya.

Sasaran awal adalah pemula berbahasa Indonesia yang belajar mandiri melalui sesi singkat, terutama menggunakan HP. Produk tidak menjanjikan kelulusan JLPT atau menggantikan pengajaran bahasa.

Alur utama:

1. Pengunjung membaca katalog materi tanpa akun.
2. Pengunjung masuk menggunakan Google untuk menyimpan progres.
3. Pengguna menyelesaikan ulasan jatuh tempo dan mempelajari beberapa kartu baru.
4. Pengguna melihat ringkasan aktivitas dan kembali pada hari berikutnya.

Keberhasilan MVP ditentukan oleh ketepatan materi, jadwal ulasan, penyimpanan progres, serta kemudahan penggunaan. Grafik dan lencana menjadi prioritas setelah alur tersebut bekerja.

## 2. Kondisi awal dan strategi migrasi

Repo saat ini memakai Vite dan halaman statis. Materi dan perilaku yang perlu diaudit sebelum pengembangan:

- Bank katalog dan kuis berisi 194 kosakata dari sumber yang sama.
- Kuis memprioritaskan jawaban yang sebelumnya salah, tetapi belum memiliki jadwal SRS.
- Progres dan skor tersimpan di browser serta dapat diekspor sebagai JSON.
- Sudah tersedia normalisasi romaji, aturan variasi jawaban, dan pengujian logika belajar.
- Situs memiliki materi tata bahasa, percakapan, dan modul visual yang tidak semuanya termasuk MVP V2.

Audit menggunakan `src/js/data/quiz-data.js`, `src/js/core/progress.js`, dan panduan pemeriksaan konten yang sudah tersedia di folder dokumentasi. Pilih materi yang layak dipakai kembali setelah meninjau arti, bacaan, tingkat kesulitan, dan sumbernya. Jumlah kosakata lama tidak otomatis menjamin kesesuaian dengan materi N5.

Situs lama tetap dapat diakses selama migrasi. V2 menyediakan tautan menuju materi lama yang belum dipindahkan. Data lokal lama tidak otomatis dikonversi menjadi interval atau tingkat penguasaan SRS karena tidak memiliki riwayat ulasan yang memadai. Pengguna tetap dapat menyimpan hasil ekspor lama.

Identitas visual yang sudah ditentukan di proyek dipertahankan sejauh mendukung keterbacaan dan penggunaan di HP. Migrasi framework tidak menjadi alasan untuk merombak seluruh desain.

## 3. Kebijakan biaya Rp0

### Pilihan teknologi

| Kebutuhan | Pilihan | Ketentuan |
| --- | --- | --- |
| Aplikasi dan operasi server | Next.js + TypeScript | Satu repo; tidak membuat backend terpisah |
| Akun dan database | Supabase Free | Auth Google dan Postgres dengan RLS |
| Hosting | Vercel Hobby | Proyek personal nonkomersial; subdomain `vercel.app` |
| Kode dan version control | Git + GitHub Free | Repo dan integrasi deployment standar |
| Pengujian | Alat lokal sumber terbuka | Pengujian unit/integrasi dan Playwright untuk alur utama |
| Font, ikon, dan aset | Aset sendiri atau berlisensi yang mengizinkan penggunaan | Simpan sumber dan atribusi; tidak membeli aset |
| Konten peluncuran | Rekaman layar, editor gratis, unggah native | Tidak membutuhkan Buffer atau editor premium |
| Pemantauan awal | Log bawaan dan metrik aplikasi sendiri | Tidak membutuhkan layanan analitik berbayar |

Login Google saja merupakan keputusan Wein untuk MVP. Aplikasi tidak mengirim email verifikasi, magic link, atau reset kata sandi, sehingga custom SMTP tidak menjadi ketergantungan. Pemulihan akun Google dilakukan melalui penyedia akun. Jangan menyediakan formulir email + kata sandi yang belum didukung.

Tidak boleh ada ketergantungan wajib pada domain berbayar, paket Pro, API AI berbayar, trial sementara, langganan editor, template premium, maupun alat coding berlangganan. Coding agent boleh membantu jika sudah tersedia, tetapi repo harus dapat dikembangkan, diuji, dan dibangun dengan alat lokal gratis. Biaya perangkat dan koneksi internet yang sudah dimiliki berada di luar anggaran layanan proyek.

### Batas operasional

- Rp0 berarti penggunaan di dalam kuota paket gratis, bukan kapasitas tanpa batas atau jaminan layanan selamanya.
- Jangan mengaktifkan upgrade, add-on berbayar, atau tagihan otomatis sebagai solusi kuota.
- Jika kuota mendekati batas, kurangi query dan frekuensi deployment, lalu batasi pendaftaran atau hentikan sementara fitur yang terdampak. Evaluasi alternatif gratis sebelum menambah kapasitas.
- Supabase Free dapat menjeda proyek dengan aktivitas rendah. Dokumentasikan cara pemulihan; jangan memakai trafik buatan hanya untuk menghindari kebijakan layanan.
- Jika ketentuan layanan gratis berubah, evaluasi ulang kelayakan sebelum memperluas peluncuran. Jangan menjanjikan biaya Rp0 selamanya.
- Vercel Hobby dipakai selama proyek memenuhi ketentuan personal nonkomersial. Monetisasi memerlukan evaluasi hosting baru dan bukan bagian dari MVP.
- Gunakan font yang boleh di-host sendiri dan hindari aset besar atau layanan eksternal yang tidak dibutuhkan alur belajar.

## 4. Materi dan lisensi

Dataset awal berisi 46 hiragana dasar, 46 katakana dasar, dan 100 kosakata dasar untuk persiapan N5. Istilah “kana dasar” dipakai karena dakuten, handakuten, kombinasi seperti きゃ, serta penggunaan karakter kecil dan tanda vokal panjang belum tercakup seluruhnya.

Kosakata dibagi ke tema keluarga, angka, kegiatan harian, dan makanan. Entri lama boleh digunakan jika lolos audit; kekurangannya dilengkapi dari sumber yang mengizinkan penggunaan. Sediakan materi dengan kana atau furigana; pembelajaran kanji sebagai paket tersendiri ditunda.

Setiap kartu memiliki tulisan Jepang, bacaan kana jika relevan, arti Indonesia, romaji, variasi jawaban yang diterima, kategori, serta informasi sumber. Contoh kalimat bersifat opsional dan hanya ditampilkan setelah ditinjau.

Kebijakan konten:

- Jangan menyebut dataset sebagai daftar resmi JLPT atau cakupan lengkap N5. JLPT tidak menerbitkan daftar kosakata resmi untuk format tes saat ini.
- “Terbuka di internet” tidak sama dengan izin menyalin. Jangan mengimpor data sebelum lisensi dan kewajiban atribusinya jelas.
- Catat URL sumber, tanggal akses, lisensi, atribusi, dan perubahan yang dibuat. Jika izin tidak jelas, cari sumber lain atau tulis materi sendiri dan tinjau isinya.
- Pertahankan perbedaan bacaan kana dan romaji. Romaji bukan sumber kebenaran tunggal untuk bacaan Jepang.
- Tinjau arti, bacaan ambigu, vokal panjang, dan contoh kalimat. Pengujian transliterasi tidak menggantikan pemeriksaan materi oleh orang yang kompeten.
- Koreksi teks tidak boleh mengganti ID kartu dan memutus progres pengguna.
- Simpan daftar sumber dan lisensi data secara terpisah dari lisensi kode; lisensi repo tidak otomatis mencakup materi pihak ketiga.

## 5. Kebutuhan fungsional

### 5.1 Katalog dan akun

- Tamu dapat membuka dan memfilter katalog berdasarkan jenis aksara atau tema kosakata.
- Penyimpanan progres memerlukan login Google melalui Supabase Auth; gunakan alur resmi OAuth dan pengelolaan sesi yang direkomendasikan Supabase untuk Next.js.
- Login yang dibatalkan atau gagal mengembalikan pengguna ke keadaan yang dapat dipahami tanpa membuat progres palsu.
- Konfigurasi callback untuk pengembangan lokal dan domain produksi. Preview deployment tidak boleh sembarang memakai konfigurasi produksi.
- Pengguna dapat keluar dan melanjutkan progres setelah masuk kembali, termasuk melalui perangkat lain.

### 5.2 Belajar dan SRS

- Sediakan antrean kartu jatuh tempo, kartu baru, dan latihan bebas sebagai tindakan yang jelas.
- Default kartu baru adalah maksimal lima per hari, dengan ulasan jatuh tempo didahulukan. Jangan membuat seluruh dataset langsung jatuh tempo ketika akun dibuat.
- Tampilkan sisi depan terlebih dahulu. Jawaban dan tombol penilaian baru muncul setelah pengguna membuka sisi belakang.
- Gunakan SM-2 dengan adaptasi empat tombol. Pemetaan kualitas: Lupa = 1, Sulit = 3, Bisa = 4, Gampang = 5. Jangan mengklaim perilakunya identik dengan Anki.
- Faktor kemudahan awal 2,5 dan minimum 1,3. Hitung interval mengikuti aturan SM-2 yang didokumentasikan; ulasan berhasil pertama dan kedua masing-masing 1 dan 6 hari, lalu gunakan interval sebelumnya dikalikan faktor kemudahan sebelum pembaruan. Bulatkan interval ke hari terdekat dengan minimum 1 hari.
- Setelah penilaian, perbarui faktor kemudahan dengan rumus SM-2: `EF_baru = max(1.3, EF_lama + 0.1 - (5-q) * (0.08 + (5-q) * 0.02))`. Jika kualitas kurang dari 3, reset jumlah keberhasilan berurutan dan jadwalkan ulang satu hari; tawarkan latihan bebas untuk mengulang segera.
- Jadwal berikutnya dihitung dari waktu ulasan yang diterima server. Simpan timestamp dalam UTC; zona waktu profil dipakai untuk perhitungan hari aktivitas dan target, bukan untuk mengubah timestamp secara manual.
- Server menghitung perubahan SRS. Simpan pembaruan progres dan riwayat ulasan dalam satu transaksi, dengan identitas pengiriman unik untuk mencegah efek ganda saat retry.
- Cegah ulasan dari dua tab menimpa versi progres yang lebih baru. Jika terjadi konflik, ambil ulang progres dan minta pengguna melanjutkan dari keadaan terbaru.
- Latihan bebas tidak mengubah jadwal SRS. Hasil kuis juga tidak memperbarui SRS pada MVP.
- Offline penuh tidak termasuk MVP. Jika penyimpanan gagal, tampilkan status gagal dan opsi coba lagi; jangan menampilkan keberhasilan sebelum server mengonfirmasi.

### 5.3 Kuis adaptif

- Mode wajib pertama adalah ketik romaji untuk kana. Pilihan ganda kosakata menjadi tambahan setelah mode pertama stabil.
- Sesi default berisi maksimal sepuluh soal berbeda. Prioritaskan kartu dengan kegagalan terbanyak, kemudian faktor kemudahan terendah; ambil dari kartu yang pernah dipelajari. Jika belum ada, gunakan paket dasar yang dipilih pengguna.
- Gunakan aturan romaji yang sudah ditinjau, termasuk variasi shi/si, chi/ti, tsu/tu, dan fu/hu. Hindari normalisasi yang menghapus perbedaan penting, seperti batas suku kata setelah n.
- Simpan skor, waktu, dan hasil per soal. Bedakan statistik kuis dari penilaian ulasan SRS.
- Jika data belum cukup untuk personalisasi, tampilkan latihan dasar tanpa mengklaim bahwa kelemahan pengguna sudah diketahui.

### 5.4 Dashboard dan target

- Sejak fase 2, tampilkan jumlah kartu jatuh tempo dan ulasan yang selesai hari ini.
- Fase 4 menambahkan target default sepuluh ulasan per hari yang dapat diubah pengguna, streak, serta jumlah kartu berinterval minimal 21 hari dengan tiga keberhasilan berurutan. Labeli metrik terakhir “kartu berinterval panjang” agar tidak menyiratkan penguasaan mutlak.
- Satu hari aktif untuk streak berarti setidaknya satu ulasan SRS yang tersimpan; membuka halaman atau membalik kartu saja tidak dihitung.
- Deteksi zona waktu dari perangkat saat profil dibuat, lalu izinkan pengguna mengubahnya. Simpan tanggal aktivitas lokal beserta zona waktunya saat kejadian agar perubahan zona waktu tidak menulis ulang sejarah streak.
- Target harian menghitung ulasan SRS yang berhasil disimpan, termasuk penilaian Lupa, karena target mengukur aktivitas belajar.
- Grafik 7/30 hari dan lencana merupakan tambahan. Jika dibuat, gunakan riwayat nyata; jangan membuat data demo terlihat sebagai progres pengguna.

## 6. Arsitektur dan kontrak data minimum

Satu aplikasi Next.js melayani halaman publik, akun, dan operasi belajar. Gunakan TypeScript dan pisahkan fungsi perhitungan SRS dari akses database supaya dapat diuji tanpa browser. Tidak perlu microservice, cron pengingat, realtime, atau aplikasi mobile.

| Kelompok data | Isi minimum |
| --- | --- |
| Identitas | Supabase Auth; tidak menyimpan ulang kata sandi |
| Profil | ID pengguna, zona waktu, target harian, batas kartu baru |
| Materi | ID stabil, jenis, tulisan depan/belakang, bacaan, romaji, variasi jawaban, tema, sumber/lisensi |
| Progres | Pasangan pengguna–kartu unik, interval, faktor kemudahan, keberhasilan berurutan, jumlah gagal, jatuh tempo, versi progres |
| Riwayat ulasan | Pengguna, kartu, penilaian, waktu server, tanggal aktivitas lokal, zona waktu, identitas pengiriman unik |
| Kuis | Pemilik sesi, waktu, skor, hasil per soal dan kaitannya dengan materi |

Operasi ulasan menerima ID kartu, penilaian, versi progres yang dibaca, dan ID pengiriman. Identitas pengguna diperoleh dari sesi terverifikasi. Server mengembalikan progres dan jadwal terbaru setelah transaksi berhasil; klien tidak boleh menentukan ID pemilik atau interval final.

Keamanan dan operasional minimum:

- Aktifkan RLS sejak migrasi pertama: materi dapat dibaca publik, tetapi perubahan materi hanya dilakukan melalui alur pengelola; profil, progres, ulasan, dan kuis hanya dapat diakses pemiliknya.
- Jangan menaruh secret key atau service-role key di browser. Kunci publik Supabase hanya digunakan bersama kebijakan akses yang tepat.
- Simpan migrasi dan seed yang dapat dijalankan ulang tanpa duplikasi di Git. Jangan mengandalkan perubahan dashboard database yang tidak tercatat.
- Pisahkan data uji lokal dari data produksi. Jangan menjalankan pengujian destruktif terhadap proyek produksi.
- Tambahkan indeks untuk antrean berdasarkan pengguna dan jatuh tempo serta pengambilan riwayat berdasarkan pengguna dan waktu.
- Sediakan ekspor progres pengguna sebagai JSON dan prosedur backup database manual ke penyimpanan lokal milik pengelola. Backup berisi data pribadi tidak boleh masuk Git.
- Lakukan backup sebelum perubahan skema produksi dan secara berkala setiap minggu setelah akun publik aktif. Verifikasi pemulihan pada lingkungan lokal sebelum rilis.
- Dokumentasikan pemulihan proyek Supabase yang dijeda, pengukuran kuota, dan penanganan kegagalan autentikasi atau penyimpanan.

## 7. Kebutuhan pengalaman pengguna

- Bahasa antarmuka Indonesia; teks Jepang memakai font yang mendukung kana dan kanji dengan baik.
- Alur utama harus nyaman pada lebar 360 px tanpa scroll horizontal. Tombol penilaian memiliki area sentuh sekurangnya 44 × 44 px.
- Formulir memiliki label, fokus keyboard terlihat, dan tindakan dapat dilakukan tanpa mouse. Jangan memakai warna sebagai satu-satunya penanda benar/salah atau status kartu.
- Sediakan keadaan memuat, kosong, selesai, gagal, dan mencoba ulang. Jumlah ulasan nol harus terasa sebagai keadaan normal dengan tindakan berikutnya yang jelas.
- Hindari animasi yang mengganggu; hormati preferensi reduced motion.
- Jangan memuat viewer 3D atau aset berat pada alur SRS. Gunakan pagination atau pembatasan hasil untuk katalog dan riwayat.
- Sediakan halaman cara pakai, tentang, sumber materi, dan penjelasan sederhana tentang data akun yang disimpan serta cara meminta penghapusan. Permintaan penghapusan dapat ditangani pengelola secara manual dengan verifikasi pemilik akun pada MVP.

## 8. Rencana lima fase

Ritme satu fase per minggu menggantikan target satu repo utuh per minggu. Lima minggu adalah perkiraan dengan ruang penyesuaian terhadap kuliah. Setiap fase harus memiliki hasil yang dapat diperiksa sebelum fase berikutnya dimulai.

| Fase | Pekerjaan utama | Kriteria selesai |
| --- | --- | --- |
| 1 — Fondasi dan data | Audit aset lama; fondasi Next.js; migrasi, seed, RLS; tinjau materi dan lisensi; deploy katalog | Katalog tamu live di subdomain gratis; 92 kana dasar dan 100 kosakata tervalidasi tersedia; seed tidak menduplikasi data; aturan akses teruji |
| 2 — Akun dan SRS | Google OAuth; profil; SRS kana; riwayat; dashboard dasar; ekspor progres | Progres tersimpan lintas sesi; dua akun terisolasi; jadwal dan retry teruji; pengguna tahu ulasan berikutnya |
| 3 — Kosakata dan kuis | Kosakata masuk SRS; paket tema; kuis ketik romaji kana; skor dan riwayat | Pengguna dapat belajar kosakata dan menyelesaikan kuis yang memprioritaskan kartu lemah tanpa mengubah jadwal SRS |
| 4 — Progres dan uji pengguna | Target, streak, metrik interval panjang; uji dengan 3–5 pemula | Aktivitas berasal dari riwayat nyata; pergantian hari teruji; temuan penghambat dari uji pengguna diperbaiki |
| 5 — Rilis | Uji HP; perbaikan; dokumentasi; latihan pemulihan backup; pengumuman dan konten | Alur penerimaan lulus; materi lama tetap bisa diakses; tautan v2 aktif; satu TikTok dan satu Shorts siap/terbit melalui alat gratis |

Penentuan jadwal tayang dan publikasi konten dilakukan saat peluncuran, dengan instruksi publikasi tersendiri. Buffer tidak diperlukan; jika fitur penjadwalan native tidak tersedia untuk akun tersebut, unggah manual.

Grafik, lencana, mode kuis kedua, dan pemolesan visual dipangkas terlebih dahulu jika kapasitas waktu berkurang. Jangan memangkas keamanan akses, ketepatan jadwal, kualitas materi, atau penanganan penyimpanan gagal.

## 9. Pengujian dan penerimaan rilis

### Pemeriksaan otomatis

- Dataset: jumlah awal sesuai, ID unik, sumber tercatat, bacaan dan variasi jawaban memiliki format valid.
- SRS: empat nilai kualitas, interval awal, pengali interval, batas faktor kemudahan, reset setelah lupa, kartu terlambat, dan waktu jatuh tempo yang tepat.
- Transaksi: retry tidak menggandakan riwayat atau interval; konflik versi dari dua tab tidak menimpa progres baru.
- Akses: tamu hanya membaca materi; akun A tidak dapat membaca atau menulis data akun B, termasuk melalui permintaan langsung ke API/database.
- Kuis: pemilihan kartu lemah, fallback pengguna baru, normalisasi romaji, skor, serta tidak adanya perubahan jadwal SRS.
- Aktivitas: tengah malam, perubahan zona waktu, hari tanpa aktivitas, dan penghitungan target dari data tersimpan.
- Kualitas repo: pemeriksaan tipe, pengujian, build produksi, dan pemeriksaan tautan yang relevan lulus sebelum deployment.

### Pemeriksaan alur nyata

- Tamu membuka katalog, memfilter materi, dan melihat isi tanpa login.
- Pengguna masuk dengan Google, menyelesaikan ulasan, keluar, lalu menemukan progres yang sama saat masuk kembali melalui perangkat lain.
- Pengguna baru tidak langsung diberi seluruh dataset sebagai beban ulasan.
- Kegagalan jaringan menampilkan opsi retry; keberhasilan palsu dan duplikasi tidak terjadi.
- Tampilan diuji pada HP nyata dan desktop, termasuk keyboard, teks Jepang, serta tombol penilaian.
- Tautan situs lama, callback login produksi, halaman cara pakai, dan sumber materi berfungsi.
- Backup dipulihkan ke lingkungan lokal dengan data dan hubungan antartabel tetap terbaca.
- Tiga sampai lima pengguna pemula mencoba sesi tanpa instruksi langsung. Hambatan yang membuat mereka tidak bisa menyelesaikan alur wajib diselesaikan sebelum pengumuman publik.
- Seluruh dependensi wajib dapat digunakan tanpa pembayaran atau trial dan akun layanan tetap berada di paket gratis.

## 10. Transisi situs dan batas rilis

Alamat GitHub Pages `weinssy.github.io/Hongo-Study/` tetap menampilkan pengumuman dan tautan ke V2. Alamat tersebut bukan domain milik sendiri yang dapat dialihkan dengan perubahan DNS. Gunakan subdomain Vercel untuk V2; tidak perlu membeli domain.

Yang ditunda: audio/TTS, paket kanji khusus, N4 ke atas, kelas/kelompok, leaderboard publik, pembayaran, aplikasi mobile, offline penuh, impor progres lama menjadi SRS, serta alat administrasi konten khusus.

Nama repo `hongo-study-v2` masih merupakan usulan. Penetapannya tidak menghambat penulisan spesifikasi. Pembuatan repo, konfigurasi akun layanan, implementasi aplikasi, deployment, dan publikasi tidak dilakukan sebagai bagian dari pembuatan PRD ini.

## 11. Rujukan dan pemeriksaan ulang

Ketentuan layanan diperiksa pada 14 November 2026 dan harus diperiksa kembali sebelum implementasi serta peluncuran. Dokumen ini tidak membekukan kuota atau kebijakan penyedia.

- [Supabase — paket dan fitur Free](https://supabase.com/pricing): dasar pemilihan Auth, Postgres, dan OAuth gratis.
- [Supabase — login Google](https://supabase.com/docs/guides/auth/social-login/auth-google): rujukan konfigurasi provider dan callback; verifikasi kembali persyaratan consent screen sebelum login publik.
- [Supabase — SMTP](https://supabase.com/docs/guides/auth/auth-smtp): email bawaan dibatasi dan tidak dipakai sebagai solusi email publik MVP.
- [Supabase — Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security): dasar isolasi data pengguna.
- [Supabase — penjedaan proyek gratis](https://supabase.com/docs/guides/platform/free-project-pausing): dasar prosedur pemulihan proyek beraktivitas rendah.
- [Vercel — Hobby](https://vercel.com/docs/plans/hobby): syarat penggunaan personal nonkomersial dan batas paket.
- [JLPT — FAQ resmi](https://jlpt.jp/sp/e/faq/index.html): dasar untuk tidak mengklaim dataset sebagai daftar kosakata resmi.
- [SuperMemo — algoritma SM-2](https://www.super-memory.com/english/ol/sm2.htm): rujukan algoritma; pemetaan empat tombol dan penjadwalan setelah lupa dalam PRD ini merupakan keputusan produk yang harus ditampilkan secara konsisten.
- [Panduan peninjauan konten proyek](content-review.md): kebijakan bacaan dan variasi romaji yang sudah ada.

Keputusan dan perubahan yang memengaruhi anggaran, autentikasi, algoritma, lisensi, atau cakupan wajib diperbarui di dokumen ini sebelum diimplementasikan.
