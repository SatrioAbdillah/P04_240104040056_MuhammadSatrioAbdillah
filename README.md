# WargaHub P04 - UX, RecyclerView, Fragment, dan Navigasi

## Identitas Mahasiswa
- **Nama**: [Isi Nama Lengkap Anda]
- **NIM**: [Isi NIM Anda]
- **Kelas**: [Isi Kelas Anda]
- **Mata Kuliah**: Praktikum Pemrograman Mobile (PTI23043 - 1 SKS)
- **Dosen Pengampu**: Muhayat, M.IT
- **Program Studi**: Teknologi Informasi, UIN Antasari Banjarmasin

## Lingkungan dan Perangkat Uji
- **Android Studio**: Ladybug / Meerkat (atau versi terbaru yang mendukung SDK 36)
- **Compile SDK / Target SDK**: API 36
- **Minimum SDK**: API 26 (Android 8.0)
- **Bahasa & UI Toolkit**: Kotlin, XML Views, ViewBinding, AndroidX Navigation
- **Perangkat Uji / Emulator**: [Contoh: Pixel 6 API 35 / Perangkat Fisik Android 14]

## Cara Membuka dan Menjalankan Proyek
1. Buka **Android Studio** -> pilih **Open** dan arahkan ke folder `WargaHubP04`.
2. Pastikan koneksi internet aktif saat pertama kali membuka proyek agar **Gradle Sync** berhasil mengunduh dependensi (`recyclerview:1.4.0`, `fragment-ktx:1.8.9`, `navigation-fragment-ktx:2.9.5`, `navigation-ui-ktx:2.9.5`).
3. Pastikan **Android SDK Platform 36** sudah terpasang di SDK Manager.
4. Pilih perangkat uji (Emulator atau HP fisik dengan USB Debugging aktif), lalu klik tombol **Run 'app'** (ikon segitiga hijau).
5. Alternatif build via terminal dari root `WargaHubP04`:
   - Windows PowerShell: `.\gradlew.bat assembleDebug`
   - macOS/Linux: `./gradlew assembleDebug`

## Ringkasan Fitur
- **Satu Activity & Tiga Fragment**: `MainActivity` sebagai host toolbar & `NavHostFragment`, dengan `HomeFragment` (Beranda), `ListFragment` (Daftar Laporan), dan `DetailFragment` (Rincian Laporan).
- **Daftar 15 Laporan Fiktif (`RecyclerView`)**: Menggunakan `ListAdapter` dan `DiffUtil` serta `ItemLaporanBinding` untuk menampilkan 15 item masalah lingkungan secara efisien.
- **Navigasi dengan Argumen ID (`Long`)**: Mengirimkan `laporan_id` bertipe `Long` melalui `Bundle` ke `DetailFragment` dan menangani navigasi kembali dengan `navigateUp()` tanpa menduplikasi layar di back stack.
- **Penanganan State Kosong & ID Tidak Ditemukan**: Menyediakan tombol *Uji Daftar Kosong* / *Tampilkan Data Contoh* yang bertahan saat rotasi layar (`savedInstanceState`), serta menampilkan pesan aman ketika ID laporan tidak ditemukan (skenario uji `-99L`).
- **Aksesibilitas Dasar**: Menggabungkan `contentDescription` pada setiap baris item daftar dan `accessibilityLiveRegion="polite"` pada indikator jumlah laporan.

## Batasan Data Simulasi
Seluruh 15 laporan di dalam aplikasi ini adalah **data contoh fiktif (`LaporanContoh`)** yang dibentuk secara lokal di memori dari kode Kotlin (`status = "Simulasi"`). Aplikasi belum menggunakan database lokal (Room/SQLite) maupun server cloud, sehingga data yang tampil ulang saat aplikasi dibuka kembali berasal dari inisialisasi objek statis, bukan bukti penyimpanan persisten pengguna.
