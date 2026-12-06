# ONE JOB HAULING PATROL & SHE — Web Starter V1.5.61

Paket ini disiapkan dari source Android V1.5.61_FIXED. Tampilan dan struktur UI utama `index.html` dipertahankan untuk dijadikan dasar versi browser.

## Status dan batasan penting

- Ini adalah **starter/port awal Web**, bukan klaim bahwa seluruh fungsi Android sudah setara di browser.
- Aplikasi Android menggunakan jembatan Kotlin `SISStorage`, `AndroidShare`, dan `AndroidBridge`. Jembatan tersebut tidak tersedia di browser biasa.
- Pada Web, data yang ditulis melalui `localStorage` tersimpan di browser/perangkat yang sedang dipakai. Data ini **belum tersinkron antar komputer/HP dan bukan arsip cloud**.
- Kamera/galeri browser dapat bekerja melalui pemilih file pada perangkat yang mendukungnya, tetapi alur native Android, penyimpanan folder Download, berbagi WhatsApp/Telegram, SmartVoice native, dan ekspor tertentu perlu adaptasi dan pengujian khusus.
- Jangan masukkan data operasional/perusahaan yang nyata ke situs publik sebelum autentikasi, Firebase Security Rules, kebijakan akses, dan persetujuan IT perusahaan selesai.

## Cara gratis menerbitkan dengan GitHub Pages

1. Buka https://github.com dan masuk/daftar akun.
2. Tekan **New repository**.
3. Isi nama repository: `one-job-hauling-patrol-web`.
4. Pilih **Public** untuk memakai GitHub Pages gratis. Jangan unggah data laporan, foto operasional, kredensial, atau file rahasia perusahaan.
5. Tekan **Create repository**.
6. Di halaman repository, pilih **Add file → Upload files**.
7. Ekstrak ZIP ini di HP/komputer. Upload **isi folder** `ONE_JOB_HAULING_PATROL_SHE_WEB_V1.5.61` (pastikan `index.html` berada langsung di root repository, bukan di dalam subfolder tambahan).
8. Tekan **Commit changes**.
9. Buka **Settings → Pages**.
10. Pada **Build and deployment**, pilih **Deploy from a branch**.
11. Pilih branch **main**, folder **/(root)**, lalu tekan **Save**.
12. Tunggu proses selesai. Link Web akan tampil pada halaman Settings → Pages, biasanya berbentuk `https://USERNAME.github.io/one-job-hauling-patrol-web/`.

## Pengujian awal

- Buka link menggunakan Chrome.
- Uji tampilan login, pilihan modul, dashboard, navigasi, dan form.
- Gunakan data percobaan saja.
- Refresh halaman untuk mengecek apakah data percobaan lokal masih ada di browser yang sama.
- Uji di komputer perusahaan dan minta IT memastikan kebijakan akses jaringan.

## Tahap pengembangan berikutnya

Sebelum dipakai operasional, perlu dibuat lapisan Web yang mengganti fungsi native Android dengan implementasi browser yang sesuai, kemudian integrasi Firebase Authentication/Firestore (dan jalur transfer foto yang disepakati). Login, hak akses per jabatan, sinkronisasi, backup, dan aturan keamanan harus diuji.
