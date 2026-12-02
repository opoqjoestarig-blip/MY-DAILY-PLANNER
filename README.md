# MY DAILY PLANNER v3.0

Aplikasi perencana kegiatan harian berbasis HTML, CSS, dan JavaScript. Data disimpan secara lokal pada perangkat menggunakan LocalStorage.

## Fitur
- CRUD jadwal: tambah, edit, hapus, pencarian, dan filter tanggal.
- Dashboard agenda hari ini.
- Kalender bulanan.
- Mode terang/gelap dengan latar gradasi.
- Timer fokus Pomodoro.
- Statistik target belajar CPNS dan olahraga mingguan.
- Backup dan restore data JSON.
- Tampilan responsif untuk ponsel dan desktop.
- Proyek Android WebView dan workflow GitHub Actions untuk membangun APK debug.

## Menjalankan website
Buka `index.html` pada browser atau gunakan GitHub Pages.

## Membangun APK
1. Unggah seluruh isi folder proyek ini ke branch `main` repository GitHub.
2. Buka tab **Actions**.
3. Pilih **Build MY DAILY PLANNER Android APK** lalu tekan **Run workflow**.
4. Setelah selesai, buka hasil workflow dan unduh artifact `MY-DAILY-PLANNER-debug-apk`.
5. Ekstrak ZIP artifact dan pasang APK pada perangkat Android.

APK yang dibangun adalah debug APK untuk instalasi dan pengujian. Untuk distribusi luas, buat signing key dan konfigurasi release signing.

## Catatan
- Data tidak tersinkron ke cloud. Backup secara berkala melalui menu Pengaturan.
- Timer berjalan selama aplikasi aktif; notifikasi pengingat terjadwal saat aplikasi ditutup belum disediakan.
- Jadwal awal dapat ditambahkan sendiri melalui menu Jadwal.
